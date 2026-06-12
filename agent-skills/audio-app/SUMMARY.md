# Burnt Beats Skill Pack — Final Summaries

## 1. Recommended Package Stack Summary

**Frontend Core**
- React 18 + Vite + TypeScript
- Tailwind CSS (custom premium config)
- shadcn/ui + Radix UI primitives
- Framer Motion (restrained, purposeful use only)
- Zustand (lightweight state management)

**Audio Engine**
- Tone.js (v14+) — single source of truth for transport, scheduling, instruments, and timing

**Waveform & Visualization**
- wavesurfer.js (v7+) — regions, minimap, timeline, hover, spectrogram

**Layout & Workstations**
- react-resizable-panels — DAW-style split panes and resizable workspaces

**Forms & Accessibility**
- React Hook Form + Zod
- Full ARIA and keyboard support via Radix primitives

**Backend (existing)**
- Node/Express or FastAPI (Python) for inference services
- Async job queues (BullMQ or Celery) for stem separation and audio-to-MIDI

**No other packages** are approved without completing the full scoring framework and review template.

## 2. Rejected Package Categories Summary

- Any piano roll widget library (low adoption, poor maintenance, toy visuals)
- Heavy real-time DSP or granular synthesis libraries in the browser
- Low-maintenance or abandoned waveform/visualization libraries
- Packages with weak TypeScript support or poor accessibility
- Any package requiring GPU/WebGL as a hard dependency
- Overly broad "all-in-one" music frameworks that bloat the bundle
- Generic SaaS UI component libraries that produce flat, non-premium visuals
- Any package last updated > 12 months ago unless it has exceptional justification
- Animation libraries heavier than Framer Motion when simpler solutions suffice

## 3. Default UI Layout Map Summary

**Global**
- Fixed top transport bar (always visible)
- Left navigation drawer (tool switching + project browser)
- Right inspector panel (contextual properties — most used)
- Bottom utility drawer (lists, queues, browsers — when needed)

**Waveform + Stems Workspace**
- Center: Large waveform (wavesurfer)
- Right: Stem inspector with faders and meters
- Optional left: Project/stem list

**Piano Roll Workspace**
- Left: Piano keyboard
- Center: Virtualized note grid (Canvas)
- Right: Note inspector + scale/quantization
- Bottom (collapsible): Velocity lane

**Beat Maker Workspace**
- Center: Large step grid (dominant element)
- Right: Pad inspector + preset browser
- Bottom (collapsible): Variations strip

**Conversion Workspace**
- Side-by-side comparison view (original vs result)
- Right inspector for settings and metadata
- Persistent queue panel (bottom or right)

**Mobile Adaptation**
- Left nav → hamburger
- Right inspector → bottom sheet on tap/selection
- Transport remains fixed at top
- Grid becomes full-width hero

## 4. Highest-Risk Implementation Mistakes Summary

1. **Using setTimeout/setInterval for musical timing** instead of Tone.Transport — causes drift and unprofessional feel.
2. **Rendering full piano roll or waveform without virtualization** on long/dense projects — destroys performance on CPU-only.
3. **Mixing native <audio> playback with Tone.js Transport** — guaranteed timing drift.
4. **Placing heavy DSP or analysis in the browser audio thread** instead of backend async queue.
5. **Using low-adoption piano roll libraries** — results in toy-like visuals and maintenance nightmares.
6. **Covering the main waveform with modals** during editing — breaks the core workflow.
7. **Skipping the package scoring framework** and adding random dependencies.
8. **Animating the playhead or notes in real time** without proper requestAnimationFrame + throttling.
9. **Ignoring mobile bottom-sheet patterns** and trying to cram desktop inspectors on small screens.
10. **Making upgrade prompts feel spammy** instead of desirable workflow extensions — kills conversion.
11. **Not preserving user settings** across reloads — destroys trust and perceived professionalism.
12. **Allowing audio thread CPU to exceed 15%** without automatic voice reduction or warnings.

## 5. Best Next 10 Upgrades for Burnt Beats Summary

1. **Advanced stem editing** — per-stem volume automation lanes with envelope handles in the waveform view.
2. **MIDI import/export roundtrip** — full bidirectional MIDI file support with roundtrip fidelity testing.
3. **Collaborative real-time editing** — placeholder architecture for future multi-user piano roll and beat maker sessions.
4. **AI-assisted pattern generation** — "Generate variation" and "Smart fill" features powered by lightweight backend models.
5. **High-quality offline rendering** — backend MIDI-to-audio with premium soundfonts and mastering chain.
6. **Project templates & onboarding** — beautiful first-run experience with genre-specific starter projects.
7. **Advanced quantization & humanization** — per-note probability, micro-timing, and groove templates.
8. **Social sharing & preset marketplace** — user-generated kits and patterns with revenue share.
9. **Mobile-native beat maker** — touch-optimized step entry with haptic feedback and larger targets.
10. **Analytics & usage insights** — beautiful dashboard showing user creation patterns to inform product decisions and upsells.

---

**Skill Pack Status**: Complete and production-ready.  
**Enforcement**: All future development on Burnt Beats must follow this pack. Any deviation requires explicit re-validation against the scoring framework and checklists.

This skill pack will produce consistently premium, performant, revenue-oriented music software that feels like a professional desktop workstation while running efficiently on CPU-only infrastructure.