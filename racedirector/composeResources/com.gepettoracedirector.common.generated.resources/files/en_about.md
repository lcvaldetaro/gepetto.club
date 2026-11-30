# Gepetto Race Director

**Gepetto Race Director** is a race management system for slot car racing. It is a companion application to the **Gepetto Slot Car Lap Counter**.

The Lap Counter counts laps and measures lap times with an optical camera. The Race Director manages heat rotations, driver rosters, championship standings, telemetry, and spectator displays.

---

## 🏎️ Key Features and Capabilities

* **Companion to Gepetto Lap Counter**:
  Connects to the **Gepetto Slot Car Lap Counter** over WebSockets to receive live lap triggers and sensor events.
* **Billboard Television Integration**:
  The **Billboard** display on the Lap Counter connects to the Race Director. It shows live leaderboard standings and heat timing on a television.
* **Race Formats and Heat Rotations**:
  Supports **Round Robin**, **Friendly Round Robin**, **European Round Robin**, **Single Heat**, and **Solo Time Trials**.
* **Real-Time Telemetry and Live Dashboards**:
  Calculates per-lane timing, lap counts, gaps to the leader, personal best times, and pace trend graphs.
* **Leaderboard and Live Timing Displays**:
  Displays dynamic scoreboards and timing cards for external monitors, televisions, and pit displays.
* **Track Configuration**:
  Supports track layouts with 1 to 8 lanes. Lets you configure lane colors, lane lengths, and track section resolutions.
* **Driver, Team, and Championship Management**:
  Manages driver profiles, team rosters for endurance relay races, and league championships with configurable point drop rules.
* **Race History, Analytics, and Export**:
  Stores a chronological record of completed races. Lets you examine telemetry and export data to **CSV**, **Excel (.xlsx)**, and **PDF**.
* **Multi-Language and Cross-Platform**:
  Runs on macOS, Windows, Linux, Android, and web browsers. Supports six languages.

---

## 🌐 Architecture and Ecosystem

Gepetto Race Director uses a **Client-Server Architecture**:
* **Server Engine**: Manages race state, timing events, heat rotations, and database persistence.
* **Client Interface**: Runs locally or connects across devices on a local area network.
* **Lap Counter Integration**: Connects to the **Gepetto Slot Car Lap Counter** application on a mobile device or computer with a webcam. The Lap Counter sends optical sensor triggers to the Race Director.

---

## 📖 Help and Documentation

To read tutorials and feature descriptions, open the user manual through **Help -> User Guide** in the main menu.
