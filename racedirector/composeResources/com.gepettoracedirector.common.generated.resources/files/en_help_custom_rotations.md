# 🔄 Custom Rotations and Lane Sequences (`Setup -> Custom Rotations`)

The Race Director lets you configure custom heat schedules, lane sequences, and turnout lookup tables for tracks with 1 to 8 lanes.

Open **Custom Rotations** through **Setup -> Custom Rotations** in the main menu or through the **Management Hub**.

---

## 1. The Two Custom Rotation Types

Race Director provides two rotation types:

| Type | Badge | Description | Used In Race Rotation |
|---|---|---|---|
| **Matrix Table** | `[ Matrix Table ]` | A lookup table with lane assignments for specific driver turnout counts. | **Custom Matrix (Turnout Table)** |
| **Sequence** | `[ Sequence ]` | An ordered list of track lanes (such as 1 → 3 → 2 → 4) and sit-out heats. | **Custom Sequence (Round Robin)** |

---

## 2. Custom Sequences (`CustomRoundRobin`)

A **Custom Sequence** defines the lane order that drivers follow from heat to heat.

### How It Works
* Each step specifies a track lane from 1 to 8 (for example, `1, 3, 2, 4`).
* Drivers advance through the sequence across successive heats.
* When a driver finishes the sequence, the driver returns to the first step.

### Sit-Outs (Lane 0)
* A sit-out (`0`) pauses the driver for one heat.
* Example: `[1, 2, Sit-Out, 3, 4, Sit-Out]`. Each driver races two lanes, sits out one heat, and repeats the pattern.

### Sequence Editor
* Open the editor in **Custom Rotations** or directly in **Races Setup**.
* Click **+ Lane** to add a lane, or **+ Sit-Out** to add a pause.
* Move steps with the arrow buttons, or delete steps with **✕**.
* The editor validates the sequence and rejects duplicate positive lanes or invalid lane numbers.

---

## 3. Custom Matrix Tables (`Custom`)

The **Custom Matrix Table** format defines heat assignments in a grid for specific driver counts.

### Turnout Matrices
* A rotation chart contains tabs for different field sizes (for example, 4, 5, 6, or 8 drivers).
* Each row represents a heat. Each column represents a lane that contains a driver number or empty slot (`0`).
* Click the delete button `(✕)` on a row to remove a heat. A chart must have at least one heat.

### Fairness Analysis
* Race Director analyzes the matrix in real time.
* **Balanced**: Confirms that every driver runs the same number of heats and visits each lane equally.
* **Unbalanced**: Identifies uneven lane distributions or unequal heat participation.

### Baseline Generators
* Click **Generate Baseline (Standard RR)** or **Generate Baseline (Euro RR)** to generate a starting matrix.
* Edit heats and driver positions as required.

---

## 4. Create and Manage Custom Rotations

### Create a Custom Rotation
Click **+ New** on the Custom Rotations screen. Select the rotation type:
1. **Matrix Table**: Opens the matrix editor.
2. **Sequence**: Opens the sequence builder.

### Filter Rotations
Filter rotations by type or lane count:
* **By Type**: `All Types`, `Matrix Tables`, `Sequences`.
* **By Lane Count**: `All Lanes`, `4 Lanes`, `6 Lanes`, `8 Lanes`.

### Factory Presets
* Pre-seeded presets (such as *USRA 4-Lane Standard*) are included in the default database.
* Factory presets show a `[ Default ]` badge and cannot be deleted or overwritten.
* Saving changes to a default preset creates a new custom copy.
