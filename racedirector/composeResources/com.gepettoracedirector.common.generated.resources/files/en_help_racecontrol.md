# 🏁 Race Control

Use the **Race Control** screen to select drivers, choose race formats, select the track, and start a race session.

Open **Race Control** from the main menu or the navigation bar.

---

## 📱 Screen Layout

* **Desktop and Wide Screens (720 dp or more)**:
  - **Left Column**: **Racing Drivers** (driver selection and pool controls).
  - **Right Column**: **Race Session Configurator** (championship, race format, track, and demo mode).
* **Mobile and Compact Screens (less than 720 dp)**:
  - **Race Setup** tab: Select the database, championship, race format, track, and demo mode.
  - **Racing Drivers** tab: Select and organize participating drivers. Tap **Done, Go to Race Setup** to return.

---

## 👥 1. Racing Drivers

This section manages participating drivers. It shows two lists:
* **Selected Participants**: Drivers scheduled to race.
* **Available Drivers**: Drivers in the database who are not in the race.

### Driver Controls
* **`+` Button**: Adds an available driver to **Selected Participants**.
* **`−` Button**: Removes a driver from **Selected Participants**.
* **Add All**: Adds all registered drivers to the race.
* **Remove All**: Removes all drivers from the race.
* **Random**: Shuffles the participant list. The heat generator uses this order to create heat schedules.
* **Search Box**: Filters drivers by name.

---

## ⚙️ 2. Race Session Configurator

1. **Active Database Switcher** *(Admin Only)*:
   - Selects the active database.
2. **Championship**:
   - Links the race to a championship to record points, or select **None (Standalone)**.
3. **Race or Event Mode**:
   - **Race**: Runs a single race format.
   - **Event**: Runs a series of races in sequence.
4. **Track Selection**:
   - Selects the track for the race. A camera badge (📷) appears if the track has camera timing configured.
5. **Enable Demo Mode**:
   - When checked, the server simulates laps for offline testing.
   - When unchecked, the server uses connected timing hardware.
6. **Initialize Race Session**:
   - Initializes the race on the server and opens the **Active Race** screen.
   - Requires at least one driver, a selected track, and a race template.
