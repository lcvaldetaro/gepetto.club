# What's New in Race Director

#### ⛽ Live Pit Stop Refueling
* **Live Refueling with the Lap Counter Camera**: During a pit stop, the fuel displays now show the fuel level increase in real time. Before this update, the fuel level changed only when the car crossed the line.
* **What You See**: The fuel indicator turns cyan and shows **PIT**. The value is the fuel that the car gets if it crosses the line at that moment.
* **Single Lane Screen**: The fuel card shows **PIT** and the live fuel level during a pit stop.

---

#### ⛽ Fuel & Pit Stop Simulation
Race Director now features full fuel consumption modeling and automated pit stop detection!

* **Dynamic Fuel Consumption**: Lap pace directly controls fuel burn. Driving faster burns more fuel per lap, while steady driving conserves fuel.
* **Camera-Based Pit Stops**: Pit stops are automatically inferred when crossing the finish line. When a driver has low fuel and completes a lap within the pit stop time window, the system registers a pit stop and refuels the car.
* **Proportional Refueling**: The longer a car stays in the pit window (up to the maximum pit time), the more fuel is added back to the tank.
* **Out-of-Fuel Enforcement**: Cars that exhaust their fuel receive an immediate black flag penalty. Laps completed while out of fuel are not counted.
* **Live Telemetry & Fuel Gauges**: View real-time fuel gauges, remaining fuel percentages, and pit notifications on the Active Race screen and Leaderboard.
* **Flexible Format Configuration**: Enable or customize fuel parameters for any race format under **Setup -> Races** (Scoring & Rules tab).

---

> [!NOTE]
> For more information, detailed explanations, and formulas, see the **Fuel & Pit Stops** guide in the **User Guide** (**Help -> User Guide**).
