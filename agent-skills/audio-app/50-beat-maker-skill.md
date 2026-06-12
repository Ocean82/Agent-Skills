# Beat Maker / Drum / Sequencer Skill

## Premium Drum Machine Layout

**Default layout** (desktop):
- Top: Transport bar (play/pause, BPM, time signature, swing, master volume)
- Left 60%: Step grid (16–32 steps wide, 8–16 rows tall)
- Right 40%: Inspector panel (selected pad properties, pattern settings, preset browser)
- Bottom (collapsible): Pattern browser / variation strip

**Mobile adaptation**:
- Step grid becomes the full-width hero.
- Inspector collapses into a bottom sheet triggered by tapping a pad.
- Transport stays fixed at top.

**Visual treatment**:
- Dark charcoal background (#0f0f0f)
- Pads: Rounded squares with subtle gradient and very light inner glow when active
- Active step: Bright cyan fill with soft outer glow
- Inactive step: Deep gray with 30% opacity
- Row labels: Clean sans-serif, left-aligned, with small instrument icon

## Row Labeling

- Each row shows:
  - Instrument icon (kick, snare, closed hat, open hat, clap, etc.)
  - Name (editable on double-click)
  - Mute/solo icons (small, always visible)
- Default kit order (top to bottom): Kick, Snare, Closed Hat, Open Hat, Clap, Rim, Tom, Perc, Ride, Crash
- Users can reorder rows by drag-and-drop on the label area.

## Step Density Options

- Segmented control above the grid: 16 / 32 / 64 steps
- Changing density automatically scales existing patterns (or offers "stretch" vs "truncate" choice)
- Visual grid lines adjust accordingly (stronger lines every 4 steps, even stronger every bar)

## Accent / Ghost / Velocity UX

- Primary interaction: Click to toggle step on/off
- Hold + drag vertically on an active step: Adjust velocity (0–127) with live visual feedback (pad brightness changes)
- Ghost notes: Hold Shift while clicking to place a low-velocity (20–40) "ghost" hit
- Accent: Double-click or right-click to mark as accent (velocity 100–127, brighter color)
- Velocity lane (toggleable below grid): Shows all velocities as small bars for quick multi-edit

## Swing Controls

- Horizontal slider in transport bar: 0% – 66% swing
- Visual indicator: Grid lines become slightly offset on swung steps
- Live preview: Pattern plays with swing applied immediately
- "Humanize swing" toggle adds small random variation per step

## Pattern Variations

- "Variations" strip at bottom shows 4–8 pattern slots (A, B, C, D...)
- Clicking a variation switches the active pattern
- "Generate Variation" button uses simple algorithmic rules (add/remove hits, shift timing, change velocity) to create musically plausible alternatives
- User can copy/paste between variations
- "Fill" and "Breakdown" buttons generate one-bar fills or reduced patterns

## Genre Presets

- Large, beautiful preset browser in the right inspector (or full-screen modal on mobile)
- Categories: Hip-Hop, Trap, House, Techno, Rock, Pop, Lo-Fi, Drill, etc.
- Each preset card shows:
  - Mini step grid preview (static)
  - BPM range
  - "Load" button
- Loading a preset replaces current pattern (with undo) or merges into a new variation slot

## Fill / Breakdown / Buildup Generation

- Dedicated buttons in the toolbar:
  - **Fill**: Generates a 1–2 bar fill using the current kit, increasing density and velocity
  - **Breakdown**: Removes hats and percussion, lowers velocities on kick/snare
  - **Buildup**: Gradually adds layers and increases velocity over 4–8 bars
- These are non-destructive — they create new variation slots

## Pattern Save / Recall UX

- "Save Pattern" button opens a small popover with name input + tags
- Saved patterns appear in the left browser panel under "My Patterns"
- Drag from browser directly onto the grid to load
- Version history: Every major change creates an implicit snapshot (accessible via "History" in inspector)

## Best Transport Placement

- Fixed top bar, always visible
- Contains (left to right):
  - Play / Pause / Stop (large, high-contrast)
  - BPM input (editable number)
  - Time signature selector
  - Swing slider (compact)
  - Master volume fader (small)
  - "Record" arm button (red when armed)
  - "Metronome" toggle
- Transport never scrolls away

## Arrangement Between Sequencer Grid, Browser, Transport, Mixer, Inspector

- **Grid** is the hero — largest visual element.
- **Right inspector** owns all contextual controls (pad settings, pattern meta, preset browser).
- **Left browser** owns saved patterns, kits, and imported MIDI.
- **Mixer** lives in a separate tab or bottom drawer — not competing for space with the grid.
- **Transport** is globally fixed.

**Rule**: The step grid must never be smaller than 60% of the available width on desktop.

## "No Toy UI" Rule for Beat Maker

- No chunky plastic-looking pads.
- No bright primary colors or cartoonish icons.
- Every element uses the same premium visual language as the rest of Burnt Beats: subtle gradients, restrained glow, excellent typography, layered depth.
- The beat maker must feel like a $149 desktop drum machine plugin, not a free web toy.
- When in doubt, remove a control rather than add visual noise.

This skill ensures the beat maker is addictive, powerful, and unmistakably premium.