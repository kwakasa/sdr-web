# SDR-Web Polish Bundle — Design

**Date:** 2026-05-16
**Status:** Approved for planning
**Author:** Ken Wakasa (with Claude)

## Goal

Three focused improvements to make the SDR-Web app feel finished and clear one deprecation risk, without expanding DSP scope. The current build (post-Phase 5) is end-to-end WFM with a clean WASM/proxy split; what's missing are the everyday UX affordances any SDR user expects and one piece of legacy Web Audio that will eventually break.

## Scope

Three changes, shipped together:

1. **Click-to-tune** on spectrum and waterfall.
2. **FM presets / bookmarks**, persisted to `localStorage`, seeded with Tokyo stations.
3. **AudioWorklet migration** to replace the deprecated `ScriptProcessorNode`.

Everything else (stereo FM, NFM/AM, RDS, squelch, mobile, OffscreenCanvas, theming) is explicitly **out of scope** and deferred to later rounds.

## Feature 1 — Click-to-tune

### Behavior

- **Plain click** on spectrum or waterfall canvas: tune so the clicked point becomes the new center frequency (`set_frequency` with the freq under the cursor).
- **Mouse wheel** over canvas: step by 100 kHz (shift = 1 MHz). `preventDefault` so the page doesn't scroll.
- **Hover**: render a 1-pixel vertical crosshair under the cursor on both canvases, plus a small tooltip showing the frequency under the cursor in MHz (3 decimal places).
- Clicks/wheel events inside the 24px label band at the bottom are ignored.
- Out-of-range targets are clamped via the existing `clampFrequency`.

### Implementation

New hook: `frontend/src/hooks/useCanvasTuning.ts`

```ts
interface UseCanvasTuningArgs {
  centerFrequency: number;
  sampleRate: number;
  drawHeight: number;          // canvas height minus label band
  onFrequencyChange: (hz: number) => void;
}

interface UseCanvasTuningResult {
  hoverFreqHz: number | null;  // for crosshair rendering
  handlers: {
    onClick: (e: ReactMouseEvent<HTMLCanvasElement>) => void;
    onWheel: (e: ReactWheelEvent<HTMLCanvasElement>) => void;
    onMouseMove: (e: ReactMouseEvent<HTMLCanvasElement>) => void;
    onMouseLeave: () => void;
  };
}
```

Pure mapping function (unit-testable):

```ts
function xToFreqHz(
  x: number,
  canvasWidth: number,
  centerFrequency: number,
  sampleRate: number,
): number {
  const startFreq = centerFrequency - sampleRate / 2;
  return Math.round(startFreq + (x / canvasWidth) * sampleRate);
}
```

`SpectrumDisplay` and `WaterfallDisplay` each consume the hook and:
- Attach `handlers` to their `<canvas>` element.
- When `hoverFreqHz !== null`, draw the crosshair + tooltip in the same render loop as the existing drawing.

### Why one shared hook instead of duplicating

Both canvases share the identical (x, w, centerFreq, sampleRate) → freqHz mapping. Putting it in one place makes the test surface tiny (one pure function) and keeps the two components from drifting.

## Feature 2 — FM presets

### Data model

```ts
// frontend/src/lib/presets.ts
export interface Preset {
  readonly id: string;          // uuid
  readonly name: string;        // "J-WAVE"
  readonly frequencyHz: number; // 81_300_000
}

export const DEFAULT_PRESETS: readonly Preset[] = [
  { id: "seed-j-wave",   name: "J-WAVE",    frequencyHz: 81_300_000 },
  { id: "seed-tokyo-fm", name: "Tokyo FM",  frequencyHz: 80_000_000 },
  { id: "seed-nhk-fm",   name: "NHK FM",    frequencyHz: 82_500_000 },
  { id: "seed-interfm",  name: "InterFM",   frequencyHz: 89_700_000 },
  { id: "seed-bay-fm",   name: "Bay FM",    frequencyHz: 78_000_000 },
  { id: "seed-nack5",    name: "NACK5",     frequencyHz: 79_500_000 },
];
```

### Hook

`frontend/src/hooks/usePresets.ts`:

```ts
interface UsePresetsResult {
  presets: readonly Preset[];
  add: (name: string, frequencyHz: number) => void;
  rename: (id: string, name: string) => void;
  remove: (id: string) => void;
  reset: () => void; // restore defaults
}
```

- Reads from `localStorage` key `sdr-web:presets:v1` on first render; seeds `DEFAULT_PRESETS` if absent.
- All mutations write through to `localStorage` synchronously.
- `localStorage` unavailable (private mode, SSR): fall back to in-memory state, no error UI.
- All operations create new arrays/objects (immutability — see global CLAUDE.md).

### UI component

`frontend/src/components/PresetList.tsx`:

- Horizontal chip row above the spectrum, on the same controls bar as `FrequencyControl`/`GainControl`.
- Each preset = a button chip with the station name; click → `onFrequencyChange(preset.frequencyHz)`.
- Active chip (frequency matches current) gets a cyan border highlight (`border-cyan-500`), matching the existing accent color.
- An overflow `…` button opens a small modal with: add (name + MHz input), rename, delete, reset-to-defaults.

### Why chips not sidebar

The current layout is a single column with full-width spectrum/waterfall. Adding a sidebar reflows the whole page. Chips above the spectrum slot into the existing controls row without layout disruption. The modal handles the rarer edit operations.

## Feature 3 — AudioWorklet migration

### Why

`ScriptProcessorNode` has been deprecated since 2014 and runs on the main thread, which causes audio dropouts under React rerender pressure. Chrome has periodically threatened removal. `AudioWorkletNode` is the modern replacement and runs on the audio rendering thread.

### New file

`frontend/src/workers/audio-worklet-processor.ts`:

```ts
class SdrAudioProcessor extends AudioWorkletProcessor {
  private buffer: Float32Array;       // ring buffer, 48000 samples = 1s
  private readPos = 0;
  private writePos = 0;
  private count = 0;
  private healthTimerCount = 0;

  constructor() {
    super();
    this.buffer = new Float32Array(48000);
    this.port.onmessage = (e: MessageEvent<Float32Array>) => {
      this.write(e.data);
    };
  }

  // 128 frames per process() call at 48kHz = ~2.67ms
  process(_inputs: Float32Array[][], outputs: Float32Array[][]): boolean {
    const out = outputs[0][0];
    this.read(out);

    // Report fillLevel every ~100ms (≈ 37 process calls)
    this.healthTimerCount += 1;
    if (this.healthTimerCount >= 37) {
      this.healthTimerCount = 0;
      this.port.postMessage({ type: "health", fillLevel: this.count / this.buffer.length });
    }
    return true;
  }

  // write/read identical to existing RingBuffer
}
registerProcessor("sdr-audio", SdrAudioProcessor);
```

### Modified hook

`useAudioPlayback.ts`:

- Remove the `RingBuffer` class, the `ScriptProcessorNode`, and the `setInterval`-based health reporter.
- On first `togglePlayback(true)`:
  1. Create `AudioContext({ sampleRate: 48000 })`.
  2. `await ctx.audioWorklet.addModule("/audio-worklet-processor.js")`.
  3. Create `AudioWorkletNode(ctx, "sdr-audio", { outputChannelCount: [1] })`.
  4. Connect to `ctx.destination`.
  5. Wire `node.port.onmessage` for `{ type: "health", fillLevel }` → `setBufferHealth`.
- `feedAudioFloat(data)`: `node.port.postMessage(data, [data.buffer])` (transferable).
- The `feedAudio(Int16Array)` path is unused — delete it.
- AudioWorklet `addModule` failure: log to console, leave `playing` false, surface "Unavailable" in `StatusBar`.

### Worklet file delivery

Next.js bundles regular sources, but AudioWorklet modules must be loaded as their own URL. Two options:
- **Static asset**: hand-author plain JS in `frontend/public/audio-worklet-processor.js`. Simple but loses TypeScript.
- **Build pipeline**: TypeScript source under `frontend/src/workers/`, compiled to `public/` via a small Next.js webpack rule using `worker-loader` or `next.config.ts` `experiments.asyncWebAssembly`-style approach.

**Decision: static asset.** The processor is ~30 lines of simple ring-buffer code; the TS toolchain payoff isn't worth fighting Next.js for. Add a one-line `// @ts-check` and JSDoc types for the few function signatures.

### Sample-rate handshake

`AudioContext` may not honor the requested 48 kHz on all hardware. Today the WASM DSP outputs 48 kHz, so we assume the context matches. We add a startup check: if `ctx.sampleRate !== 48000`, log a warning. Fixing the mismatch (resampling) is out of scope — flagging only.

## Out of scope (deferred to later rounds)

- Stereo FM (pilot tone + L-R subcarrier).
- NFM / AM / SSB demodulation modes.
- RDS station name / program text decoding.
- Squelch.
- Mobile / touch responsiveness.
- OffscreenCanvas / WebGL waterfall.
- Visual theme refresh.
- Configurable FFT size, dB autoscale.

Each could become its own design round; none belong in this bundle.

## Testing

### Unit (new — Vitest)

Add Vitest to `frontend/` (currently no test runner). Three test files:

- `lib/__tests__/canvas-tuning.test.ts` — pure math: `xToFreqHz` round-trip, edge x=0 and x=w, clamp behavior.
- `lib/__tests__/presets.test.ts` — defaults shape, add/rename/remove immutability.
- `hooks/__tests__/usePresets.test.ts` — localStorage round-trip with `vi.stubGlobal('localStorage', ...)`.

### Manual

Test with live RTL-SDR (`rtl_tcp` + backend on rpi or local):

1. Click various points on spectrum/waterfall, confirm tuning lands within one FFT bin (~1 kHz of expected).
2. Wheel up/down with and without shift.
3. Click each Tokyo preset, confirm audio decodes a station.
4. Add a custom preset, reload page, confirm persistence.
5. Play audio for 60+ seconds, confirm no underruns and buffer health stays >30%.

### Existing tests

All 45 backend + wasm-dsp tests must continue passing — this round touches no DSP code.

## File-level summary

**Added**
- `frontend/src/lib/presets.ts`
- `frontend/src/lib/canvas-tuning.ts` (pure `xToFreqHz`)
- `frontend/src/hooks/useCanvasTuning.ts`
- `frontend/src/hooks/usePresets.ts`
- `frontend/src/components/PresetList.tsx`
- `frontend/public/audio-worklet-processor.js`
- `frontend/src/lib/__tests__/canvas-tuning.test.ts`
- `frontend/src/lib/__tests__/presets.test.ts`
- `frontend/src/hooks/__tests__/usePresets.test.ts`
- `frontend/vitest.config.ts`

**Modified**
- `frontend/src/components/SpectrumDisplay.tsx` — wire `useCanvasTuning`, draw crosshair + tooltip
- `frontend/src/components/WaterfallDisplay.tsx` — same
- `frontend/src/hooks/useAudioPlayback.ts` — AudioWorklet replacement
- `frontend/src/app/page.tsx` — render `PresetList`
- `frontend/package.json` — add `vitest`, `@vitest/ui`, `jsdom`
- `frontend/src/lib/constants.ts` — only if any moved constants land here
- `CLAUDE.md` — note vitest test command
- `README.md` — mention click-to-tune, presets in features list

## Build sequence

The implementation plan should bundle this into roughly four phases:

1. **Foundation**: presets data + hook + tests (no UI yet).
2. **Click-to-tune**: pure math + hook + canvas wiring + tests.
3. **AudioWorklet**: processor file + hook rewrite + manual verification.
4. **UI integration**: `PresetList` component + `page.tsx` wiring + docs updates.

Each phase ends in a commit that builds and passes `cargo test`, `npm run lint`, `npm run build`.
