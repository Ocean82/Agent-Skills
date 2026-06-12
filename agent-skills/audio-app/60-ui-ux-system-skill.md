# UI/UX System Skill

This is the most critical file. Every visual and interaction decision must align with the principles below.

## Visual Direction for Burnt Beats

**Core aesthetic**: Modern music-tech workstation with pro-DAW DNA but cleaner, more focused, and more beautiful than traditional DAWs.

- **Color palette**:
  - Background: #0a0a0a (near black)
  - Surface 1 (panels): #121212
  - Surface 2 (elevated): #1a1a1a
  - Accent: #00d4ff (bright cyan — used sparingly for active states and CTAs)
  - Secondary accent: #ff9500 (warm amber for warnings, accents on dark)
  - Text primary: #ffffff
  - Text secondary: #a0a0a0
  - Borders: #2a2a2a (subtle)

- **Typography**:
  - Headings: Inter or SF Pro Display, 600–700 weight
  - Body: Inter or system-ui, 400–500 weight
  - Monospace for BPM, timings, code-like values: JetBrains Mono or SF Mono
  - Never use default browser fonts.

- **Depth and layering**:
  - Use 1–2px borders + very subtle box-shadows (0 4px 20px rgba(0,0,0,0.4))
  - Elevated panels have slightly lighter background + stronger shadow
  - Active elements receive a 1px cyan border + soft glow

- **Motion principles**:
  - 120–180ms duration for most transitions
  - Ease: cubic-bezier(0.23, 1, 0.32, 1) (premium "snappy but smooth")
  - Only animate what communicates state or hierarchy
  - Disable non-essential animations when CPU > 60%

- **Iconography**: Use a consistent, high-quality icon set (Phosphor, Heroicons, or custom SVG). All icons 1.5× stroke weight for clarity at small sizes.

The goal: Every screen should make a user think "this feels expensive and professional."

## Drawer Taxonomy (Detailed)

### Left Navigation Drawer
- **When to use**: Primary app navigation, project switching, tool selection (Beat Maker, Piano Roll, Waveform, Conversions, Library).
- **When NOT to use**: Never for contextual editing controls.
- **Content**: Logo + nav items with icons, recent projects list, user avatar.
- **Audio workflow example**: Clicking "Piano Roll" in left nav loads the piano roll workspace while preserving current project state.

### Right Inspector Drawer (Most Important for Audio)
- **When to use**: Properties of selected object (note, stem, pad, region, track).
- **When NOT to use**: Global settings or long lists.
- **Content**: Contextual controls, faders, toggles, small previews.
- **Audio examples**:
  - Piano roll: Selected note velocity, length, probability
  - Waveform: Selected stem gain, solo/mute, automation
  - Beat maker: Selected pad velocity curve, sample settings
  - Mixer: Track EQ, sends, routing

### Bottom Utility Drawer
- **When to use**: Long lists (sample browser, pattern library, conversion queue, history) that benefit from remaining visible while main content stays open.
- **When NOT to use**: Short contextual actions or single-object properties.
- **Content**: Scrollable lists, mini previews, bulk actions.
- **Audio examples**: Full sample library, saved beat patterns, conversion job queue.

### Floating Drawer / Panel
- **When to use**: Transient, high-priority actions that need to stay above content (quick export, preset browser, command results).
- **When NOT to use**: Permanent state or complex multi-step flows.
- **Content**: Compact forms, lists with search, action buttons.
- **Audio example**: Floating "Export" panel that appears when user clicks export but doesn't cover the entire workspace.

### Persistent Side Sheet
- **When to use**: Secondary persistent workspace (MIDI browser, stem list, preset manager) that user wants visible alongside main editor.
- **When NOT to use**: When it would crowd the primary editing surface.
- **Content**: Browsers, lists, mini-editors.
- **Audio example**: Persistent MIDI file browser on the left while piano roll is active in center.

### Temporary Sheet
- **When to use**: Mobile/tablet inspector replacement or temporary detailed view.
- **When NOT to use**: Desktop primary workflow.
- **Content**: Same as right inspector but presented as a sheet from bottom or side.

### Command Bar / Command Palette
- **When to use**: Power-user navigation, quick actions, search across project.
- **When NOT to use**: Primary navigation (use left drawer instead).
- **Content**: Search input + filtered results with keyboard navigation.
- **Audio example**: Type "quantize" or "export stems" to trigger those actions without clicking menus.

### Popover
- **When to use**: Small menus, color pickers, quick settings, context actions on right-click.
- **When NOT to use**: Any form with more than 4–5 controls.
- **Content**: Compact lists or controls.
- **Audio example**: Right-click on a piano roll note → popover with "Duplicate", "Delete", "Velocity ramp".

### Dropdown
- **When to use**: Single-select options (key signature, instrument preset, export format).
- **When NOT to use**: When the list is long or requires search (use command palette or sheet instead).

### Modal
- **When to use**: Destructive confirmations, complex wizards, onboarding, login, payment flows.
- **When NOT to use**: Routine editing or settings (use inspectors/drawers instead).
- **Content**: Focused, single-purpose content with clear primary/secondary actions.

### Light-Dismiss Panel
- **When to use**: Context menus, quick inspectors that should disappear on outside click or escape.
- **When NOT to use**: Any state that must persist.

### Full-Screen Editor Takeover
- **When to use**: "Focus mode" for complex editing (detailed stem editing, long piano roll sessions, detailed automation).
- **When NOT to use**: Routine work.
- **Content**: Maximized editor with minimal chrome.

## Slider and Bar Taxonomy

### Linear Sliders
- **Best use**: Volume, pan, swing, threshold, sensitivity.
- **Poor use**: Precise musical timing (use number input + stepper instead).
- **Desktop**: Drag with live value tooltip.
- **Touch**: Larger hit area, haptic feedback on value change.
- **Accessibility**: ARIA slider with value announcement.
- **Premium styling**: Track with subtle gradient, thumb with soft shadow and cyan accent when active.

### Rotary Knobs
- **Best use**: Frequency (EQ), resonance, depth, rate — anything angular or "feel-based".
- **Poor use**: Linear values like gain in dB (use linear slider).
- **Desktop**: Click + drag vertically or circular motion.
- **Touch**: Circular gesture with good touch target.
- **Accessibility**: Keyboard arrow keys for fine control + large step.
- **Premium styling**: Dark circular background, glowing indicator line, value displayed in center or beside.

### Segmented Bars / Controls
- **Best use**: Step count (16/32/64), quantization, quality presets, view modes.
- **Poor use**: Continuous values.
- **Desktop/Touch**: Tap to select.
- **Accessibility**: Role="tablist" or radio group.
- **Premium styling**: Dark background with active segment in cyan with soft glow.

### Stepped Controls
- **Best use**: Discrete musical values (note lengths, divisions, octaves).
- **Premium styling**: Clean buttons or segmented control with excellent typography.

### Range Sliders (Dual-Handle)
- **Best use**: Frequency range (low/high cut), velocity range, time selection.
- **Premium styling**: Connected track between handles, clear min/max labels.

### Gain Faders
- **Best use**: Mixer channel strips, stem volume.
- **Desktop**: Vertical fader with dB scale beside it.
- **Touch**: Larger thumb, optional horizontal layout on mobile.
- **Premium styling**: Long, elegant fader with subtle tick marks, value in dB above or beside.

### Transport Scrub Bars
- **Best use**: Waveform timeline, piano roll timeline.
- **Behavior**: Click to jump, drag to scrub, double-click to set loop points.
- **Premium styling**: Thin line with bright playhead, subtle progress fill.

### Playhead Timelines
- **Best use**: All time-based views (waveform, piano roll, sequencer).
- **Premium styling**: 2px cyan line with small indicator shape at top, never causes layout shift.

### Zoom Bars
- **Best use**: Below waveform or piano roll for precise zoom control.
- **Behavior**: Drag handles to set visible range, scroll wheel also works.
- **Premium styling**: Miniature version of the content with visible range highlighted.

### Envelope Handles
- **Best use**: Volume automation, fade in/out on regions.
- **Behavior**: Drag to adjust, double-click to add/remove point.
- **Premium styling**: Small rounded handles with high contrast.

### Waveform Selection Handles
- **Best use**: Region selection, crop zones.
- **Premium styling**: Vertical lines with grab affordance (small circles or squares).

### Velocity Lane Bars
- **Best use**: Piano roll velocity editing.
- **Behavior**: Drag up/down on individual bars or across multiple.
- **Premium styling**: Thin bars with rounded tops, color intensity matching velocity.

### Meter Displays
- **Best use**: Peak/RMS meters in mixer and stem inspector.
- **Premium styling**: Vertical bar with gradient (green → yellow → red), peak hold indicator, clean typography for dB value.

## Tool-Selection Patterns

- **Left rail**: Primary tool switching (Waveform, Piano Roll, Beat Maker, Conversions, Library). Persistent and always visible on desktop.
- **Top tabs**: Only within a single major workspace (e.g., tabs for "Edit", "Arrange", "Mix" inside the waveform tool).
- **Floating palettes**: Rare — only for advanced transient tools (lasso options, brush tools) that appear near the cursor.
- **Inspectors**: Contextual properties of the currently selected item.
- **Segmented controls**: Quick mode switches inside a tool (16 vs 32 steps, view modes).
- **Mode switches**: Large, prominent toggles for "Edit" vs "Play" vs "Record" when the distinction is critical.

**Rule to prevent confusion**: Never have more than two levels of tool selection visible at once. Primary (left rail) → Secondary (tabs or segmented) is the maximum.

This system creates a cohesive, premium, workstation-grade experience across every feature of Burnt Beats.