# ⏱️ Active Race: Heat Live Timing and Leaderboard

The **Active Race** screen shows **Heat Live Timing** and the **Leaderboard**. It is the main race control screen.

---

## 📱 Live Timing Dashboard

* **Desktop and Wide Screens (720 dp or more)**:
  - **Left Area**: The **Live Timing Table** shows lane numbers, lane colors, driver names, laps, best laps, last laps, total time, and a live fuel gauge and percentage when fuel simulation is enabled. Click a row to open **Single Lane Live Timing** (`ActiveLaneView`).
  - **Right Area**:
    1. **Race Flag Panel**: Shows the race flag (`GREEN`, `YELLOW`, `RED`, `WHITE`, or `FINISH`).
    2. **Heat Counter Panel**: Shows the heat number and total heats (`HEAT X OF Y`).
    3. **Vertical Leaderboard**: Shows a compact summary of standings and each driver's fuel percentage when fuel simulation is enabled. Click it to open the full **Leaderboard** (`ActiveLeaderboardView`).
    4. **Fast Lap Records Panel**: Shows the all-time best lap, all-time best score, race fast lap, and heat fast lap.
    5. **Next Heat Preview Panel**: Shows scheduled drivers and lanes for the next heat.
* **Mobile and Compact Screens (less than 720 dp)**:
  - **Header Bar**: Shows the race name, status badge, menu button, and a link to the full leaderboard.
  - **Status Row**: Shows the flag panel and heat counter.
  - **Toolbar**: Shows race control buttons.
  - **Timing Cards**: Shows full-width cards with lane timing metrics and a live fuel gauge and percentage when fuel simulation is enabled. Tap a card to open **Single Lane Live Timing**.

---

## 🕹️ Live Action Toolbar Controls

When you have Director or Admin permissions, the toolbar provides these controls:

* **`SNAP`** *(when camera is connected)*: Captures a reference image for optical lap detection.
* **`STOP`** *(when camera is connected)*: During an allow-finish period, the **Stop (Camera)** button ends the heat immediately and awards `0` fraction to cars that have not yet crossed the finish line. In other states, stops optical camera processing.
* **`Start` / `Pause` / `Resume`**:
  - `Start`: Starts the countdown timer for the current heat.
  - `Pause`: Pauses the heat timer and sets yellow flag without sending stop to the camera, allowing allow-finish sequences on the camera to continue.
  - `Resume`: Resumes a paused heat.
* **`Next Heat`**: Completes the active heat and advances to the next heat.
* **`Restart Heat`**: Resets the heat timer and laps to zero to run the heat again.
* **`Skip Heat`**: Ends the heat immediately and advances without recording more laps.
* **`Defer Heat`**: Moves the current heat to the end of the rotation schedule.
* **`End Race`**: Ends the race immediately, saves final standings, and opens the results window.

### Manual Fractional Laps Dialog
When `NoneManualSegments` is active, a dialog opens automatically at heat end across all connected Race Director displays and the camera. Officials adjust car percentages (0..99) using `-10 / -1 / +1 / +10` stepper buttons. The first submission from any client or camera resolves the heat.

### Save and Export Menu
* **Save Race**: Saves the current race session to the database.
* **Export to CSV**: Exports telemetry data to a CSV file.
* **Export to Excel**: Exports results to an `.xlsx` workbook.
* **Export to PDF**: Creates a printable race summary report.

> **📱 Android File Locations:**
> The application saves exported files directly to your **Downloads** folder:
> - CSV: `{RaceName}_export.csv`
> - Excel: `{RaceName}_export.xlsx`
> - Report: `{RaceName}_report.html`

---

## 🏆 Leaderboard (`ActiveLeaderboardView`)

Tap the Leaderboard banner or the vertical leaderboard card to open the full-screen **Leaderboard**:

* **Layouts**:
  - **Portrait**: Displays one driver per row with timing and score data.
  - **Landscape**: Displays two drivers per row in a two-column card layout.
* **Display Modes**:
  - **Compact View**: Shows the maximum number of drivers on one screen.
  - **Card View**: Displays large cards for spectator monitors and pit displays.
* **Leaderboard Metrics**:
  - Gold, silver, and bronze badges for the top three positions.
  - Track status badge: Lane color badge, `ON TRACK`, or `IN PITS`.
  - Total laps and points score.
  - Gap to the leader and interval to the car ahead.
  - Best lap time, average lap time, median lap time, and total time.
  - Fuel level gauges when fuel simulation is active.

---

## 🏎️ Single Lane Live Timing (`ActiveLaneView`)

Tap a lane card or row in Heat Live Timing to open **Single Lane Live Timing**:

* **Driver Dashboard**:
  - **Header Banner**: Displays the driver name, team or car, lane color, rank, total laps, gap, and interval.
  - **Metric Cards**: Shows last lap time, best lap time, average lap time, and consistency variance.
  - **Fuel Status**: Shows remaining fuel percentage, estimated laps, and consumption rate when fuel mode is active. During a pit stop, the fuel card turns cyan, shows **PIT**, and the fuel level increases in real time.
  - **Recent Laps Table**: Lists recent lap times with faster (`▲`) or slower (`▼`) indicators and personal best (`PB`) highlights.
  - **Records Bar**: Shows session best, heat fastest, and track record lap times.
* **Lane Selector**:
  - Use the lane buttons (`L1`, `L2`, `L3`) at the top of the screen to switch between lanes.
