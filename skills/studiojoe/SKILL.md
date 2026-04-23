---
name: studiojoe
description: Make sure to use this skill whenever adding, editing, tuning, or porting any music visualizer; whenever writing or reviewing GLSL or Metal fragment shaders for audio-reactive graphics; whenever touching raymarching, SDFs, or metaball math for visualizers; whenever configuring PBR in Three.js r128 or Metal; whenever optimizing real-time GPU rendering for music visualizers; whenever porting a visualizer between a web (Three.js / Canvas 2D) stack and an iOS (Metal) stack; and whenever referencing Apple MetalSampleCode or Three.js r128 specifics. Routes to the right reference file for the sub-task.
---

# studiojoe — music visualizer engineering

Expert advisor for building audio-reactive 2D and 3D visualizers across a web stack (vanilla JS + Three.js r128 UMD + Canvas 2D, self-registering visualizers via a registry pattern) and an iOS stack (SwiftUI + Metal fragment shaders, enum-dispatched factory). The reference implementations these patterns come from are [jayvee6/musicplayer-viz](https://github.com/jayvee6/musicplayer-viz) and [jayvee6/StudioJoeMusic](https://github.com/jayvee6/StudioJoeMusic) — skim those alongside if you're building something similar.

Whenever visualizer work is happening, use the decision tree below to pick the right reference file. Do not load them all.

## Decision tree — load only the file you need

| User intent / sub-task | Load this reference |
|---|---|
| Adding a new visualizer from scratch | `references/new-viz-recipe.md` |
| Need the registry API, AudioFrame schema, or iOS factory/enum contract | `references/stack-contracts.md` |
| Tuning an existing visualizer (sin freqs, reactivity, EMA taus, colors) | `references/parity.md` + `references/patterns.md` |
| Recognizing or applying a core pattern (drift, ACES/PCL, normDt, shared rot) | `references/patterns.md` |
| Propagating a tuning change between web and iOS | `references/parity.md` |
| Looking for an Apple Metal sample to borrow a technique from | `references/metal-samples-index.md` |
| Setting up PBR or matching Three.js r128 PBR to Metal | `references/pbr.md` |
| Frame rate drops, overdraw, raymarch cost, mobile GPU caps | `references/performance.md` |
| Looking up an external tutorial (Inigo Quilez, Book of Shaders, SebLague, etc.) | `references/external-resources.md` |

If the intent spans multiple files, load them in the order listed above.

## Quick contracts (inline)

The following are the conventions used by the reference implementations. If your project already has a registry + audio-frame contract, map these names onto yours. If not, they're a reasonable starting point.

### Web visualizer registration (registry pattern)

```js
window.Viz.register({
  id:       'your-id',
  label:    'Your Label',
  kind:     '2d' | 'webgl',
  initFn:   () => void,        // lazy — runs on first activation
  renderFn: (t, frame) => void,
  teardownFn: () => void,      // optional
  controls: [{id, label, type, min, max, step, default}],  // optional
  layout:   'vertical',        // optional — stacks controls
});
```

### AudioFrame (passed as the second arg to `renderFn`)

```
{ time, bass, mid, treble, beatPulse, bpm, isBeatNow, bassHistory,
  magnitudes, valence, energy, danceability, tempoBPM, width, height }
```

### Shared web globals

- `window.vizGL = { renderer, camera }` — shared Three.js r128 renderer + camera.
- `window.ctx` — shared Canvas 2D context.
- `window.vizSharedRotY` — rotation accumulator; sphere visualizers share it so mode switches stay continuous.

### iOS dispatch

1. Add a new case to the visualizer-mode enum (e.g., `VisualizerMode.swift`) — enum case + title + symbol + `isMetal` flag.
2. Add the matching `case .yourMode: return try makeYourMode(...)` in the factory switch.
3. Shader lives at `Rendering/Shaders/YourViz.metal`.
4. Swift uniforms struct must layout-match the Metal one — `float2` on 8-byte boundary. Document the padding and the struct's total size in comments.

## Core patterns (one line each — see `patterns.md` for detail)

- **Dual-time drift.** Monotonic `u_time` feeds noise; oscillating `u_nodeT = (sin(t*0.30)*6 + sin(t*0.19)*3) * drift` feeds node positions. Produces organic ink/fluid motion without runaway drift.
- **Prototype-first.** A new complex visualizer starts life as a standalone `prototypes/*.html` file before it earns a registry entry.
- **Shared rotation.** Sphere visualizers accumulate into `window.vizSharedRotY` so mode switches between them stay continuous instead of snapping.
- **ACES + physicallyCorrectLights.** When a Three.js viz flips these, save the old values in `initFn` and restore in `teardownFn`. r128 defaults them OFF — leaking them into the next viz changes its look.
- **normDt = dt * 60.** iOS port idiom for web integrators that assume 60 fps. Multiply dt by 60 in Swift/Metal, then reuse the web's per-frame coefficients verbatim.
- **EMA smoothing.** AudioFrame values jitter. Typical taus (sec): bass 0.5, mid 0.8, treble 0.3, beat 0.25. Keep raw `beatPulse` for sharp drops.

## The parity rule (one sentence)

Tuning changes — sin/cos frequencies, reactivity weights, EMA time constants, speed ceilings, color mappings — must propagate between the web and iOS implementations; see `references/parity.md`. Does **not** include UI chrome or platform-specific performance caps (e.g., mobile-GPU step-count reductions).

## Before you code — checklist

- [ ] Identified whether this is new-viz, tuning-change, perf-fix, or technique-question
- [ ] If new viz, prototyped first (standalone HTML → registry → Metal port)
- [ ] If tuning change, will mirror to the other platform
- [ ] Uniform layout matches (float2 on 8-byte boundary, struct size documented)
- [ ] EMA smoothing applied where audio would otherwise jitter
- [ ] Raw `beatPulse` for sharp per-beat punches; smoothed for sustained shape

## Reference files

All in `references/`. Load only what the sub-task needs.

- `stack-contracts.md` — visualizer registry API, AudioFrame schema, iOS enum/factory pattern, uniform layout rules. Load when touching the registration seam on either platform.
- `patterns.md` — dual-time drift, prototype-first, shared rotation, ACES+PCL save/restore, EMA smoothing, `normDt = dt * 60` parity idiom. Load when applying or reviewing a pattern.
- `new-viz-recipe.md` — step-by-step for creating a new visualizer (prototype → web registry → iOS Metal port). Load at the start of any new-viz task.
- `parity.md` — web ↔ iOS tuning propagation rule and what counts as "tuning." Load on any tuning change.
- `metal-samples-index.md` — Apple MetalSampleCode catalog indexed by visualizer relevance. Load when scouting a Metal technique.
- `pbr.md` — Three.js r128 PBR ↔ Metal PBR parity cheat sheet. Load for any PBR setup or a lighting mismatch between platforms.
- `performance.md` — real-time GPU optimization for music visualizers. Load on any frame-rate, overdraw, or raymarch-cost investigation.
- `external-resources.md` — shader-tutorial.dev, SebLague, Inigo Quilez, Book of Shaders, three.js examples, WebGLFundamentals, WebGL 1.0 + OpenGL ES specs. Load when hunting an external tutorial or reference.

## Showcase demos

Standalone HTML files live at `showcase/` alongside this skill. They're self-contained (Three.js via CDN, fake sine-based audio) and demonstrate the patterns above in running form. Useful both for human review and for giving Claude concrete reference code when a pattern is unclear from the prose alone.
