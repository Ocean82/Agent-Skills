# Audio-to-MIDI + MIDI-to-Audio Conversion Workflows Skill

## Overall Philosophy

Conversion features are high-value, revenue-oriented workflows. The UI must communicate trust, progress, and control at every step. Users should feel they are using a professional tool, not a black-box web service.

## Upload Flow

1. **Primary entry point**: Large, elegant dropzone in the center of the conversion page or as a floating action in the main workspace.
   - Visual: Subtle gradient background, music-note icon, text "Drop audio or MIDI here" + "or click to browse".
   - Supported formats clearly listed below: WAV, MP3, FLAC, MIDI.
2. **Drag feedback**: On drag-over, the dropzone gains a bright cyan border and scales slightly (1.01×).
3. **File validation**: Immediate client-side check for format and size (< 50MB recommended). Show clear error if invalid.
4. **Multiple files**: Support batch upload with a queue preview list.

## Queue Flow

- After upload, the file enters an async job queue (managed by backend).
- UI shows a **persistent queue panel** (bottom utility drawer or right inspector) listing:
  - File name + size
  - Job type (Audio→MIDI or MIDI→Audio)
  - Status: Queued / Processing / Completed / Failed
  - Estimated time remaining (when available)
- Jobs are processed FIFO with priority for paying users.
- User can reorder or cancel queued jobs (with confirmation for paid jobs).

## Progress Feedback

- **Inline progress**: On the main conversion card, show a clean linear progress bar with percentage and current stage ("Analyzing...", "Extracting pitch...", "Generating MIDI...").
- **Detailed log** (expandable in inspector): Timestamped steps for power users.
- **Non-blocking**: User can continue working in other parts of the app while conversion runs.
- **Visual treatment**: Progress bar uses the premium cyan accent with subtle pulse when active.

## Preview Flow

- On completion:
  - Automatic switch to a **comparison view** (see 80-component-blueprints.md for "audio comparison player").
  - Original audio waveform on left, converted result (MIDI piano roll or rendered audio) on right.
  - Sync playhead across both sides.
  - "Play Original" / "Play Converted" / "Play Both" controls.
- For Audio→MIDI: Show piano roll preview with note confidence coloring (green = high, yellow = medium, red = low).
- For MIDI→Audio: Render a quick Tone.js preview using a default piano or selected instrument preset.

## Retry and Failure Handling

- Failed jobs show a clear error message + "Retry" button.
- Common failures (file too long, unsupported format, low confidence) have specific, helpful messages.
- After 3 failures, offer to contact support or adjust advanced settings.
- Never leave the user with a silent failure — always surface the state.

## Advanced Settings Tiering

**Beginner tier** (default visible):
- Target instrument / soundfont
- Basic quality preset (Fast / Balanced / High Quality)
- "Clean up notes" toggle (removes very short/low-velocity notes)

**Pro tier** (expandable section or "Advanced" toggle):
- Confidence threshold slider (0.5–0.95)
- Quantization strength
- Pitch bend detection sensitivity
- Polyphony limit
- Tempo detection options
- Stem isolation before conversion (if stems available)

**Rule**: Hide advanced settings by default. Show them only after the user has run at least one conversion or explicitly clicks "Show advanced options".

## Where to Place Conversion Settings in UI

- **Before upload**: Global conversion settings in a right inspector panel that persists across the conversion workflow.
- **Per-job**: Quick settings accessible from the queue item (click to edit before processing starts).
- **Post-conversion**: Settings that affect re-processing are available in the comparison view.

## Staging Results Before Final Export

- Converted MIDI or audio stays in a temporary "Results" bin (visible in left browser panel).
- User can:
  - Drag result into the main project (piano roll or mixer)
  - Compare multiple conversion attempts
  - Adjust settings and re-run (creates a new version)
  - Delete unwanted versions
- Only when the user explicitly "Accepts" a result does it become part of the permanent project.

## Metadata Shown After Conversion

For Audio→MIDI results:
- Detected BPM + time signature
- Estimated key
- Note count
- Average confidence score
- Processing time
- Original file duration vs MIDI duration

For MIDI→Audio:
- Rendered instrument preset used
- Total notes rendered
- Peak level
- Processing time

Display this metadata in a clean, card-style inspector panel next to the comparison view. Use subtle icons and good typography.

## Original vs Converted Comparison

- Side-by-side layout (desktop) or tabbed (tablet/mobile).
- Linked playback: Scrubbing one side moves the other.
- Visual difference highlighting: For MIDI, overlay original pitch trace if available.
- "Accept & Import" large primary button.
- "Re-run with different settings" secondary action.
- "Download raw result" tertiary action.

This workflow builds user confidence through transparency, control, and beautiful presentation of results.