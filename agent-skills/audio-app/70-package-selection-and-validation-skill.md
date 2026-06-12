# Package-Sourcing + Validation Skill

This skill defines exactly how an AI agent must evaluate and document every package decision.

## Scoring Framework (0–10 per Category)

For any candidate package, create a review document with the following scores:

1. **Maintenance Score**
   - 10 = Released in last 3 months, active contributors > 5, clear roadmap
   - 7 = Released in last 12 months, at least 1 active maintainer
   - 4 = Last release 12–24 months ago
   - 0 = Abandoned or > 24 months since last release

2. **Adoption Score**
   - 10 = > 50k weekly downloads + > 10k GitHub stars + multiple large production users
   - 7 = > 10k weekly downloads + > 2k stars
   - 4 = > 1k downloads but limited evidence of production use
   - 0 = < 1k downloads or unknown

3. **Docs Quality Score**
   - 10 = Excellent TypeScript examples, comprehensive guides, active docs site, migration guides
   - 7 = Good docs with examples but gaps
   - 4 = Basic README only
   - 0 = Poor or outdated docs

4. **Accessibility Score**
   - 10 = Full ARIA, keyboard navigation, screen reader tested, WCAG AA/AAA
   - 7 = Basic ARIA and keyboard support
   - 4 = Minimal accessibility
   - 0 = No accessibility considerations

5. **Performance Fit Score** (CPU-only t3.large + browser audio thread)
   - 10 = Lightweight, tree-shakeable, proven low CPU impact in audio contexts
   - 7 = Acceptable with some optimization
   - 4 = Noticeable overhead or heavy dependencies
   - 0 = Heavy or unsuitable for audio/workstation use

6. **Bundle Impact Score**
   - 10 = < 30KB gzipped, excellent tree-shaking
   - 7 = 30–80KB gzipped
   - 4 = 80–150KB
   - 0 = > 150KB or poor tree-shaking

7. **Extensibility Score**
   - 10 = Designed for extension, clear plugin/extension points, good TypeScript
   - 7 = Can be extended with moderate effort
   - 4 = Possible but hacky
   - 0 = Not designed for extension

8. **AI-Agent Friendliness Score**
   - 10 = Predictable API, excellent types, clear mental model, good error messages
   - 7 = Mostly clear with some quirks
   - 4 = Inconsistent or poorly typed
   - 0 = Difficult to reason about or use correctly

9. **SSR/Client Compatibility Score**
   - 10 = Works perfectly in Vite/React/SSR with zero hacks
   - 7 = Works with minor configuration
   - 4 = Requires workarounds or polyfills
   - 0 = Breaks SSR or requires heavy client-only hacks

10. **TypeScript Quality Score**
    - 10 = First-class TypeScript, zero `any`, full inference
    - 7 = Good types with occasional `any`
    - 4 = Partial types or many `any`
    - 0 = JavaScript only or broken types

11. **CPU-Only Fit Score**
    - 10 = Explicitly designed or proven for CPU-only environments, no GPU/WebGL required
    - 7 = Works on CPU but may benefit from GPU
    - 4 = Degrades significantly without GPU
    - 0 = Requires GPU or has hard GPU dependency

## Adoption Thresholds

- **Safe to adopt**: Average score ≥ 8.5 AND no category below 7.0. Document decision with scores.
- **Requires justification**: Average 7.0–8.4 or any category 6.0–6.9. Must provide fallback plan and performance test results.
- **Reject**: Any category < 6.0 or average < 7.0. Consider custom implementation instead.

## When Custom Implementation Is Better

- Piano roll widgets (current ecosystem scores too low on adoption + maintenance + visual quality)
- Complex custom interactions not well served by existing components
- Any UI pattern that is core to Burnt Beats' premium identity
- When the package would require heavy modification or forking

## Package Review Template (Mandatory Before Any New Import)

Create a file in `/docs/package-reviews/[package-name]-review.md` with this structure:

```markdown
# [Package Name] Review

**Date**: YYYY-MM-DD
**Reviewed by**: [Agent or human]

## Scores
- Maintenance: X/10 — reason
- Adoption: X/10 — reason
- Docs: X/10
- Accessibility: X/10
- Performance Fit: X/10
- Bundle Impact: X/10
- Extensibility: X/10
- AI-Agent Friendliness: X/10
- SSR/Client: X/10
- TypeScript: X/10
- CPU-Only Fit: X/10

**Average**: X.X

## Decision
- [ ] Adopt
- [ ] Adopt with conditions
- [ ] Reject — use custom implementation
- [ ] Reject — use alternative: [name]

## Justification
[2–4 sentences explaining why this meets or fails the thresholds]

## Fallback Plan (if adopting with conditions)
[What we do if performance or maintenance issues arise]

## References
- npm page
- GitHub
- Bundle size analysis link
- Any production usage examples found
```

## How the Agent Must Document Decisions

1. Run the scoring framework on any package not explicitly approved in this skill pack.
2. Create the review file before writing any import statement.
3. Reference the review file in code comments or commit messages.
4. Re-evaluate any package whose average score drops below 8.0 after a major version or 12 months.

## Currently Approved Packages (High Confidence)

These packages have already passed the framework with high scores and are the defaults:

**Frontend**
- React 18 + Vite
- TypeScript
- Tailwind CSS (with custom config for premium aesthetic)
- shadcn/ui + Radix UI primitives
- Framer Motion (restrained use)
- Tone.js
- wavesurfer.js (v7)
- react-resizable-panels
- Zustand (state management)
- React Hook Form + Zod (forms)

**Backend**
- Node/Express or FastAPI (Python) as already established
- BullMQ or Celery for job queues (as appropriate to stack)

**No other packages** should be added without completing the full review template and meeting the threshold.

This skill enforces disciplined, production-grade package selection that protects long-term maintainability and performance under CPU-only constraints.