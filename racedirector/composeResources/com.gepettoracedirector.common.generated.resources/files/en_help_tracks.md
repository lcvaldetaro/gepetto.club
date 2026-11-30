# 🏎️ Tracks Setup and Track Editor (`Setup -> Tracks`)

Use the **Tracks Setup** screen to configure track layouts, lane colors, and timing hardware.

---

## 📱 Screen Layout

* **Desktop and Wide Screens (720 dp or more)**:
  - Shows the track list on the left.
  - Shows track details, lane colors, lane lengths, and hardware interfaces on the right.
* **Mobile and Compact Screens (less than 720 dp)**:
  - Shows a scrollable card list. Tap a card to see details or edit the track.

---

## 🛠️ Track Management Controls
* **`+ Add Track`**: Creates a new track layout.
* **`Edit Track`**: Opens the selected track in the Track Editor.
* **`Delete Track`**: Removes the selected track from the database.

---

## 🎨 Track Editor Features
* **Track Properties**:
  - **Track Name**: Enter the name of the track (for example, *Gepetto Motor Speedway*).
  - **Track Sections Resolution**: Enter the number of segments per lap for telemetry (default: 100).
* **Lane Configuration**:
  - **`+ Add Lane` and `Remove`**: Configure 1 to 8 physical lanes.
  - **Reorder (`▲` / `▼`)**: Move lanes up or down to match physical wiring.
  - **Colors**: Select lane background colors and contrasting text colors.
  - **Length**: Enter lane length in millimeters or inches.
* **Fractional Last Laps Defaults**:
  - Sets track-level defaults for partial lap scoring using the same 3 cascaded switches (**Fractional Last Laps**, **Automatic Calculation**, **Allow Finish**).
  - When saved, these settings automatically upload to connected **Gepetto Slot Car Lap Counter** cameras via `UPDATE_TRACK`.
* **Camera Timing Interface**:
  - **`+ Gepetto Camera`**: Connects to a **Gepetto Slot Car Lap Counter** camera over WebSockets.
* **Toolbar Actions**:
  - **`Save Track`**: Saves changes to the database.
  - **`Save As New (Copy)`**: Saves a copy of the track with a new name.
  - **`Undo` / `Redo`**: Reverses or restores edits.
  - **`Cancel`**: Discards unsaved edits.
