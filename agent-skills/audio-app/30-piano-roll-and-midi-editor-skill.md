# Piano Roll + MIDI Editor Skill

## Recommendation: Custom Implementation vs Library

**Default: Build custom piano roll using Canvas + React**

**Rationale**:
- Existing piano roll libraries have low adoption, inconsistent maintenance, or toy-like visuals.
- A custom implementation gives full control over premium visual language, performance under CPU-only constraints, and exact interaction model required for Burnt Beats.
- Note density in real projects can be high; custom code allows virtualization and efficient rendering.
- The package validation framework (70-...) consistently scores generic MIDI widgets below the threshold for adoption.

**When a library might be acceptable**:
- Only if a new, high-adoption, well-maintained library emerges that scores ≥ 8.5 across all criteria and matches the exact visual/interaction requirements. Re-evaluate quarterly.

## Core Piano Roll Architecture

### Note Grid Rendering

- Use HTML5 Canvas for the note grid (background, grid lines, note blocks).
- Separate canvas layers:
  1. Static grid + scale highlighting
  2. Notes (dynamic, virtualized)
  3. Playhead + selection overlays
  4. Velocity lane (separate or overlaid)
- Virtualize notes: Only render notes visible in current viewport + small buffer.
- Grid: 1/16 or 1/32 resolution vertically (pitch) and horizontally (time).
- Key scale highlighting: Subtle background color on rows belonging to the current key/scale. Darker for root notes.

### Velocity Editing UI

- Dedicated velocity lane below the main piano roll (or toggleable overlay).
- Each note has a vertical bar whose height represents velocity (0–127).
- Drag up/down on the bar to change velocity.
- Multi-select notes and drag one velocity bar to affect all (relative or absolute mode).
- Color intensity of the note block itself can also reflect velocity (darker = higher velocity).

### Quantization UI

- Segmented control in toolbar: Off / 1/4 / 1/8 / 1/16 / 1/32 / 1/64 + "Humanize" toggle.
- Apply button or live preview mode.
- Visual indication: Dotted vertical lines at quantization grid when active.
- Humanize: Small random offset (±10–20ms) applied on quantization.

### Note Manipulation

- **Select**: Click note, Shift+click for multi, Cmd/Ctrl+drag for lasso.
- **Drag**: Move selected notes in time (horizontal) and pitch (vertical). Snap to grid by default; hold Alt for free move.
- **Resize**: Drag left/right edges of note block. Minimum length = 1/64 note.
- **Duplicate**: Cmd/Ctrl+D or drag with Alt key.
- **Delete**: Delete/Backspace key or context menu.
- **Copy/Paste**: Standard shortcuts; paste at playhead position by default.

### Key Scale Highlighting & Snap Behavior

- User selects key and scale (dropdown in inspector).
- Highlighted rows use a warm amber tint at 15% opacity.
- Snap: Always snap to nearest grid line unless modifier key is held.
- Magnetic snap strength: Adjustable in settings (strong / medium / off).

### Playback Head Design

- Bright cyan vertical line (2px) with a small triangle or circle at the top for visibility.
- Smooth movement via `requestAnimationFrame` reading `Tone.Transport.position`.
- Clicking anywhere in the piano roll sets playhead position (and thus Transport time).
- During playback, the head must never cause layout shift or re-render of the entire roll.

### Zoom Model

- Horizontal zoom: Mouse wheel or dedicated zoom bar. Centers on cursor position.
- Vertical zoom: Separate control or pinch gesture; shows more/less octaves.
- Zoom levels: 4×, 8×, 16×, 32× (musical time units).
- Always preserve playhead visibility when zooming.

### Lane Structure

- Top: Piano roll grid (notes)
- Immediately below: Velocity lane (collapsible)
- Optional third lane: Automation (volume, pan, expression) — keep minimal
- Left sidebar: Piano keyboard (scroll-synced with vertical zoom)
- Right inspector: Selected note properties (pitch, velocity, length, probability)

### Inspector Placement

- **Bottom inspector**: Only for very dense global controls (rare).
- **Right inspector** (default): Note properties, quantization settings, scale selector, MIDI channel.
- **Floating toolbar**: When multiple notes selected — quick actions (duplicate, quantize, velocity ramp).
- Never cover the piano roll with a modal for routine editing.

### MIDI Player + MIDI Browser + Track/Layer Selection

- MIDI player: Use Tone.js `Part` or custom scheduler feeding the piano roll notes.
- MIDI browser: Left or bottom panel showing imported MIDI files as cards with mini piano roll preview.
- Track/layer selection: Tabs or segmented control above the piano roll for multiple MIDI tracks/layers within one project.
- Clicking a track in the browser loads it into the active piano roll lane.

### Handling Dense Note Views Elegantly

- Automatic opacity reduction when > 200 notes visible.
- "Heatmap" mode toggle: Notes become colored blocks without individual borders when zoomed out.
- Smart culling: Hide velocity bars below a certain zoom threshold.
- "Focus mode" button that temporarily hides all but the selected track/layer.

### Premium Visual Language Rules (Piano Roll Specific)

- Note blocks: Rounded rectangles with subtle gradient (top lighter).
- Selected notes: Bright outline + slight scale-up (1.02×) with Framer Motion.
- Grid lines: Very subtle (#2a2a2a) for 16ths, slightly stronger for beats and bars.
- Background: Deep charcoal (#111111) with gentle noise texture (very faint).
- Piano keys: Classic black/white with subtle shadow on black keys.
- Avoid neon or toy colors. Use a restrained, high-end palette (deep navy, warm amber accents, clean white text).

This custom approach ensures the piano roll feels like a $200 desktop MIDI editor while staying performant on CPU-only infrastructure.