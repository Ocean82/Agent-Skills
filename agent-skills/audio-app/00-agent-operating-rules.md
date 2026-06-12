# Core Agent Operating Rules

These rules are non-negotiable. Every coding decision must pass through this filter first.

## 1. How the Coding Agent Must Think Before Writing Any Code

**Step 1: Identify the workflow category**
- Audio engine / timing / playback?
- Waveform / stem visualization?
- MIDI / piano roll editing?
- Conversion job (audio↔MIDI)?
- Beat/sequencer pattern creation?
- General UI surface or layout?

**Step 2: Consult the matching skill file** (see SKILLS-INDEX.md decision tree).

**Step 3: Run the package evaluation checklist** (below) before importing anything new.

**Step 4: Choose architecture defaults** (listed in each skill file).

**Step 5: Design the UI surface** using the drawer taxonomy, slider taxonomy, and component blueprints.

**Step 6: Apply premium visual language** from 60-ui-ux-system-skill.md.

**Step 7: Validate against performance budget** and CPU-only constraints.

**Step 8: Run the relevant agent checklist** from 99-agent-checklists.md before marking the task complete.

## 2. Package Evaluation Checklist (Mandatory)

Before adding any dependency, score it on this 0-10 scale:

- **Maintenance Score** (last release < 6 months? active contributors? clear ownership?)
- **Adoption Score** (GitHub stars + weekly downloads + real production usage evidence)
- **Docs Quality Score** (comprehensive, up-to-date, examples, TypeScript definitions)
- **Accessibility Score** (ARIA, keyboard, screen reader support)
- **Performance Fit Score** (CPU/memory impact on t3.large + browser audio thread)
- **Bundle Impact Score** (tree-shakeable? <50KB gzipped ideal)
- **Extensibility Score** (can we extend without forking?)
- **AI-Agent Friendliness Score** (clear API, predictable behavior, good TypeScript)
- **SSR/Client Compatibility Score** (works in Vite/React without hacks)
- **TypeScript Quality Score** (first-class types, no `any` everywhere)
- **CPU-Only Fit Score** (no GPU/WebGL dependencies unless explicitly justified)

**Adoption Thresholds**:
- Score ≥ 8.5 on all categories → Safe to adopt (document decision).
- Score 7.0–8.4 → Only with strong justification and fallback plan.
- Score < 7.0 → Reject unless custom implementation is worse.

**Rule**: Never choose a package just because it exists. Default to the explicitly recommended packages in this pack.

## 3. Architecture Checklist (Always Apply)

- Prefer **Tone.js** for all browser audio scheduling, transport, and musical abstractions.
- Prefer **wavesurfer.js** for all waveform rendering.
- Use **react-resizable-panels** for DAW-style split workspaces.
- Use **shadcn/ui + Radix** primitives for all UI components.
- Use **Framer Motion** (or equivalent) for restrained, purposeful micro-interactions only.
- State management: Start with React Context + useReducer or Zustand. Escalate only if proven necessary.
- Canvas/WebGL: Only for piano roll note density or high-resolution waveform detail. Never default.
- Avoid real-time heavy DSP in the browser unless the task is explicitly preview-only and short.
- Keep heavy inference (stem separation, audio-to-MIDI) on the FastAPI backend with async queues.

## 4. "Do Not Use Random Packages" Rule

- If a package is not on the approved list in the relevant skill file, it requires a full scoring review documented in the codebase (see package review template in 70-package-selection-and-validation-skill.md).
- Reject packages with:
  - Last release > 12 months ago
  - < 500 GitHub stars and < 5k weekly downloads (unless extremely niche and perfect fit)
  - Poor or missing TypeScript support
  - Heavy dependencies that bloat the audio thread
  - Weak accessibility story

## 5. CPU-Only Optimization Rule

- Target AWS t3.large (2 vCPU, 8GB RAM) for backend services.
- Browser audio must remain responsive even on mid-range laptops.
- Never schedule more than 8–12 simultaneous voices without explicit user intent.
- Use `requestAnimationFrame` + throttling for all UI updates tied to audio.
- Prefer offline rendering for export over real-time when possible.
- Measure and log audio thread CPU usage in development.

## 6. Premium UI Quality Rule

- Every surface must feel like a $99–299 desktop music app, not a free web tool.
- Layered surfaces, subtle depth, restrained glow, excellent typography, and purposeful motion are mandatory.
- No flat generic buttons, no default browser inputs, no basic SaaS dashboard aesthetics.
- "Does this look and feel like pro music software?" must be answered "yes" before shipping.

## 7. Accessibility Rule

- All interactive elements must be keyboard accessible.
- ARIA labels and live regions for audio state changes.
- High contrast ratios (WCAG AA minimum, AAA preferred for critical controls).
- Touch targets ≥ 44×44px on mobile/tablet.
- Focus states must be visible and premium (never default browser outline).

## 8. Mobile and Desktop Adaptation Rule

- Desktop-first design with graceful degradation.
- Mobile: Prioritize single-task flows, larger touch targets, bottom sheets for inspectors.
- Tablet: Hybrid — support both split-pane and stacked layouts.
- Never hide critical transport or playback controls on any breakpoint.

## 9. Animation Restraint Rule

- Use motion only to communicate state, hierarchy, or affordance.
- Duration: 120–200ms for most interactions.
- Never animate the playhead, waveform, or piano roll notes in real time unless the user explicitly requests "smooth" mode (and even then, budget carefully).
- Disable non-essential animations under high CPU load.

## 10. Consistency Rule

- All audio tools must share the same visual language, interaction model, and component library.
- Piano roll, waveform, beat maker, and mixer must feel like parts of one cohesive workstation.
- Naming, iconography, and control behavior must be identical across features.

## 11. Monetization-Awareness Rule

- Every premium feature must have a clear, desirable upgrade path.
- Free users should feel the power of the tool but hit intentional, elegant limits.
- Upsell surfaces must feel like natural extensions of the workflow, not popups.

## 12. Performance Budget Rule (Hard Limits)

- Main bundle: < 800KB gzipped (target 600KB).
- Per-feature lazy chunks: < 150KB each.
- Audio thread: < 15% CPU on t3.large-equivalent browser during normal use.
- Memory: No more than 150MB sustained for typical 3–5 minute project with stems.
- Re-render budget: < 16ms per frame for any audio-synced UI.

These rules override personal preference or "it might be cool" ideas. When in doubt, choose the simpler, more maintainable, more premium-feeling option that respects CPU limits.