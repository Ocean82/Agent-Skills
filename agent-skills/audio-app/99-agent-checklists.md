# Agent Checklists

Every implementation task must pass the relevant checklists below before being considered complete.

## Pre-Implementation Checklist

- [ ] Identified the correct skill file(s) from SKILLS-INDEX.md decision tree
- [ ] Consulted the relevant component blueprint(s) in 80-component-blueprints.md
- [ ] Run package evaluation checklist (if any new dependency)
- [ ] Confirmed CPU-only performance budget will not be exceeded
- [ ] Confirmed the change aligns with premium visual language (60-ui-ux-system-skill.md)
- [ ] Identified which drawer/panel type will be used and why
- [ ] Noted mobile/desktop adaptation requirements
- [ ] Confirmed accessibility considerations are addressed

## Package Selection Checklist

- [ ] Completed full scoring framework (70-package-selection-and-validation-skill.md)
- [ ] Created package review document in `/docs/package-reviews/`
- [ ] Average score ≥ 8.5 with no category below 7.0 (or strong justification documented)
- [ ] Confirmed the package is on the approved list or has passed review
- [ ] Documented fallback plan if adopting with conditions
- [ ] Confirmed bundle impact and CPU-only fit

## UI Quality Checklist

- [ ] Uses layered surfaces, subtle depth, and restrained motion
- [ ] Typography hierarchy is clear and premium
- [ ] Color palette matches the defined Burnt Beats system
- [ ] No generic browser inputs or flat buttons unless intentionally minimal
- [ ] Focus states are visible and elegant
- [ ] Empty, loading, and error states feel premium
- [ ] "Does this look like pro music software?" → Yes
- [ ] "Does this feel like a $99–299 desktop tool?" → Yes

## Audio Workflow Checklist

- [ ] All timing uses Tone.js Transport exclusively
- [ ] No setTimeout/setInterval for musical events
- [ ] Waveform/playhead sync implemented via requestAnimationFrame reading Transport
- [ ] Mixer routing follows the documented signal flow
- [ ] Solo/mute/gain implemented at Tone node level
- [ ] Sample loading uses Tone.ToneAudioBuffer with proper caching
- [ ] CPU-sensitive effects limited appropriately
- [ ] Heavy processing routed to backend async queue

## Conversion Workflow Checklist

- [ ] Upload flow uses elegant dropzone with clear feedback
- [ ] Queue is visible and non-blocking
- [ ] Progress feedback is clear and stage-aware
- [ ] Preview uses side-by-side comparison with linked playback
- [ ] Advanced settings are tiered (beginner first, pro expandable)
- [ ] Results are staged before final import
- [ ] Metadata is shown to build user trust
- [ ] Retry and failure states are handled gracefully

## Performance Checklist

- [ ] No unnecessary real-time React re-renders on audio frames
- [ ] Virtualization or windowing applied where note/step density is high
- [ ] Debounce/batching applied to rapid UI updates
- [ ] Audio thread CPU remains under 15% during normal use
- [ ] Memory usage bounded (LRU cache for buffers, explicit disposal)
- [ ] Long files handled with progressive / lower-resolution defaults
- [ ] Export fails gracefully with user feedback

## Release Checklist

- [ ] All agent checklists passed
- [ ] Package review documents created (if applicable)
- [ ] Accessibility tested (keyboard, ARIA, contrast)
- [ ] Mobile/tablet layouts verified
- [ ] Premium visual quality verified against "does this look expensive?" standard
- [ ] Performance budget verified in development mode
- [ ] User settings persistence tested
- [ ] Empty/loading/error states reviewed

## "Does This Look Premium?" Checklist

- [ ] Layered surfaces with subtle shadows and borders
- [ ] Excellent typography hierarchy and spacing
- [ ] Restrained, purposeful use of cyan accent
- [ ] No flat generic SaaS dashboard aesthetics
- [ ] Controls feel substantial and high-quality (faders, knobs, segmented controls)
- [ ] Motion is smooth and communicates state without being flashy
- [ ] Visual language is consistent across waveform, piano roll, beat maker, and mixer

## "Does This Feel Like Pro Music Software?" Checklist

- [ ] Interactions are precise and immediate (< 16ms perceived latency)
- [ ] Musical timing is rock-solid (Tone.js Transport)
- [ ] Advanced power is available but not visually overwhelming
- [ ] Solo/mute/gain/automation feel like a real DAW
- [ ] Piano roll and sequencer do not feel toy-like
- [ ] Conversion workflows build trust through transparency and control
- [ ] The tool feels like it belongs in a professional creator’s workflow

## "Would This Convert Users Better Than a Plain SaaS UI?" Checklist

- [ ] Every surface communicates value and professionalism
- [ ] Upgrade prompts feel like natural extensions of the workflow
- [ ] Free users experience real power but hit elegant limits
- [ ] The product looks and feels worth paying for
- [ ] Visual design creates desire rather than just utility
- [ ] Monetization awareness is present without being spammy

These checklists are the final gate. No feature ships without passing every relevant item.