# Implementation Guardrails

These rules protect audio thread stability, performance, and long-term maintainability under CPU-only constraints.

## Audio Thread Protection

- Never perform heavy computation, DOM manipulation, or React state updates inside Tone.js scheduled callbacks or `requestAnimationFrame` handlers tied to audio.
- All audio scheduling must go through a dedicated `AudioEngine` service that owns Tone.js instances.
- React components must only read audio state via a lightweight store subscription or `useSyncExternalStore`.
- If audio thread CPU exceeds 15% sustained, automatically reduce active voices or warn the user.

## Avoid Unnecessary Real-Time Re-Renders

- Any UI element that updates on every audio frame (playhead, meters, waveform progress) must use a dedicated lightweight renderer (Canvas or direct DOM update) rather than React re-renders.
- Use `requestAnimationFrame` with a 16ms throttle.
- Batch multiple audio-synced updates into a single frame when possible.
- Never use React state for playhead position — read directly from `Tone.Transport` on each frame.

## Avoid Non-Windowed Giant Timelines

- For piano roll, waveform, or sequencer: Always virtualize or window the visible area.
- Never render more than ~300–400 notes or steps at once, even if the full project contains thousands.
- Use viewport culling + a small render buffer (1–2 screens worth).

## Use Virtualization Where Relevant

- Piano roll notes: Virtualized by time and pitch.
- Long stem lists or sample libraries: Use `react-window` or equivalent.
- Conversion queue: Virtualized list.
- Never render an entire 10-minute project’s worth of UI elements.

## Debounce and Batch Updates

- Slider and knob changes: Debounce at 50–80ms before committing to audio engine or store.
- Note selection changes: Batch multiple rapid selections.
- Pattern edits in beat maker: Batch step toggles that occur within the same 100ms window.
- Use a single `requestAnimationFrame` batcher for all audio-synced UI updates.

## Protect Audio Thread Stability

- Never block the main thread for more than 16ms during audio-related operations.
- Move any heavy file parsing, decoding, or analysis to Web Workers when possible.
- For sample loading, use `Tone.ToneAudioBuffer` with proper `onload` handling and never decode on the main thread synchronously.
- If the audio context is suspended (user gesture required), show a clear, premium "Click to enable audio" overlay.

## Split Expensive UI from Audio Scheduling

- Expensive operations (large list filtering, complex calculations, image generation) must run in a separate worker or be deferred.
- Audio scheduling and UI updates must be strictly separated in the architecture.
- The `AudioEngine` service must never import or depend on React components.

## Protect Against Runaway Memory During File Previews

- Limit the number of simultaneous waveform or audio buffers loaded for preview to 4–6.
- Implement an LRU cache for audio buffers with explicit disposal.
- When a user closes a project or switches views, aggressively clean up unused Tone.js nodes and buffers.
- For conversion previews, load only a 30–60 second excerpt by default and offer "Load full file" for longer content.

## Plan for Long Audio Files

- Default waveform resolution: 1 sample per 100–200ms for files > 5 minutes.
- Provide a "Load high-resolution waveform" toggle that increases detail on demand.
- Never attempt to render a full 30-minute waveform at maximum resolution without explicit user request.
- Use progressive loading: show low-resolution first, then refine.

## Ensure Export Workflows Fail Gracefully

- All export jobs must have timeout handling and clear error states.
- If export fails, keep the project state intact and offer retry with different settings.
- Show estimated file size before starting export.
- For very large exports (> 500MB), warn the user and offer stem-by-stem export as an alternative.

## Preserve User Settings

- All user preferences (BPM, swing, quantization, view modes, inspector open/closed state, last used preset) must be persisted to localStorage or project metadata.
- On reload, restore the exact previous state within 200ms.
- Provide a "Reset to defaults" option in settings.

## Maintain Accessibility Despite Premium Visuals

- Every interactive element must have proper ARIA labels, roles, and keyboard support.
- Focus states must be visible and premium (never default browser outline).
- Color is never the only means of conveying information.
- All animations must respect `prefers-reduced-motion`.
- Touch targets must be ≥ 44×44px on mobile and tablet.

## General Performance Budget Enforcement

- Main bundle target: < 800KB gzipped.
- Any feature that would push a single chunk over 150KB must be lazy-loaded and justified.
- Measure and log audio thread CPU, memory, and frame times in development mode.
- Any change that increases audio thread CPU by > 3% requires explicit performance review before merge.

These guardrails are non-negotiable. They exist because CPU-only environments are unforgiving, and premium music software must feel instant and stable even under load.