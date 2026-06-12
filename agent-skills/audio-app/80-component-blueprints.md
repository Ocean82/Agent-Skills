# Component Blueprints

These are high-level structural blueprints, not pixel-perfect designs. Every major surface in Burnt Beats must follow the patterns below.

## 1. Waveform Player + Stem Mixer Blueprint

**Page Layout**:
- Top: Fixed transport bar
- Left (optional): Stem list or project browser (collapsible)
- Center: Large waveform with regions (70–80% width)
- Right: Inspector panel (stem properties, faders, meters)
- Bottom (optional): Mini timeline or zoom bar

**Major Panels**:
- Main waveform canvas (wavesurfer.js)
- Stem inspector (vertical list of stems with solo/mute/gain)
- Region properties (when a region is selected)

**Interaction Zones**:
- Waveform: scrub, zoom, region creation
- Stem list: solo, mute, volume, drag to reorder
- Inspector: detailed controls for selected stem

**Best Control Types**:
- Vertical gain faders
- Toggle buttons for solo/mute
- Linear sliders for send levels
- Segmented control for view modes (waveform / spectrogram / both)

**Animation Style**: Subtle region highlight on hover/selection, smooth playhead movement, 150ms panel slide-in.

**Empty State**: Elegant centered dropzone with music waveform illustration.

**Loading State**: Skeleton waveform + "Analyzing audio..." message.

**Error State**: Clear message + "Retry" button in the inspector.

**Desktop**: Full split-pane layout.
**Mobile**: Waveform full width, inspector as bottom sheet triggered by stem tap.

**Do**: Keep waveform visible at all times during editing.
**Don’t**: Cover the waveform with a modal for routine stem adjustments.

## 2. Piano Roll Blueprint

**Page Layout**:
- Top: Transport + tool controls
- Left: Piano keyboard (scroll-synced)
- Center: Main note grid (Canvas)
- Right: Inspector (selected note properties, scale, quantization)
- Bottom (collapsible): Velocity lane

**Major Panels**:
- Note grid (virtualized Canvas)
- Velocity lane
- Note inspector

**Interaction Zones**:
- Grid: note selection, drag, resize, lasso
- Velocity lane: velocity adjustment
- Keyboard: click to preview pitch

**Best Control Types**:
- Segmented controls for grid resolution and quantization
- Linear sliders for velocity and probability
- Number inputs with steppers for precise values

**Animation Style**: Subtle scale-up on note selection, smooth playhead, 120ms transitions on grid zoom.

**Empty State**: "No MIDI loaded. Import a file or start drawing notes."

**Desktop**: Full 3-column layout.
**Mobile**: Grid becomes primary, inspector as bottom sheet on note tap, keyboard collapsible.

**Do**: Use virtualization and culling for dense projects.
**Don’t**: Render every note when zoomed out — switch to heatmap mode.

## 3. MIDI Conversion Results View Blueprint

**Page Layout**:
- Top: Transport (linked for both sides)
- Left: Original audio waveform + metadata
- Center: Divider with sync toggle
- Right: Converted result (piano roll or rendered waveform) + metadata
- Bottom: Action bar ("Accept & Import", "Re-run", "Download")

**Major Panels**:
- Side-by-side comparison
- Metadata cards
- Confidence visualization (color-coded notes)

**Interaction Zones**:
- Both waveforms/piano rolls: linked scrubbing
- Action bar: primary decisions

**Best Control Types**:
- Large primary buttons
- Toggle for "Play Both"
- Confidence threshold slider (advanced)

**Animation Style**: Smooth linked playback, gentle fade-in of results.

**Empty State**: Not applicable (appears after conversion completes).

**Desktop**: Side-by-side.
**Mobile**: Tabbed view (Original / Converted) with linked transport.

**Do**: Make comparison the hero experience.
**Don’t**: Hide the original after conversion — users need to trust the result.

## 4. Beat Sequencer Blueprint

**Page Layout**:
- Top: Fixed transport
- Left (optional): Pattern browser
- Center: Step grid (largest element)
- Right: Inspector (pad settings, preset browser, variations)
- Bottom (collapsible): Variation strip or sample library

**Major Panels**:
- Step grid
- Pad inspector
- Preset/variation browser

**Interaction Zones**:
- Grid: step toggle, velocity drag, swing visualization
- Inspector: detailed pad controls
- Browser: drag presets onto grid

**Best Control Types**:
- Large segmented controls for step count
- Vertical faders for per-pad volume
- Rotary knobs for swing and humanization (if used)

**Animation Style**: Active steps pulse gently, 150ms transitions on pattern change.

**Empty State**: "Load a kit or start clicking steps."

**Desktop**: Grid-dominant layout with right inspector.
**Mobile**: Grid full width, inspector as bottom sheet on pad tap.

**Do**: Make the grid feel like a premium drum machine.
**Don’t**: Use toy-like colors or chunky plastic aesthetics.

## 5. Export Panel Blueprint

**Page Layout**:
- Triggered from main workspace (right inspector or floating panel)
- Header: "Export Project"
- Body: Format options, quality settings, stem selection, metadata toggles
- Footer: Large "Export" CTA + "Cancel"

**Major Panels**:
- Format segmented control (WAV / MP3 / Stems)
- Quality options
- Stem checkboxes (with estimated sizes)
- Progress bar (during export)

**Interaction Zones**:
- Checkboxes and toggles
- Quality segmented control
- Primary export button

**Best Control Types**:
- Segmented controls
- Checkboxes with clear labels
- Linear progress bar

**Animation Style**: Progress bar fill, subtle success checkmark animation.

**Do**: Present export as a calm, professional workflow.
**Don’t**: Use generic file-save dialogs — make it feel like a music product.

## 6. Preset Browser Blueprint

**Page Layout**:
- Search bar at top
- Category tabs or segmented control
- Grid of preset cards (3–5 columns desktop, 2 on mobile)
- Each card: mini preview + name + "Load" button

**Major Panels**:
- Search + filters
- Card grid
- Preview player (on hover or click)

**Interaction Zones**:
- Cards: load or preview
- Search: filter results

**Best Control Types**:
- Search input with clear button
- Category segmented controls
- Card hover states with subtle lift

**Animation Style**: Card hover scale (1.02×), smooth grid filtering.

**Do**: Make presets feel desirable and high-quality.
**Don’t**: Use low-resolution or generic card designs.

## 7. Upload / Dropzone Blueprint

**Page Layout**:
- Large centered dropzone (or full-screen overlay when dragging)
- Supported formats listed below
- Recent uploads list (optional)

**Interaction Zones**:
- Dropzone: click or drag
- File list: remove or retry

**Best Control Types**:
- Large, elegant dropzone with icon
- Progress indicators per file

**Animation Style**: Border color change and subtle scale on drag-over.

**Do**: Make uploading feel premium and trustworthy.
**Don’t**: Use basic browser file inputs without styling.

## 8. Transport Bar Blueprint

**Page Layout**:
- Fixed top bar across all workspaces
- Left: Play/Pause/Stop (large)
- Center: BPM, time signature, swing, metronome
- Right: Master volume, record arm, current position

**Interaction Zones**:
- Transport buttons
- BPM number input
- Sliders for swing/volume

**Best Control Types**:
- Large icon buttons with clear active states
- Number inputs with steppers
- Compact sliders

**Animation Style**: Minimal — only active state changes.

**Do**: Keep transport always visible and consistent.
**Don’t**: Hide or move transport between views.

## 9. Inspector Panel Blueprint (General)

**Page Layout**:
- Right sidebar (280–360px desktop)
- Header with title of selected object
- Scrollable content area
- Footer with advanced toggle (if needed)

**Content Rules**:
- Group related controls with subtle section dividers
- Use consistent spacing (12–16px between controls)
- Label every control clearly
- Show live values next to sliders/knobs

**Animation Style**: Slide-in from right (200ms), content fade.

**Do**: Make the inspector feel like a high-end plugin panel.
**Don’t**: Cram too many controls — use progressive disclosure.

## 10. Audio Comparison Player Blueprint

**Page Layout**:
- Two side-by-side players (or tabs on mobile)
- Linked transport controls at top
- Visual difference indicators (if applicable)
- Large action buttons at bottom

**Interaction Zones**:
- Waveforms/piano rolls
- Sync toggle
- Play controls

**Best Control Types**:
- Linked playhead
- "Play Both" toggle
- Primary "Accept" button

**Animation Style**: Smooth linked scrubbing, gentle result reveal.

**Do**: Make comparison feel like a professional A/B test.
**Don’t**: Make the converted result the only visible option.

## 11. Premium Upsell Surfaces Blueprint

**Page Layout**:
- Subtle banner or card within the workflow (never full modal unless user is about to hit a hard limit)
- Clear value proposition + "Upgrade" button
- "Why this matters" micro-copy

**Visual Treatment**:
- Slightly elevated surface with cyan accent border
- Beautiful illustration or icon
- Not spammy — feels like a natural extension of the tool

**Do**: Make the upgrade feel desirable and logical.
**Don’t**: Use aggressive popups or dark patterns.

These blueprints ensure every major component in Burnt Beats shares the same premium language, interaction model, and structural logic.