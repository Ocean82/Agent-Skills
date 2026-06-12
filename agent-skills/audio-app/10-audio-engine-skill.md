# Audio Engine Skill

## Recommended Audio Engine Choice

**Default: Tone.js (v14+)**

**Rationale**:
- Industry-standard browser audio library with excellent maintenance and adoption.
- Provides musical abstractions (Transport, Part, Sequence, Instrument, Sampler) that match how musicians think.
- Precise timing using Web Audio `currentTime` + lookahead scheduling.
- Built-in support for sample loading, effects routing, and MIDI-like event scheduling.
- Tree-shakeable and relatively lightweight when used correctly.
- Strong TypeScript support and active community.

**When NOT to use Tone.js**:
- Pure HTML5 `<audio>` playback for simple preview (no scheduling needed).
- Heavy real-time DSP analysis (use Web Audio API directly or move to backend).
- If a future library clearly beats Tone.js on bundle size + musical abstractions (re-evaluate with scoring framework).

## Core Architecture Principles

### Transport, Clock, Timing, and Loop Scheduling

- Always use `Tone.Transport` as the single source of truth for playback position, BPM, and time signature.
- Schedule events using `Tone.Transport.schedule()` or `Part` / `Sequence` objects — never `setTimeout` or `setInterval`.
- Use a 16th-note or 32nd-note lookahead (typically 50–100ms) for note triggering to avoid timing jitter.
- Loop points must be set via `Transport.setLoopPoints()` and `Transport.loop = true`.
- Record the exact `Transport.position` at the moment of any user interaction that affects timing (record start, pattern change, etc.).

### Note Triggering and Sequencing

- Use `Tone.Sampler` or `Tone.PolySynth` / `Tone.MonoSynth` for instrument playback.
- Trigger notes with `instrument.triggerAttackRelease(note, duration, time, velocity)`.
- For drum kits, preload samples into a `Tone.Sampler` with a note-to-sample map.
- Never trigger audio directly from React event handlers — always schedule through the Transport.

### Sample Loading Strategy

- Load samples lazily and cache them in a `Map<string, Tone.ToneAudioBuffer>`.
- Show loading state only on first use of a sample/preset.
- Use `Tone.ToneAudioBuffer` with `onload` callbacks.
- For large sample libraries, implement progressive loading (load core kit first, then additional sounds on demand).
- Never block the UI thread during sample decoding — use `decodeAudioData` off-main-thread where possible.

### CPU-Sensitive Effects Guidance

- Limit simultaneous active effects to 4–6 per channel in the browser.
- Prefer lightweight effects: `Tone.Reverb` (with short decay), `Tone.Filter`, `Tone.Compressor`, `Tone.Gain`.
- Avoid real-time convolution reverb or heavy granular effects in the browser.
- For complex mastering chains, render offline using `Tone.Offline` or move processing to the backend.
- Use `Tone.Volume` and `Tone.Panner` for mixer basics; implement sends via auxiliary `Gain` nodes.

### Browser vs Backend Audio Processing

**Keep in browser**:
- Real-time playback, transport control, simple mixing, preview of edits.
- Short sample triggering and basic sequencing.
- User-initiated preview of conversion results.

**Move to backend (FastAPI + async queue)**:
- Stem separation
- Audio-to-MIDI (Basic Pitch or equivalent)
- MIDI-to-audio rendering (high-quality instruments)
- Long-form export with effects
- Any analysis requiring significant CPU or models

### HTML Audio Element vs Web Audio Graph

- Use native `<audio>` element only for simple, non-timed preview of uploaded files or conversion results.
- All musical timing, sequencing, and multi-track playback must use the Web Audio graph via Tone.js.
- Never mix native `<audio>` playback with Tone.Transport — it will drift.

### Preventing Timing Drift

- Use `Tone.Transport` exclusively.
- When syncing external UI (waveform playhead, piano roll cursor), read `Transport.position` or `Transport.seconds` on every `requestAnimationFrame` and apply a lightweight lerp if needed.
- For long sessions, periodically re-sync by pausing briefly and restarting from exact position (rarely needed with proper Tone usage).
- Never rely on `Date.now()` or browser timers for musical time.

## Mixer Routing Structure

Recommended signal flow:

```
Master Output
├── Track 1
│   ├── Instrument/Sampler
│   ├── Volume (gain)
│   ├── Panner
│   ├── EQ (optional)
│   └── Send A → Aux Bus 1
├── Track 2
│   └── ...
├── Aux Bus 1 (Reverb / Delay)
│   └── Return to Master
└── Master Bus
    ├── Limiter / Compressor
    └── Destination
```

- Implement solo/mute at the `Tone.Volume` node level per track.
- Use a central `Mixer` class or Zustand store that owns all Tone nodes and exposes simple `setGain(trackId, value)`, `setSolo(trackId)`, `setMute(trackId)` methods.
- Preview mode: Route a temporary "preview bus" that bypasses the main mixer for quick listening without affecting project state.

## Waveform Sync with Playback

- The waveform component (wavesurfer.js) should listen to `Tone.Transport` position updates.
- On every animation frame, compute `progress = Transport.seconds / totalDuration` and call `wavesurfer.setProgress(progress)`.
- When user scrubs the waveform, pause Transport, set `Transport.seconds = newPosition`, then resume if was playing.
- Regions and markers must be stored in project state and re-applied to wavesurfer on load.

## Limitations Under CPU-Only Hosting (t3.large)

- Maximum recommended simultaneous voices: 12–16 (depending on sample complexity).
- Avoid scheduling more than 32 simultaneous events per 16th note.
- For very dense projects, automatically reduce voice count or warn the user.
- Backend inference services must be horizontally scalable; browser audio is single-threaded by nature.
- Monitor `performance.now()` deltas around audio callbacks during development.

## Default Implementation Pattern

1. Create a singleton `AudioEngine` service that wraps Tone.js.
2. Expose a clean API: `play()`, `pause()`, `stop()`, `setBPM()`, `scheduleNote()`, `loadSample()`, `createTrack()`, `setTrackGain()`, etc.
3. All React components interact only with this service or a Zustand store that owns it.
4. Never create new `Tone.Transport` or instrument instances inside components.
5. Use `useEffect` cleanup to dispose Tone nodes when tracks or instruments are removed.

This architecture keeps audio timing rock-solid while allowing the React UI to remain declarative and performant.