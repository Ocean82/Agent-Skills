---
inclusion: manual
---

# Audio App Skill Pack

Production-grade skill system for building premium, browser-based audio/music workstations under strict CPU-only constraints.

Transforms the agent into a senior product engineer + audio UX designer + frontend architect delivering high-end, revenue-oriented music tools.

## Decision Tree

Before writing any code, identify the workflow category and consult the matching reference:

| Category | Reference |
|----------|-----------|
| Audio scheduling, transport, instruments, sequencing | #[[file:agent-skills/audio-app/10-audio-engine-skill.md]] |
| Waveform display, regions, stems, scrubbing | #[[file:agent-skills/audio-app/20-waveform-and-stem-tools-skill.md]] |
| Piano roll, MIDI editing, note manipulation, velocity | #[[file:agent-skills/audio-app/30-piano-roll-and-midi-editor-skill.md]] |
| Audio-to-MIDI, MIDI-to-audio, conversion jobs | #[[file:agent-skills/audio-app/40-conversion-workflows-skill.md]] |
| Drum machine, step sequencer, beat patterns, swing | #[[file:agent-skills/audio-app/50-beat-maker-skill.md]] |
| Visual language, drawers, modals, sliders, typography | #[[file:agent-skills/audio-app/60-ui-ux-system-skill.md]] |
| Choosing any npm/pip package | #[[file:agent-skills/audio-app/70-package-selection-and-validation-skill.md]] |
| Layout structure for major views | #[[file:agent-skills/audio-app/80-component-blueprints.md]] |
| Performance, memory, CPU constraints | #[[file:agent-skills/audio-app/90-implementation-guardrails.md]] |
| Pre-flight validation checklists | #[[file:agent-skills/audio-app/99-agent-checklists.md]] |

## Non-Negotiable Rules

1. **Consult this pack before any code change** — even small refactors.
2. **Score every new package** using the 11-category evaluation (0-10 scale) before importing.
3. **CPU-only performance budget**: Target t3.large backend; mid-range laptop browser.
4. **Premium UI mandatory**: Every surface must feel like $99-299 desktop music software.
5. **Never improvise** on audio architecture, waveform interactions, or piano roll behavior.
6. **Run agent checklists** at the end of every feature.

## Architecture Defaults

- **Audio**: Tone.js for scheduling/transport, Web Audio API for low-level
- **Waveforms**: wavesurfer.js for rendering
- **Layout**: react-resizable-panels for DAW-style splits
- **UI**: shadcn/ui + Radix primitives
- **Motion**: Framer Motion (restrained, purposeful only)
- **State**: React Context + useReducer or Zustand
- **Heavy processing**: FastAPI backend with async queues (never browser)
- **Canvas/WebGL**: Only for piano roll density or high-res waveform detail

## Performance Budgets (Hard Limits)

| Metric | Budget |
|--------|--------|
| Main bundle | < 800KB gzipped (target 600KB) |
| Lazy chunks | < 150KB each |
| Audio thread CPU | < 15% on t3.large-equivalent |
| Memory | < 150MB sustained for typical project |
| Frame budget | < 16ms for audio-synced UI |

## Package Adoption Thresholds

- Score ≥ 8.5 all categories → Adopt (document decision)
- Score 7.0–8.4 → Only with strong justification + fallback
- Score < 7.0 → Reject unless custom implementation is worse

## Quality Gates

Before marking any feature complete, answer YES to all:

- [ ] Does this feel like pro music software?
- [ ] Is every interactive element keyboard accessible?
- [ ] Are animations < 200ms and purposeful?
- [ ] Does the CPU budget hold under normal use?
- [ ] Is the premium visual language consistent with the rest?
- [ ] Are upgrade paths clear for free users?
- [ ] Does mobile/tablet degrade gracefully?

## Core Operating Rules

#[[file:agent-skills/audio-app/00-agent-operating-rules.md]]
