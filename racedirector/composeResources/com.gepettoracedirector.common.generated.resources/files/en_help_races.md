# 🏁 Races Setup (`Setup -> Races`)

Use the **Races Setup** screen to configure race rules, scoring methods, timing rules, and rotation styles. Settings are grouped into three tabs: **General**, **Time and Laps**, and **Scoring and Rules**.

---

## 1. General Settings (`Tab 1`)

* **Format Name**: Enter the name for the race template (for example, *Club GT3 20 Laps*).
* **Target Track**: Select the track layout. This sets the lane count (1 to 8 lanes).
* **Practice Session**: When enabled, the race runs as untimed open practice and does not score championship points.

### Heat Rotation Styles
Heat rotations control how drivers rotate through lanes across heats. Race Director supports **9 rotation styles**:

1. **Round Robin (`RoundRobin`)**:
   * Standard rotation format. Every driver rotates sequentially through every lane on the track (1 → 2 → 3 → ... up to 8 lanes).
   * When there are more drivers than lanes, drivers sit out heats in a balanced rotation.
   * Best for club races where every driver must race on every lane.

2. **Friendly Round Robin (`FriendlyRoundRobin`)**:
   * Designed for races where driver count exceeds lane count.
   * Reverses the order of sitting-out drivers to avoid consecutive sit-outs and vary opponents.
   * Best for casual racing and party events.

3. **European Round Robin (`EuropeanRoundRobin`)**:
   * Uses alternating European lane progressions.
   * Drivers move across odd lanes ascending, then even lanes descending (for example, 1 → 3 → 4 → 2 on 4 lanes).
   * Best for balanced lane transitions between inner and outer lanes.

4. **Single Heat (`SingleHeat`)**:
   * Single-stage format. Drivers are divided across heats, and each driver competes in one heat.
   * Best for preliminary qualifiers and elimination rounds.

5. **Single Heat Solo (`SingleHeatSolo`)**:
   * Individual time trial. Creates one heat per driver on a single lane specified by **Solo Lane Index**.
   * Best for qualifying runs and car tuning tests.

6. **Single Heat Solo - All Lanes (`SingleHeatSoloAllLanes`)**:
   * Practice format where the driver is assigned to all lanes simultaneously.
   * Best for open practice and track testing.

7. **Single Heat Solo - All Lanes Accumulate (`SingleHeatSoloAllLanesAccumulate`)**:
   * Similar to *Single Heat Solo - All Lanes*, but total laps and times accumulate across successive runs.
   * Best for multi-stage solo endurance challenges.

8. **Custom Sequence (Round Robin) (`CustomRoundRobin`)**:
   * Cyclical rotation following a user-defined lane sequence (for example, 1 → 3 → 2 → 4). Supports sit-out heats (`0`).
   * Configure sequences with the inline Sequence Builder.
   * Best for clubs with custom lane progressions or mandatory marshaling rotations.

9. **Custom Matrix (Turnout Table) (`Custom`)**:
   * Uses stored lookup tables with exact heat-by-lane assignments for each driver turnout count.
   * Best for federation-sanctioned events that require regulatory charts (such as USRA or ISRA).

---

## 2. Time and Laps (`Tab 2`)

Configures how heats finish, how power responds at the end of a heat, and how heat standings are ranked.

### Heat Finish Method
* **Lap-Based (`Lap`)**: The heat ends when a driver reaches the target lap count.
* **Time-Based (`Timed`)**: The heat ends when the countdown timer reaches zero.

### Finish Value
* **Lap Count** (Lap-Based): Number of laps required to complete the heat (for example, `15` laps).
* **Race Duration** (Time-Based): Total racing duration in seconds (for example, `180` seconds = 3 minutes).

### Fractional Last Laps
Controls how incomplete laps are scored and whether trailing cars can finish their current lap when the winner finishes or time expires. Uses Lap Counter's unified 3-switch system:

* **Fractional Last Laps** (Toggle):
  - **OFF**: Fractional laps are disabled. Only full laps completed before the cutoff count. When the winner finishes or time expires, track power cuts immediately across all lanes.
  - **ON**: Incomplete laps are credited as decimal fractions (0..99 hundredths of a lap), revealing the next option below.
* **Automatic Calculation** (Toggle, visible when Fractional Last Laps is ON):
  - **OFF (Manual Entry)**: Power cuts immediately across all lanes at heat end. A manual entry dialog opens with `-10 / -1 / +1 / +10` stepper buttons (0..99) on all connected Race Director and Lap Counter screens, allowing race officials to record physical car positions on the track.
  - **ON (Automatic)**: The timing system automatically calculates fractional laps from timing data, revealing the next option below.
* **Allow Finish** (Toggle, visible when Automatic Calculation is ON):
  - **OFF (Instant Cutoff)**: Track power cuts immediately across all lanes at heat end. Trailing cars' partial laps are automatically estimated from active racing time and average lap time.
  - **ON (Finish Current Lap)**: Track power remains on under the checkered flag until each driver crosses the start/finish line once more to complete their current lap. The exact duration of that final crossing is measured to determine the precise hundredths fraction, and power cuts to each lane as it finishes.

### Heat Ranking and Tiebreaker
* **Heat Ranking Method**:
  * `LAP_COUNT`: Ranked by number of completed laps (highest to lowest).
  * `FASTEST_LAP`: Ranked by the fastest single lap time in the heat.
  * `TOTAL_TIME`: Ranked by total elapsed racing time.
* **Heat Tiebreaker**:
  * `FASTEST_LAP_TIME`: Fastest single lap time breaks ties.
  * `MEDIAN_LAP_TIME`: Median lap time breaks ties.
  * `AVERAGE_LAP_TIME`: Average lap time across the heat breaks ties.

---

## 3. Scoring and Rules (`Tab 3`)

Configures overall race standings calculation, dropped heats, and timing filters.

### Overall Scoring Configuration
* **Overall Ranking Method**:
  * `LAP_COUNT`: Total cumulative laps scored across all heats.
  * `FASTEST_LAP`: Single fastest lap recorded across all heats.
  * `TOTAL_TIME`: Total cumulative racing time.
  * `AVERAGE_LAP`: Overall average lap time across scored heats.
* **Overall Tiebreaker**: Primary tiebreaker for overall standings (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME`, or `AVERAGE_LAP_TIME`).
* **Dropped Heats**: Number of lowest-scoring heats to discard for each driver in final standings.

### Timing and Countdown Rules (Seconds)
* **Min Lap (s)**: Minimum acceptable lap time filter. Rejects sensor triggers that occur faster than this limit as electrical noise.
* **Start Time (s)**: Countdown duration in seconds from when you click Start until the green flag drops.
* **Start Random (s)**: Maximum random delay added to the start countdown to prevent jumping the start.
* **Restart Time (s)**: Countdown duration when resuming from a track call or pause.
* **Restart Random (s)**: Maximum random delay added to the restart countdown.
* **Auto Advance (s)**: Intermission time between heats. When greater than zero, the system automatically advances to the next heat when the timer expires.

### Fuel and Pit Stop Simulation
Simulates fuel consumption and pit stops for analog slot car racing.
* **Enable Fuel Simulation**: Toggles fuel simulation on or off for the race.
* **Tank Capacity (units)**: Maximum fuel units the car can hold (default: `100.0`).
* **Ref. Lap Time (sec)**: Target lap duration that burns exactly the reference consumption rate (default: `6.0`).
* **Ref. Lap Burn (units)**: Fuel units consumed during a reference lap time (default: `4.0`). Faster laps consume more fuel.
* **Pit Reserve Floor (units)**: Maximum fuel level that permits a pit stop (default: `25.0`). The car cannot pit if fuel is above this value.
* **Min Pit Stop Lap Time (sec)**: Minimum lap duration to register a pit stop (default: `10.0`).
* **Max Pit Stop Lap Time (sec)**: Lap duration that grants a 100% full tank refuel (default: `16.0`). Laps longer than this limit are treated as off-track crashes and do not add fuel.
* **Camera Detection**: For tracks using the Lap Counter camera, pit stops are detected automatically when lap times fall within the pit window. During the pit stop, the fuel displays show the refuel in real time. See the **Fuel & Pit Stops** guide.

