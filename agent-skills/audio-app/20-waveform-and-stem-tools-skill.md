# Waveform + Stem Tools Skill

## Recommended Waveform Library

**Default: wavesurfer.js (v7+)**

**Why**:
- Excellent maintenance, high adoption, first-class TypeScript support.
- Built-in regions, minimap, timeline, hover, spectrogram, and envelope plugins.
- Precise playhead control and event system that syncs cleanly with Tone.js.
- Reasonable bundle size and good performance on CPU-only browsers.
- Active development and clear upgrade path.

**Alternatives considered and rejected**:
- Custom Canvas/WebGL implementation: Only justified for extremely high-density projects; otherwise overkill and maintenance-heavy.
- Older wavesurfer v3/v4: Deprecated; migrate to v7.
- Other waveform libs with lower adoption or weaker plugin ecosystems: Rejected per package rules.

## When to Use Specific wavesurfer.js Features

- **Regions**: Primary stem boundaries, user-selected crop zones, loop regions, section markers.
- **Minimap**: Always show for projects longer than 60 seconds; optional for short clips.
- **Timeline**: Show time in seconds + bars/beats when musical grid is active.
- **Hover**: Subtle waveform highlight on mouseover for scrub affordance.
- **Spectrogram**: Advanced view only — toggle in inspector; not default (CPU cost).
- **Envelope-style overlays**: Volume automation lanes; keep simple (max 2–3 handles visible at once).

## Stem Separation UI Best Practices

After stem separation completes:

1. **Primary view**: Main waveform with colored region overlays for each stem (drums, bass, vocals, other).
2. **Stem list**: Vertical stack in right inspector showing:
   - Stem name + color indicator
   - Solo / Mute toggle (large, touch-friendly)
   - Volume fader (vertical or horizontal)
   - Waveform thumbnail (mini wavesurfer instance, read-only)
3. **Default behavior**: All stems start unmuted with 0 dB gain. User can immediately solo individual stems.
4. **Interaction**: Clicking a stem in the list should highlight its region on the main waveform.

## Mute / Solo / Gain Controls

- Solo: Exclusive — only one stem soloed at a time (standard DAW behavior). Option to allow additive solo via modifier key.
- Mute: Non-exclusive. Multiple stems can be muted.
- Gain: Smooth 0–100% or dB scale. Use a vertical fader in inspector for pro feel; horizontal slider in compact views.
- Visual feedback: Muted stems show 50% opacity on their waveform region. Soloed stem pulses a subtle glow.

## Overlays, Meters, Transient Markers, Section Markers

- **Transient markers**: Small vertical ticks or triangles on the waveform. Generated automatically or user-added. Clicking jumps playhead.
- **Section markers**: Larger labeled regions (Verse, Chorus, Drop). User can rename and recolor.
- **Meter displays**: Peak + RMS meters per stem in the inspector (lightweight Canvas or SVG implementation).
- **Overlays**: Keep to 3–4 maximum visible at once. Use subtle colors with good contrast against the waveform.

## Interaction Patterns (Prioritized Order)

1. **Scrubbing**: Click + drag on waveform. Playhead follows immediately. Audio scrubs if playing.
2. **Zooming**: 
   - Mouse wheel on waveform → zoom centered on cursor.
   - Double-click → zoom to fit selection or full track.
   - Dedicated zoom bar below waveform for precision.
3. **Selecting / Cropping**: Drag to create region. Handles on region edges for resize. "Crop to region" button in inspector.
4. **Dragging regions**: Move entire stem regions left/right (time offset). Useful for alignment after separation.
5. **Previewing**: Hover + spacebar or click play icon on stem thumbnail → preview only that stem.
6. **Lasso / multi-select**: Cmd/Ctrl + drag for multiple regions (rare but supported for power users).

All interactions must feel immediate (< 16ms perceived latency).

## Export Options Presentation

- Primary export button always visible in top bar.
- Clicking export opens a **right inspector panel** (not modal) with:
  - Format selection (WAV, MP3, stems as separate files)
  - Quality / bitrate options
  - Stem selection checkboxes (default: all)
  - "Include project metadata" toggle
  - Large "Export" CTA at bottom
- For stem exports, show estimated file sizes.
- Progress shown as linear bar in the panel; success replaces panel content with download links.

## Drawer / Panel / Modal Decision Guide for Audio Editing

- **Right inspector drawer** (persistent or toggleable): Stem list, region properties, volume automation, export settings. Default location for most audio editing controls.
- **Bottom utility drawer**: Only for very long lists (e.g., full sample browser) or when user needs to keep main waveform visible while browsing.
- **Floating inspector**: Use for transient "quick edit" popovers (velocity, fade length) that appear near the selected region.
- **Modal**: Only for destructive confirmations (delete stem, discard changes) or complex multi-step wizards (batch export settings).
- **Left navigation drawer**: Never for audio editing — reserved for project navigation and tool switching.
- **Popover**: Small menus (stem color picker, marker type).
- **Light-dismiss panel**: Region context menu on right-click or long-press.
- **Full-screen editor takeover**: Only for detailed stem editing when the user explicitly enters "focus mode".

**Rule**: Keep the main waveform visible at all times during editing. Avoid covering it with modals unless the task is purely administrative.

## Inline vs Secondary Panel Content

**Inline (on the waveform or immediately adjacent)**:
- Playhead
- Region boundaries and handles
- Transient markers
- Quick solo/mute icons on stem thumbnails

**Secondary panel (right inspector)**:
- Detailed stem properties
- Volume faders and meters
- Automation lanes
- Export options
- Advanced settings (spectrogram toggle, analysis tools)

## CPU and Bandwidth Safe Defaults

- Load waveform data progressively (wavesurfer peaks + full audio buffer only when user zooms in).
- Limit simultaneous mini-waveform instances to 4 (one per stem).
- Defer spectrogram rendering until user explicitly opens that view.
- For long files (> 10 minutes), default to lower resolution waveform and offer "load full resolution" button.
- Never auto-play separated stems on load — wait for explicit user action.

## Visual Language for Waveform Tools

- Waveform color: Deep charcoal with bright cyan playhead.
- Stem regions: Distinct, saturated but not neon colors (e.g., drums = warm orange, bass = cool blue, vocals = soft purple).
- Selection: Subtle white highlight with 2px border.
- Handles: Small, rounded, high-contrast, with clear grab affordance.
- Empty state: Elegant centered illustration + "Drop audio here or click to upload" with subtle gradient background.

This skill ensures waveform and stem interactions feel precise, musical, and premium while respecting CPU limits.