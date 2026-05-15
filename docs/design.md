# SDR-Web Design

**Status:** Reflects the codebase as of commit `655771a` (2026-05-16).
**Audience:** Contributors and future-you.

This document explains how SDR-Web works and why it is structured the way it is. The README covers usage; this document covers the system.

## 1. Goals and non-goals

**Goals**

- A browser-native SDR receiver that requires no native client install. Open a URL, hear the radio.
- Run heavy DSP in the browser so the backend stays trivially scalable. One person with an RTL-SDR can serve many listeners.
- Stay small and legible. The whole DSP path is ~200 lines of Rust; the proxy is ~400 lines. The goal is a reference codebase, not a feature ladder.
- Target wideband FM broadcast as the first complete pipeline because it is the most visually and audibly satisfying demo.

**Non-goals**

- SDR++ feature parity. No NFM/AM/SSB, no recording, no plugin system, no decoder zoo. These could be added later as additive features, not foundational ones.
- Multi-tuner orchestration. One RTL-SDR per backend.
- Native efficiency. WASM is fast enough for one 2.048 Msps stream; if it weren't, the project's premise would be wrong.

## 2. System architecture

Three processes, one stream.

```
┌─────────────────────┐    ┌───────────────────────┐    ┌─────────────────────────┐
│  rtl_tcp            │    │  backend (Rust)       │    │  Browser                │
│  (librtlsdr)        │TCP │  proxy only           │ WS │  WASM DSP + UI          │
│                     ├───►│                       ├───►│                         │
│  RTL-SDR dongle ⇒   │    │  • forwards IQ        │    │  Web Worker:            │
│  raw u8 IQ @ 2.048M │    │  • relays controls    │    │   FFT → spectrum        │
│                     │    │  • broadcasts to N    │    │   WFM demod → audio    │
│                     │    │    WebSocket clients  │    │  Main thread: UI       │
└─────────────────────┘    └───────────────────────┘    └─────────────────────────┘
                                 :1234 ← TCP                  :8080 ← WebSocket
```

Key property: **the backend does no DSP**. It is a typed TCP-to-WebSocket bridge plus a control plane. This means N clients cost the backend only N WebSocket sends per IQ chunk; the per-client cost of FFT and demodulation is paid by the client's CPU.

The trade is bandwidth. Raw IQ at 2.048 Msps is 2.048 MB/s per client (u8 I + u8 Q), or ~16 Mbps. This is acceptable on LAN; over WAN it would dominate. A future refinement could narrowband-decimate on the backend behind a feature flag.

## 3. Components

### 3.1 Backend (`backend/`)

Tokio async runtime. Three concurrent units:

- **`main`** (`src/main.rs`) — argument parsing, logging, top-level lifecycle. Owns the `ServerState` (`Arc<RwLock<ServerState>>`), the `broadcast::channel::<Vec<u8>>` for IQ, and the `mpsc::channel::<ControlMessage>` for commands. Runs the rtl_tcp reconnection loop with exponential backoff (1s → 2s → 4s → 8s → 10s cap).
- **`websocket::server`** — accepts WebSocket clients on `:8080`. Each client spawns two tasks: a sender pulling from a `broadcast::Receiver` for IQ frames, and a receiver parsing `ControlMessage` JSON. On connect, the server writes one `MSG_STATUS` frame with current `frequency` / `sample_rate` / `tuner_type` / `gain_count` so the client can render initial UI without waiting for the first IQ frame.
- **`proxy::run_proxy`** — runs *inside* the rtl_tcp reconnection loop. Spawns `iq_reader_task` (reads 16 KiB chunks from rtl_tcp, frames them with `MSG_RAW_IQ = 0x01`, broadcasts) and `command_handler_task` (consumes `ControlMessage`, encodes 5-byte rtl_tcp commands, writes to TCP, updates `ServerState`).

The `broadcast::channel` capacity is 64 frames. A slow client that lags receives `RecvError::Lagged(n)` and the server logs but otherwise drops the missed frames — it does not stall the fast clients. This is the lock-free fan-out that makes "N clients free" work.

**rtl_tcp protocol** (`backend/src/rtl_tcp/`): 12-byte header (`RTL0` magic + `tuner_type` + `gain_count` as big-endian u32s), then raw IQ bytes forever. Commands are 5-byte tuples: `[opcode, param_be_u32...]`. Implemented opcodes:

| Opcode | Name | Param |
|---|---|---|
| `0x01` | `SET_FREQUENCY` | Hz |
| `0x02` | `SET_SAMPLE_RATE` | Hz |
| `0x03` | `SET_GAIN_MODE` | 0=auto, 1=manual |
| `0x04` | `SET_GAIN` | tenths of dB |
| `0x08` | `SET_AGC_MODE` | 0=off, 1=on |

`set_gain` enables manual mode first (`SET_GAIN_MODE = 1`), then writes the gain. `set_agc(true)` sets `SET_AGC_MODE = 1` AND `SET_GAIN_MODE = 0`; `set_agc(false)` does the inverse. This double-write is necessary because RTL-SDR exposes AGC and manual-gain mode as separate orthogonal settings.

### 3.2 WASM DSP (`wasm-dsp/`)

A single `SdrProcessor` struct exported via `wasm_bindgen`. The browser instantiates it once and feeds it raw IQ in 16 KiB chunks. It exposes two methods:

- `compute_fft(iq) -> Vec<u8>` — windowed FFT to dB to u8 spectrum bins.
- `demodulate_audio(iq) -> Vec<f32>` — WFM pipeline to PCM samples.

Pipeline internals (see §4 for details):

```
SdrProcessor {
  fft:         FftProcessor (Hann window + rustfft + FFT-shift + dB + u8 quantize),
  decimator1:  Decimator     (complex lowpass, ÷8, 63 taps),
  fm_demod:    FmDemodulator (polar discriminator),
  decimator2:  RealDecimator (real lowpass, ÷5, 63 taps),
  deemphasis:  DeemphasisFilter (1-pole IIR, 50 µs for Japan),
}
```

The struct is stateful across calls — FIR delay lines, the de-emphasis filter's previous output, and the FM demodulator's previous sample all persist. This is what allows streaming chunk-by-chunk to work correctly: there is no edge effect at the boundary between chunks.

External DSP deps: `rustfft` + `num-complex`. Everything else (FIR design, decimator, demodulator, de-emphasis, IQ conversion, dB-to-u8) is custom. The whole DSP module is roughly 200 lines of code plus 200 lines of tests.

WASM binary size: ~217 KB after `wasm-pack build --release`.

### 3.3 Frontend (`frontend/`)

Next.js 15 with React 19. Two threads of execution:

- **Main thread**: React UI, WebSocket connection, audio playback (currently via the deprecated `ScriptProcessorNode`).
- **Web Worker** (`frontend/src/workers/dsp-worker.ts`): owns the WASM `SdrProcessor`. Receives `iq_data` messages from main, runs DSP, posts back `fft` and `audio` messages. The audio buffer is sent zero-copy via transferable.

Hook decomposition:

| Hook | Responsibility |
|---|---|
| `useSDRConnection` | WebSocket lifecycle, exponential-backoff reconnection, frame parsing, `sendCommand`. Returns `{connected, reconnecting, status, sendCommand}`. |
| `useWasmDsp` | Web Worker lifecycle, worker message routing. Returns `{ready, sendIqData}`. Callbacks (`onFftData`, `onAudioData`) are kept in refs so changing them does not re-create the worker. |
| `useAudioPlayback` | `AudioContext` + ring buffer + `ScriptProcessorNode`. Returns `{playing, bufferHealth, togglePlayback, feedAudioFloat}`. |
| `useSpectrumData` | Lightweight smoothing for the FFT bin array fed to the renderers. |

Hook composition lives in `page.tsx`. The composition order matters:

```
useAudioPlayback        ┐
                        ├── feedAudioFloat ──┐
useWasmDsp({onAudio…})  │                    ├── plumbed via useMemo
                        ├── sendIqData ──────┘
useSDRConnection({onIqData: sendIqData})
```

i.e. the data flow is **WebSocket → worker → audio sink**, but the hooks are composed in the opposite order so each later hook can capture callbacks produced by earlier ones.

Canvas components (`SpectrumDisplay`, `WaterfallDisplay`) are pure consumers of `Uint8Array` FFT data; they render directly to a 2D canvas. The waterfall uses `getImageData` + `putImageData` to shift the existing image down one pixel per frame, then writes a new row at the top — fine at 20 fps and full HD width, but a future OffscreenCanvas refactor would help on lower-spec devices.

## 4. The DSP pipeline

All numbers are exact as implemented.

### 4.1 Input

RTL-SDR streams unsigned 8-bit interleaved IQ at 2.048 Msps. Each byte is in `[0, 255]`. `convert::u8_iq_to_complex` maps each byte `b` to `(b - 127.5) / 127.5`, yielding a `Complex<f32>` per IQ pair in roughly `[-1.0, 1.0]`.

### 4.2 FFT branch

`FftProcessor` (`wasm-dsp/src/fft.rs`):

1. Multiply input by precomputed Hann window of FFT size (2048).
2. Zero-pad if input is shorter than FFT size; truncate if longer.
3. In-place forward FFT via `rustfft`.
4. Magnitude in dB: `20 * log10(|c|)`, clamped at `|c| ≥ 1e-10` to avoid `log10(0)`.
5. FFT-shift: swap halves so DC is at index `size/2` (center of the visible spectrum).
6. `db_to_u8(magnitudes, -60.0, 0.0)`: linear quantize to `[0, 255]`.

The FFT runs on every Nth chunk, controlled by `DSP_FFT_INTERVAL = 50` (constants.ts) — at 2.048 Msps with 16 KiB chunks (`IQ_CHUNK_SIZE = 16384` bytes = 8192 IQ pairs ≈ 4 ms of signal), one FFT every 50 chunks ≈ 20 frames/sec. The cost is dominated by the FFT itself; the FIR pipeline for audio runs every chunk regardless.

### 4.3 Audio branch (WFM)

```
2.048 Msps complex IQ
  → [decimator1] complex lowpass (cutoff = 0.45/8, 63 taps) + ÷8 → 256 ksps complex IQ
  → [fm_demod]   polar discriminator: phase_diff[n] = arg(conj(x[n-1]) * x[n]) / π
                                                                          → 256 ksps real
  → [decimator2] real lowpass (cutoff = 0.45/5, 63 taps) + ÷5         → 51.2 ksps real
  → [deemphasis] 1-pole IIR with α = 1 - exp(-1/(50e-6 · 51200))    → 51.2 ksps real
  → f32 PCM → Web Audio
```

**Polar discriminator math**: FM is angle modulation, so the instantaneous frequency is the time derivative of phase. For consecutive complex samples, `arg(conj(x[n-1]) * x[n])` gives the phase difference, divided by π to normalize to `[-1.0, 1.0]`. This is the simplest correct FM demodulator and is what every soft-defined FM radio uses.

**FIR design** (`filter::design_lowpass`): windowed-sinc with Blackman window, normalized to unit DC gain. Symmetric (linear phase). The 63-tap length is a compromise between sharpness and per-sample cost (63 multiply-adds per output sample × 256k output samples per second for decimator1 = ~16 Mflops, easily within WASM's budget).

**Cutoff choice**: `0.45 / factor`. The 0.45 is below Nyquist (0.5) with a 10% guard band against aliasing. This is conservative — could push to 0.49 if the FIR's transition band is steep enough — but 0.45 is robust.

**De-emphasis** (`deemphasis.rs`): standard FM broadcast emphasis curve. The transmitter pre-emphasizes treble (improves SNR over a noisy channel for high frequencies); the receiver must apply the inverse. Time constant is 50 µs in Japan and Europe, 75 µs in the Americas. Implemented as a one-pole IIR: `y[n] = α·x[n] + (1-α)·y[n-1]` with `α = 1 - exp(-1/(τ·fs))`.

### 4.4 Known sample-rate mismatch

The pipeline produces audio at **51.2 kHz** (`256000 / 5`). `useAudioPlayback` creates the `AudioContext` with `sampleRate: 48000`. The ring buffer is fed at 51.2 kHz and consumed at 48 kHz, so it nets +3.2 ksamples/sec; once the 1-second buffer (48 000 samples) is full, `RingBuffer.write` silently drops the excess. Audio pitch is correct, but ~6.25% of audio samples are dropped continuously, which manifests as a periodic micro-glitch.

The clean fix is one of:

- Change decimator2 to ÷5.33-equivalent via a resampler — but fractional decimation is messy.
- Run the second decimation as ÷4 to get 64 kHz, then resample 64k → 48k.
- Resample 51.2k → 48k explicitly at the end of the pipeline.

This is a known issue, not in scope for the current polish round.

## 5. WebSocket protocol

Single connection per client on `ws://<host>:8080`, fully multiplexed.

### Binary frames (server → client)

```
┌──────────┬────────────────────────────────┐
│ 1 byte   │ payload …                      │
│ type tag │                                │
└──────────┴────────────────────────────────┘
```

| Tag | Name | Payload |
|---|---|---|
| `0x01` | `MSG_RAW_IQ` | Interleaved unsigned 8-bit IQ pairs |
| `0x03` | `MSG_STATUS` | UTF-8 JSON: `{type, frequency, sample_rate, tuner_type, gain_count}` |

`0x02` is reserved (was demodulated audio in the pre-WASM architecture). Future expansion (`0x04` etc.) is unallocated.

### Text frames (client → server)

UTF-8 JSON:

```json
{"command": "set_frequency", "params": {"value": 90100000}}
{"command": "set_gain",      "params": {"value": 400}}
{"command": "set_agc",       "params": {"enabled": true}}
{"command": "set_sample_rate","params": {"value": 2048000}}
```

Server parses with `serde_json::from_str::<ControlMessage>`; malformed JSON is logged at `warn` and discarded. Unknown command names are logged at `warn` and discarded. Missing or wrong-type params are logged at `warn` and the command is skipped — the server does not respond with an error frame (clients are expected to be coherent).

The status payload is sent **once at connection time only**. State changes triggered by client commands are not broadcast to other clients — each client has its own view of "current state" derived from its own commands plus the snapshot it got at connect time. This is acceptable for single-controller scenarios; if multi-controller becomes important, broadcast status on every state change.

## 6. Concurrency model

### Backend

- One Tokio runtime, multi-threaded by default.
- `Arc<RwLock<ServerState>>` for shared state. Writes are rare (only on command processing); reads on every new client connection. `RwLock` is appropriate.
- `broadcast::channel::<Vec<u8>>` capacity 64 for IQ fan-out. Each `send()` clones the underlying `Arc<Vec<u8>>` once per receiver, so fan-out is cheap.
- `mpsc::channel::<ControlMessage>` capacity 32, single consumer (the command handler task running inside the proxy loop). The receiver moves between iterations of the reconnection loop — that's why `run_proxy` takes `&mut cmd_rx` rather than owning it.
- rtl_tcp reconnection is in `main`'s `proxy_loop` task with backoff doubling from 1s to a 10s cap, resetting on successful connect. The WebSocket server keeps running across rtl_tcp disconnects; clients stay connected but see no IQ frames.

### Browser

- Main thread runs React, the WebSocket, and currently the `ScriptProcessorNode`. The first two are I/O-bound and well-suited to the main thread; the audio node is not (it's the reason for the upcoming AudioWorklet migration — see `docs/superpowers/specs/2026-05-16-sdr-web-polish-design.md`).
- One dedicated Web Worker holds the WASM module. Messages flow main ↔ worker via `postMessage`; the IQ buffer is copied into a fresh `Uint8Array` so its backing ArrayBuffer can be transferred without affecting the WebSocket's own buffer. Audio output is also transferred.
- The hook composition uses `useRef` patterns to keep callbacks stable across renders — this matters because the worker is created once and persists; rebuilding it on every render would lose its WASM state.

## 7. Design decisions worth flagging

### Why move DSP to the browser?

The original architecture (pre-Phase 5) did DSP in the backend. Two problems:

1. Per-client CPU cost. A 2.048 Msps WFM pipeline at full quality is a few percent of one CPU core. With N clients, the backend becomes the bottleneck.
2. Format coupling. To support a new mode (NFM, AM), every client and the backend had to agree on what stream format they expected. Moving DSP to the client means the backend only ships raw IQ and the client picks the mode.

The migration is documented at commit `742fe25` ("feat: move DSP to browser WASM, backend becomes proxy-only").

### Why not GNURadio / `rustradio`?

A WFM pipeline has fixed structure: lowpass-decimate, demod, lowpass-decimate, de-emphasis. There are no runtime topology changes. A block-graph framework like GNURadio or `rustradio` is built for orchestrating *variable* topologies and pays in indirection, allocation, and conceptual surface area for that flexibility. For one fixed pipeline of five blocks, the framework costs more than it provides. ~200 lines of straight-through Rust is the right answer here.

### Why one shared WebSocket multiplexing IQ + status + commands?

The alternative is multiple connections (one for IQ, one for control, one for status). Browsers limit concurrent WebSockets per origin, multiplexing avoids the ceremony of synchronizing them, and the message-type tag makes the format self-describing. The bandwidth cost of the 1-byte tag per frame is negligible compared to the 16 KiB payload.

### Why u8 IQ instead of f32?

That's what RTL-SDR produces natively. Converting to f32 at the source would 4× the bandwidth (16 Mbps → 64 Mbps) for no actual precision gain — RTL-SDR's ADC is 8-bit. The conversion happens at the very front of the WASM pipeline, where the cost is paid by the receiving client's CPU.

### Why u8 spectrum output instead of f32?

20 fps × 2048 bins × 4 bytes = 164 KB/s for f32, vs. 41 KB/s for u8. Display only needs 8-bit precision (a canvas pixel is 8-bit per channel). The cost of dB-to-u8 quantization in the WASM module is far less than the cost of moving 4× more data through `postMessage`.

### Why 50 ms (1 second) audio ring buffer?

Big enough to ride out a stalled main thread (React rerender storm, GC pause), small enough that latency from tune to audio change is imperceptible. The 1 sec choice is round-number; could be tuned tighter (200 ms is fine in normal conditions). The current `ScriptProcessorNode` buffer size of 4096 samples = ~85 ms is a separate latency; replacing it with AudioWorklet brings that down to 128 samples = ~2.67 ms.

### Why not WebTransport / HTTP/3 instead of WebSocket?

WebSocket works everywhere; WebTransport is still rolling out. The streaming pattern (server-push of binary frames + client-push of small JSON commands) is exactly what WebSocket is designed for. No win to be had from changing.

## 8. Performance characteristics

Measured rough numbers, single client, M-series Mac:

- Backend RSS: ~5 MB idle, ~6 MB streaming.
- Backend CPU: <1% during streaming.
- Browser tab CPU: ~5–8% in steady state (Chrome). Of this, FFT is a single-digit fraction; the FIR pipeline dominates.
- IQ bandwidth: 2.048 MB/s = ~16 Mbps per client over WebSocket.
- Spectrum update latency: ~50 ms (one 50-chunk batch at ~1 ms per chunk).
- Audio glitch frequency: per §4.4, periodic micro-drops from the 51.2k/48k mismatch.

Bottleneck if you went bigger: serving over WAN with many clients hits bandwidth before CPU.

## 9. Testing

| Layer | Framework | Coverage |
|---|---|---|
| Backend | `cargo test` (built-in) | 20 tests. Protocol encode/decode, command encoding, rtl_tcp connect/header/command round-trips, state defaults & serialization. Uses mock TCP servers via `TcpListener::bind("127.0.0.1:0")`. |
| WASM DSP | `cargo test -p sdr-web-wasm-dsp` | 25 tests. IQ conversion edge cases, FFT correctness (peak detection, DC centering, zero padding), FIR passband/stopband behavior, decimator output lengths, FM demod periodicity, de-emphasis frequency response. |
| Frontend | none currently | Polish round adds Vitest — see polish-bundle spec. |
| End-to-end | manual | Run live with `rtl_tcp` and a real dongle. |

Test philosophy: DSP code is tested at the math level (does the filter actually pass 1 kHz and stop 10 kHz?), not at the integration level. Integration is verified by listening.

## 10. Known issues and deferred work

- **51.2k / 48k sample-rate mismatch in audio path** (§4.4). Causes periodic micro-glitch.
- **`ScriptProcessorNode` is deprecated.** Migration to `AudioWorklet` is in the current polish bundle.
- **Status not rebroadcast.** State changes from one client are not pushed to others.
- **No mobile / touch responsiveness.** Layout works but spectrum/waterfall don't account for touch tuning.
- **No DC spike notch.** RTL-SDR has a strong DC component centered in the spectrum; we display it as-is. Optional notch would clean it up.
- **No mode switching.** WFM only. Adding NFM / AM / SSB would require a mode enum in the worker init message and switchable pipeline composition in `SdrProcessor`.
- **No stereo FM.** Pilot tone (19 kHz) + L-R subcarrier (38 kHz DSB-SC) decoding is not implemented; output is mono sum.
- **No RDS.** The 57 kHz subcarrier carrying station name and program text is ignored.
- **No frequency presets / bookmarks.** In the polish bundle.
- **No click-to-tune on canvases.** In the polish bundle.

## 11. File map

```
backend/
  src/
    main.rs                # arg parsing, top-level lifecycle
    proxy.rs               # IQ broadcast + command handler tasks
    state.rs               # ServerState (Arc<RwLock<>>)
    rtl_tcp/
      mod.rs               # exports
      client.rs            # async rtl_tcp client + header parsing
      commands.rs          # 5-byte command encoding
    websocket/
      mod.rs               # exports
      server.rs            # WebSocket server + per-client tasks
      protocol.rs          # frame encoding + ControlMessage

wasm-dsp/
  src/
    lib.rs                 # SdrProcessor (wasm_bindgen entry)
    convert.rs             # u8 IQ → Complex<f32>
    fft.rs                 # Hann + rustfft + dB + u8 quantize
    filter.rs              # FIR design, FIR/ComplexFIR/Decimator/RealDecimator
    fm_demod.rs            # polar discriminator
    deemphasis.rs          # 1-pole IIR

frontend/src/
  app/
    page.tsx               # hook composition + layout
    layout.tsx             # Next.js root
  components/
    SpectrumDisplay.tsx    # canvas line graph + peak hold
    WaterfallDisplay.tsx   # scrolling spectrogram (canvas getImageData/putImageData)
    FrequencyControl.tsx   # MHz input + step buttons
    GainControl.tsx        # slider + AGC toggle
    StatusBar.tsx          # connection / audio state badges
  hooks/
    useSDRConnection.ts    # WebSocket lifecycle + reconnection
    useWasmDsp.ts          # worker lifecycle + message routing
    useAudioPlayback.ts    # AudioContext + ring buffer + ScriptProcessorNode
    useSpectrumData.ts     # FFT smoothing
  workers/
    dsp-worker.ts          # owns WASM SdrProcessor instance
  lib/
    protocol.ts            # MSG_* tags, parseFrame, encodeCommand
    constants.ts           # default freq, sample rate, FFT size, IQ chunk size
  wasm/                    # generated by wasm-pack (gitignored)

docs/
  design.md                # this file
  superpowers/specs/       # design docs for in-flight work
```

## 12. References

- rtl_tcp protocol: `osmocom-rtl-tcp` (librtlsdr).
- FM demodulation: standard polar discriminator. See e.g. Lyons, *Understanding Digital Signal Processing*, ch. 13.
- De-emphasis time constants: ITU-R BS.450; CCIR Recommendation 412.
- Hann window, Blackman window, windowed-sinc FIR design: Oppenheim & Schafer, *Discrete-Time Signal Processing*.
- `rustfft` documentation: https://docs.rs/rustfft
- Web Audio API: https://www.w3.org/TR/webaudio/
