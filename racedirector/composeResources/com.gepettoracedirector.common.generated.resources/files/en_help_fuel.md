# ⛽ Fuel & Pit Stop Simulation

Race Director simulates fuel consumption and pit stop refueling for slot car racing.

---

## 1. Overview

The fuel simulation system provides:
* **Lap-Time Fuel Consumption**: Fast laps burn more fuel; slower laps burn less fuel.
* **Camera-Based Pit Stops**: Pit stops are automatically inferred on line crossing when using the Lap Counter camera.
* **Out-of-Fuel Enforcement**: Cars running out of fuel receive a black flag and their laps are no longer scored.
* **Heat Fuel Carry-Over**: Option to carry remaining fuel from one heat into the next or reset to a full tank each heat.

---

## 2. Configuration Settings

You can configure fuel simulation in **Setup -> Races**:
1. Select a race format and click **Edit** (or click **Create Race Format**).
2. Open the **"Scoring & Rules"** tab.
3. Scroll to the **"Fuel & Pit Stop Simulation"** card and toggle **Enable Fuel Simulation** to **ON**.

### Parameters

* **Tank Capacity (units)**: Total fuel capacity of the fuel tank. Default is `100.0`.
* **Ref. Lap Time (sec)**: Target lap duration. Driving a lap at this speed burns exactly the reference consumption rate. Default is `6.0` seconds.
* **Ref. Lap Burn (units)**: Fuel units burned during a lap driven at the reference time. Default is `4.0` units.
* **Pit Reserve Floor (units)**: Maximum fuel level that permits a pit stop. A car with fuel above this value is not eligible to refuel. Default is `25.0` units.
* **Min Pit Stop Lap Time (sec)**: Minimum lap time required to register a pit stop. Lap times shorter than this value are treated as normal driving laps. Default is `10.0` seconds.
* **Max Pit Stop Lap Time (sec)**: Lap time that grants a 100% full-tank refuel. Laps longer than this limit are treated as off-track deslots (no refueling). Default is `16.0` seconds.

---

## 3. Fuel Consumption Per Lap

Fuel consumed on each valid lap depends on the lap time:
* Faster lap times require more throttle and consume more fuel.
* Slower lap times consume less fuel.
* The system enforces a minimum fuel consumption floor equal to 10% of the reference burn rate (0.1 × Ref. Lap Burn) so that slow laps always consume some fuel.
* Fuel levels cannot drop below zero.

---

## 4. Pit Stops and Refueling (Lap Counter Camera)

On tracks using the Lap Counter camera, pit stops are inferred when a car crosses the start/finish line:

1. **Eligibility Check**: The car's current fuel must be at or below the **Pit Reserve Floor**.
2. **Pit Window Check**: The lap time must fall within the pit window between **Min Pit Stop Lap Time** and **Max Pit Stop Lap Time**.
3. **Driving Burn**: Normal driving fuel is deducted for completing the lap.
4. **Refueling**: The fuel tank is refilled proportionally based on the time spent in the pit window:
   * At **Min Pit Stop Lap Time**, zero pit fuel is added.
   * At **Max Pit Stop Lap Time**, the tank is refilled completely to 100% of **Tank Capacity**.
   * Between minimum and maximum times, fuel is added linearly:
     `Fuel Added = (Tank Capacity - Current Fuel) * (Lap Time - Min Pit Time) / (Max Pit Time - Min Pit Time)`
5. **Crash Protection**: Laps exceeding **Max Pit Stop Lap Time** are treated as off-track crashes or track delays. No fuel is added.

### Live Fuel Display During a Pit Stop

The Lap Counter camera cannot see the pit lane. The system calculates the refuel when the car crosses the line. During the pit stop, the fuel displays show the fuel that the car gets if it crosses the line at that moment:

* The display starts when the time since the last line crossing reaches **Min Pit Stop Lap Time** and the fuel is at or below the **Pit Reserve Floor**. The fuel indicator turns cyan and shows **PIT**.
* At **Min Pit Stop Lap Time**, the value first decreases by the fuel for one lap of driving. Then the value increases until **Max Pit Stop Lap Time**. At that time, the tank is full.
* When the car crosses the line, the car keeps the value that the display shows.
* If the car does not cross the line before **Max Pit Stop Lap Time**, the system adds no fuel. The display shows the fuel level from before the pit stop again.
* The lap time includes the time to drive from the pit to the line. Thus, leave the pit before the display shows 100%.
* A car that stops on the track (for example, after a deslot) also shows **PIT** if its fuel is at or below the **Pit Reserve Floor**. If this car crosses the line in the pit window, it gets fuel.
* If you pause the race during a pit stop, the display stops. The camera continues to time the lap. Thus, the fuel at the line can be different from the display.

---

## 5. Out of Fuel Behavior

When a car's fuel reaches zero:
* The car receives a **BLACK** flag status.
* Under the default `DO_NOT_COUNT_LAPS` rule, subsequent line crossings are rejected and not counted in the standings until the car refuels.

---

## 6. Telemetry & User Interface Displays

* **Active Race View (`ActiveRaceView`)**:
  - Each active lane row displays a fuel column or badge with a progress bar and fuel percentage.
  - During a pit stop, the indicator turns cyan and displays **PIT** while the fuel level increases. This occurs for sensor-based pit stops, Demo pit stops, and Lap Counter camera pit stops (see Section 4).
  - The vertical leaderboard displays a ⛽ fuel percentage badge for each driver.
* **Active Lane View (`ActiveLaneView`)**:
  - Displays a dedicated fuel card with a visual progress bar.
  - Shows current fuel level and percentage relative to tank capacity.
  - Displays color indicators: **Green** (> 40%), **Yellow** (15%–40%), **Red** (≤ 15%), and **Cyan** during a pit stop.
  - During a pit stop, the fuel card shows **PIT**, and the fuel level increases in real time.
  - Shows estimated laps remaining based on recent consumption.
* **Leaderboard (`ActiveLeaderboardView`)**:
  - Full-size driver cards display a metric box with current fuel percentage.
  - Compact cards display a ⛽ badge with fuel percentage.
