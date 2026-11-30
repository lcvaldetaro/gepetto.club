# Fractional Last Laps: Credit for the Last Lap

In usual slot car racing, the heat stops when the winner goes across the finish line or when the heat time ends. At that time, the other drivers are usually in the middle of a lap. At the end of a timed heat, the leader is usually also in the middle of a lap. Without fractional laps, these drivers get no credit for that lap.

With **Fractional Last Laps**, the app gives credit for the part of the last lap that each applicable car completed. The app calculates or records this part as a percentage, from 0% to 99%, in steps of 1% (hundredths of a lap). The result is a lap total such as **9.58 laps** or **9.5 laps**.

The applicable cars are the cars on the active lanes, as follows:
* **# Laps Heat**: All the cars, except the winner. The winner completed all the laps of the heat.
* **Timed Heat**: All the cars. This includes the leader.

---

## ⚙️ Track Setup Options

You set fractional laps in **Track Setup**. There are three options. Each option operates only when the option before it is ON.

1. **Fractional Last Laps** (default: **OFF**)
   * This option turns the function on or off.
   * When this option is **OFF**, the app counts only full laps. The two options below are not available, and they show in gray.
   * When this option is **ON**, the app gives fractional laps to the applicable cars.

2. **Automatic Calculation** (default: **OFF**)
   * *This option is available only when Fractional Last Laps is ON.*
   * When this option is **ON**, the app calculates the percentage for each applicable car. The **Allow Finish** option sets the method of calculation.
   * When this option is **OFF**, the **Allow Finish** option is not available. At the end of each heat, a dialog box opens. A race official uses this dialog box to set a percentage for each car using `-10 / -1 / +1 / +10` stepper controls (0% to 99%).

3. **Allow Finish** (default: **OFF**)
   * *This option is available only when Fractional Last Laps and Automatic Calculation are both ON.*
   * This option sets the method of the automatic calculation:
   * When this option is **OFF**, the track power goes off immediately at the end of the heat. The app divides the time of the driver on the last lap by the average lap time of that driver.
   * When this option is **ON**, the checkered flag shows the end of the heat, but the track power stays **ON**. Each applicable car can complete its last lap (one crossing only). In a timed heat, this includes the leader. The app divides the time before the end of the heat by the full time of the last lap. This last crossing does not add a full lap.

---

## 🧮 Automatic Calculation Formulas

When Automatic Calculation is **ON**, the app uses these values:
* **`racingTime`**: The time that the car raced on its last lap before the heat stopped. This time does not include track call pauses.
* **`avgLapTime`**: The average time of all the full laps of that driver in the current heat.
* **`lapTime`**: The full time of the last lap. The app measures this time when the car goes across the finish line during the Allow Finish period.

The app calculates the percentage (**`pct`**) as follows. The app floors the result to the nearest 1% (hundredths of a lap, 0..99).

### 1. Allow Finish Is OFF (Average Lap)
```
Percentage = (racingTime / avgLapTime) × 100%
```

* **Example**: The average lap time of a driver is 10.0 seconds. The driver raced for 5.8 seconds on the last lap when the heat stopped:
  * Ratio = 5.8 s / 10.0 s = 0.58
  * Percentage = **58%** (0.58 laps)
* If the driver completed 9 laps, the lap total of the driver is **9.58 laps**.

### 2. Allow Finish Is ON (Actual Last Lap)
```
Percentage = (racingTime / lapTime) × 100%
```

* **Example**: The heat stops, and the track power stays on. A car raced for 5.8 seconds on its last lap when the heat stopped. The car continues and goes across the finish line. Its full lap time is 10.0 seconds:
  * Ratio = 5.8 s / 10.0 s = 0.58
  * Percentage = **58%** (0.58 laps)
* The app counts each car only one time during the Allow Finish period. This crossing gives only the fractional lap. It does not add a full lap, and the app does not add its time to the **Total Time** of the driver.
* When all the applicable cars go across the line (or when a safety time limit ends), the track power goes off. Then the app records the results.
* The safety time limit starts at the end of the heat. It is equal to the maximum lap time of the track, with a minimum of 20 seconds.
* To stop the Allow Finish period before the time limit ends, tap the **Power Button** icon. The cars that did not go across the line get **0%**.

### Safety Rules
When **Allow Finish** is **OFF**:
* **Stopped cars or cars out of the slot**: If `racingTime` is equal to or more than the maximum lap time of the track, the fractional lap is **0%**. If the ratio is 1.0 or more, the fractional lap is also **0%**.
* **No full laps**: If a driver did not complete a full lap, the fractional lap is **0%**.

When **Allow Finish** is **ON**:
* **Slow last lap**: If `lapTime` is more than the maximum lap time of the track, the fractional lap is **0%**.
* **No crossing after the heat**: If the car does not go across the line before the safety time limit ends, the fractional lap is **0%**.
* **No crossing during the heat**: If the car did not go across the line during the heat, the fractional lap is **0%**, and the app does not wait for this car. A full lap is not necessary. One crossing during the heat is enough.

---

## 📝 Manual Entry (Automatic Calculation OFF)

When Automatic Calculation is **OFF**, a race official records the car positions manually:

1. **Track power off**: The track power goes off immediately when the heat stops.
2. **Fractional Last Laps dialog box**: A dialog box opens on the Camera screen and on the Steward screens. The dialog box shows the lane of each applicable car, with its driver name, its lane color, and its number of full laps. In a timed heat, it shows all the active lanes.
3. **Stepper adjustments**: For each car, the official adjusts the percentage (**0% to 99%**) using `-10 / -1 / +1 / +10` stepper buttons.
4. **Confirmation**: If you tap **Skip** or close the dialog box, the app asks for a confirmation:
   > *"Are you sure not to add fractional last laps to the lanes that did not win?"*

   In a timed heat, the message is:
   > *"Are you sure not to add fractional last laps?"*

   This confirmation prevents the accidental loss of race results.

---

## 🏆 Results and Standings

* **Lap totals**: The app shows fractional laps with a decimal point. For example, **9.58** is 9 laps + 58%, **9.5** is 9 laps + 50%, and **9** is 9 laps + 0%.
* **Heat results**: The app sorts the drivers by their lap totals in the heat, to one hundredth of a lap (0.01 lap). If two drivers have the same lap total, the driver who completed that number of full laps first is in front.
* **Race standings**: For each driver, the app adds the lap totals from all the heats. The driver with the highest total is in first position. The positions in the heats do not give points. Only the lap totals count. The **Race Results** screen and the **Billboard** show the race standings.
* **Ties in the race standings**: If two drivers have the same total, to one hundredth of a lap, the driver with the lower **Total Time** is in front.
* **Total Time**: The sum of the lap times of all the full laps that the app counted for the driver, in all the heats. In each heat, the time starts when the car goes across the line for the first time, not at the start signal. The time does not include the partial last lap.
* **Fractional Last Laps OFF**: These rules also apply. The lap totals then contain only full laps.

---

## 🔗 Race Director Integration

When **Race Director** is connected:
* Race Director automatically synchronizes the track's fractional options at race start.
* The camera retains these settings after disconnect.
* When Race Director controls the race, Race Director sends the heat results to the Lap Counter. The **Race Results** screen and the **Billboard** use the rules in this guide to calculate the standings from these heat results.
* The **Race Director** billboard shows the standings that Race Director calculates. If Race Director uses different scoring rules, the two standings can be different.
