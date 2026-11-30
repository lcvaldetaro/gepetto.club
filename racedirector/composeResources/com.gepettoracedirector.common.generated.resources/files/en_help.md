# Gepetto Race Director User Guide

Welcome to **Gepetto Race Director**, a race management system for slot car racing. The application connects to the **Gepetto Slot Car Lap Counter** camera system. It provides live telemetry, heat scheduling, driver rosters, championships, and race history.

---

## 📷 Use the Gepetto Camera with Race Director

**Gepetto Race Director** manages races for the **Gepetto Slot Car Lap Counter** optical timing application:
* **Position the Camera**: Place the camera directly above the start and finish line. Point the camera down at the track lanes.
* **Network**: Connect both devices to the same local Wi-Fi network. (If both applications run on computers, they can run on the same computer).
* **Track Configuration**: The default track in Race Director is configured for the camera. For custom tracks, open **Setup -> Tracks** and configure **+ Gepetto Camera** under Camera Timing Interface.
* **Verify Connection**:
  1. Open **Race Control**, select your track, and click **Initialize Race Session**.
  2. On the **Active Race** screen, check the **Camera Status Badge** in the toolbar to confirm the WebSocket connection.
  3. Click **SNAP** on the toolbar to capture a reference image and verify two-way communication.
* **Race Synchronization**: Starting a heat in Race Director or on the camera synchronizes countdowns and live lap detection in real time.

---

## 🚀 Quick Start: Start Your First Race

Follow these five steps to set up and start a slot car race:

1. **Verify the Server Status**:
   - Check the **Server Status Badge** in the top-right corner of the window. Make sure it shows `SERVER ONLINE`.
   - If the badge shows `SERVER OFFLINE`, open **Settings**.
   - Set **Run local Server** to `ON`.
   - Make sure that the **Server Port** is set to `8077`.
   - Restart the application.
   - *Note: On Desktop, the local server runs by default. On Android, the server is off by default to save battery.*

2. **Add Setup Data**:
   - Open **Setup -> Drivers** and add drivers.
   - Open **Setup -> Tracks** and create a track layout (for example, a 4-lane track).
   - Open **Setup -> Races** and create a race format (for example, a 5-lap Round Robin rotation).

3. **Configure Race Control**:
   - Open **Race Control** from the main menu or navigation bar.
   - **On Desktop and Wide Screens**:
     - In the **Racing Drivers** section, click **`+`** or **Add All** to add drivers to **Selected Participants**.
     - In the **Race Session Configurator** section, select your track, select **Race** mode, and choose your race template.
     - Select **Enable Demo Mode** if you test without physical hardware.
   - **On Mobile and Compact Screens**:
     - Open the **Racing Drivers** tab, select drivers, and tap **Done, Go to Race Setup**.
     - Select your track, select your race template, and configure Demo Mode.

4. **Connect the Camera (For Real Races)**:
   - Connect the device running the **Lap Counter** camera to the same local network as the **Race Director**.
   - Open the camera screen on the Lap Counter before you start the race.
   - *Note: Demo mode does not require a camera.*

5. **Initialize and Start the Race**:
   - Click **Initialize Race Session**.
   - The application shows the **Active Race** screen.
   - Click **Start** on the toolbar to start racing.

---

## 🏁 Race Control

Use the **Race Control** screen to select drivers, choose race formats, select the track, and start a race session.

### Screen Layout Across Devices
* **Desktop and Wide Screens (720 dp or more)**:
  - **Left Column**: **Racing Drivers** (driver selection and pool controls).
  - **Right Column**: **Race Session Configurator** (championship, race format, track, and demo mode).
* **Mobile and Compact Screens (less than 720 dp)**:
  - **Race Setup** tab: Select the database, championship, race format, track, and demo mode.
  - **Racing Drivers** tab: Select and organize participating drivers. Tap **Done, Go to Race Setup** to return.

### 1. Racing Drivers (Drivers Pool)
* **Selected Participants**: Drivers scheduled to race.
* **Available Drivers**: Drivers in the database who are not in the race.
* **Controls**:
  - **`+` / `−` Buttons**: Add or remove drivers from the participant list.
  - **Add All / Remove All**: Add all drivers to the race or bench all participants.
  - **Random**: Shuffles the participant list. The heat generator uses this order to create heat schedules.
  - **Search Box**: Filters drivers by name.

### 2. Race Session Configurator
1. **Active Database Switcher** *(Admin Only)*: Switch between databases directly from the setup panel.
2. **Championship**: Link race scores to a championship, or select **None (Standalone)**.
3. **Race or Event Mode**: Toggle between individual **Race** formats or multi-race **Event** packages.
4. **Track Selection**: Choose the track layout. Shows a camera badge (📷) when optical sensors are assigned.
5. **Enable Demo Mode**: Simulates lap times for offline testing and practice.
6. **Initialize Race Session**: Initializes the session on the server and opens the live dashboard.

---

## ⏱️ Active Race: Heat Live Timing and Leaderboard

The **Active Race** screen shows **Heat Live Timing** and the **Leaderboard**. It is the main race control screen.

### Live Timing Dashboard Layouts
* **Desktop and Wide Screens (720 dp or more)**:
  - **Left Area**: The **Live Timing Table** shows lane numbers, colors, driver names, laps, best laps, last laps, and total time. Click a row to open **Single Lane Live Timing** (`ActiveLaneView`).
  - **Right Area**: Flag panel, heat counter (`HEAT X OF Y`), vertical leaderboard, fast lap records, and next heat preview.
* **Mobile and Compact Screens (less than 720 dp)**:
  - Header bar with export menu and full leaderboard button, status row (flag and heat counter), toolbar, and scrollable lane cards.

### Live Action Toolbar Controls
* **`SNAP`** *(when camera is connected)*: Captures a reference image for optical lap detection.
* **`STOP`** *(when camera is connected)*: Stops optical camera processing and disconnects the stream.
* **`Start` / `Pause` / `Resume`**:
  - `Start`: Starts the countdown timer for the current heat.
  - `Pause`: Pauses the heat timer and stops lap counting.
  - `Resume`: Resumes a paused heat.
* **`Next Heat`**: Completes the active heat and advances to the next heat.
* **`Restart Heat`**: Resets the heat timer and laps to zero to run the heat again.
* **`Skip Heat`**: Ends the heat immediately and advances without recording more laps.
* **`Defer Heat`**: Moves the current heat to the end of the rotation schedule.
* **`End Race`**: Ends the race immediately, saves final standings, and opens the results window.

### Save and Export Menu
* **Save Race**: Saves the current race session to the database.
* **Export to CSV**: Exports telemetry data to a CSV file.
* **Export to Excel**: Exports results to an `.xlsx` workbook.
* **Export to PDF**: Creates a printable race summary report.

---

## 🏆 Live Leaderboard (`ActiveLeaderboardView`)

Tap the Leaderboard banner or the vertical leaderboard card to open the full-screen **Leaderboard**:
* **Layouts**: Displays one driver per row in portrait, or two drivers per row in landscape.
* **Display Modes**: Compact View shows maximum drivers. Card View displays large cards for spectator monitors.
* **Metrics**: Podium badges (🥇, 🥈, 🥉), lane badges (`LANE X`), status (`ON TRACK` vs `IN PITS`), total laps, points, gaps, lap times, and fuel gauges.

---

## 🏎️ Single Lane Live Timing (`ActiveLaneView`)

Tap a lane card or row in Heat Live Timing to open **Single Lane Live Timing**:
* **Driver Dashboard**: Shows driver name, team, lane color, rank, laps, gaps, last lap, best lap, average, and consistency.
* **Fuel Status**: Shows fuel gauge, remaining percentage, estimated laps, and consumption rate when fuel mode is active. During a pit stop, the fuel gauge turns cyan, shows **PIT**, and the fuel level increases in real time.
* **Recent Laps Table**: Lists recent lap times with trend indicators (`▲` faster, `▼` slower) and personal best (`PB`) highlights.
* **Records Bar**: Shows session best, heat fastest, and track record lap times.
* **Lane Selector**: Use the lane buttons (`L1`, `L2`, `L3`) at the top of the screen to switch between lanes.

---

## 👤 Drivers Setup (`Setup -> Drivers`)

Use the **Drivers Setup** screen to manage driver profiles in the active database:
* **Create a Driver**: Enter driver name and optional team assignment.
* **Registered Drivers List**: View, edit, or delete driver profiles.

---

## 🏎️ Tracks Setup and Track Editor (`Setup -> Tracks`)

* **Tracks Setup**: View configured tracks, lane counts, section resolutions, and hardware interfaces.
  - Controls: `+ Add Track`, `Edit Track`, `Delete Track`.
* **Track Editor**:
  - **Properties**: Track Name and Track Sections Resolution (default: 100).
  - **Lane Designer**: `+ Add Lane`, `Remove`, reorder (`▲`/`▼`), colors, and physical lane lengths.
  - **Camera Interface**: `+ Gepetto Camera` (optical WebSocket camera timing).
  - **Toolbar**: `Save Track`, `Save As New (Copy)`, `Undo`, `Redo`, `Cancel`.

---

## 🏁 Races Setup (`Setup -> Races`)

Defines race rules, scoring formats, and heat rotation templates:
* **Heat Rotation Styles**:
  1. **Round Robin (`RoundRobin`)**: Every driver rotates through every lane sequentially (1 to 8 lanes).
  2. **Friendly Round Robin (`FriendlyRoundRobin`)**: Inverts sit-out order to prevent consecutive sit-outs.
  3. **European Round Robin (`EuropeanRoundRobin`)**: Alternates between odd ascending lanes and even descending lanes (for example, 1 → 3 → 4 → 2).
  4. **Single Heat (`SingleHeat`)**: Single-stage format where each driver competes in one heat.
  5. **Single Heat Solo (`SingleHeatSolo`)**: Individual time trial on a designated solo lane.
  6. **Single Heat Solo - All Lanes (`SingleHeatSoloAllLanes`)**: Solo practice across all lanes simultaneously.
  7. **Single Heat Solo - All Lanes Accumulate (`SingleHeatSoloAllLanesAccumulate`)**: Cumulative solo time trials.
  8. **Custom Sequence (Round Robin) (`CustomRoundRobin`)**: Follows a user-defined lane sequence with scheduled sit-outs.
  9. **Custom Matrix (Turnout Table) (`Custom`)**: Uses stored lookup tables with exact heat-by-lane assignments for each driver turnout count.
* **Timing and Scoring**: Lap-based or timed heats, allow finish behavior, tiebreakers, dropped heats, and debounce filters.

---

## 👥 Additional Setup Options (`Setup -> Teams`, `Setup -> Events`, `Setup -> Championships`)

* **Teams Setup (`Setup -> Teams`)**: Create multi-driver teams for endurance races or relay championships.
* **Events Setup (`Setup -> Events`)**: Group multiple race formats into an event tournament (for example, *Weekend Grand Prix*).
* **Championships Setup (`Setup -> Championships`)**: Track league standings across multiple races with configurable point drop rules.

---

## 🔍 Database Search (`History -> Search`)

Searches across records stored in the active database:
* **Category Tabs**: Filter by `All`, `Drivers`, `Tracks`, `Races`, `Events`, `Championships`, or `Teams`.
* **Direct Selection**: Click **Select for Race** to load any search result into Race Control.

---

## 🏁 Race History Log (`History -> Race History`)

Stores a chronological record of completed races:
* **Filters**: View `All`, `Official Races` (hardware-timed), or `Demo Races` (simulated).
* **Search**: Filter by race title, track name, or driver name.
* **Details**: View final standings, heat telemetry, and export data to CSV.

---

## 🛡️ Users Setup (`Setup -> Users`)

Manages user accounts, passwords, and access roles:
* **Roles**: **Admin** (full system access), **Director** (race control), and **None** (read-only guest).
* **Locality Rules**: Running on the same device as the server grants **Admin** access automatically. Remote connections start as **None** and can use **Sign In** and **Sign Out**.

---

## ⚙️ System Settings (`Settings`)

Configures application appearance, language, embedded server, and database files:
* **App Theme**: System Theme, Light Mode, and Dark Mode.
* **Language Selection**: English, German, Spanish, French, Italian, Portuguese, or system default.
* **Server Configuration**: Run local Server toggle, Server Port (default: `8077`), and WebSocket Service Name (default: `racedirector`).
* **Database Management** *(Admin Only)*: Export DB (`.zip`), Import DB (`.zip`), and Reset DB to factory defaults.
