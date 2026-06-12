# Burnt Beats Agent Skill Pack

**Version**: 1.0  
**Purpose**: Production-grade skill system for AI coding agents (Cursor, Claude Code, Kiro, etc.) building and maintaining Burnt Beats — a premium, browser-based audio/music workstation.

This skill pack transforms generic AI agents into senior product engineers + senior audio UX designers + senior frontend architects who consistently deliver high-end, revenue-oriented music tools under strict CPU-only constraints.

## How an AI Agent Should Use This Pack

1. **Always consult this pack before any code change** — even small refactors.
2. **Start with the decision tree** below to identify the correct skill file.
3. **Follow the "package evaluation checklist"** in 00-agent-operating-rules.md before importing anything.
4. **Never improvise** on audio architecture, waveform interactions, piano roll behavior, or premium UI patterns.
5. **Reference component blueprints** (80-component-blueprints.md) for every major UI surface.
6. **Run the agent checklists** (99-agent-checklists.md) at the end of every feature.

## Primary Decision Tree by Feature Type

- **Audio scheduling, transport, instruments, sequencing, sample playback** → 10-audio-engine-skill.md
- **Waveform display, regions, stems, scrubbing, visualization** → 20-waveform-and-stem-tools-skill.md
- **Piano roll, MIDI editing, note manipulation, velocity** → 30-piano-roll-and-midi-editor-skill.md
- **Audio-to-MIDI, MIDI-to-audio, conversion jobs, preview flows** → 40-conversion-workflows-skill.md
- **Drum machine, step sequencer, beat patterns, swing** → 50-beat-maker-skill.md
- **Overall visual language, drawers, modals, sliders, color, typography, premium feel** → 60-ui-ux-system-skill.md
- **Choosing any npm/pip package** → 70-package-selection-and-validation-skill.md
- **Layout structure for any major view** → 80-component-blueprints.md
- **Performance, memory, CPU constraints, guardrails** → 90-implementation-guardrails.md
- **Pre-flight validation before implementation** → 99-agent-checklists.md

## Package-Selection Policy (Enforced)

- Default to the packages explicitly named in this pack unless a newer option scores higher on the validation framework (70-package-selection-and-validation-skill.md).
- Reject any package with weak maintenance, low adoption, poor TypeScript support, or high bundle/CPU cost.
- Custom implementation is preferred over low-quality widgets (especially piano roll).
- All decisions must be documented using the package review template before coding begins.

## Enforcement Rules

- Every implementation must pass the "does this feel like pro music software?" checklist.
- CPU-only performance budget is non-negotiable.
- Premium visual quality is a first-class requirement — not optional polish.
- Accessibility and mobile adaptation are mandatory, not afterthoughts.
- Monetization awareness must be baked into every UI surface (upgrade prompts, feature gating, perceived value).

This pack is the single source of truth. Deviating from it requires explicit justification and re-validation against the scoring framework.