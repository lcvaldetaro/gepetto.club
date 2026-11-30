# 📖 Glossary and Terminology

This document defines the key terms used in **Gepetto Race Director**.

---

## ⏱️ Heat
A **Heat** is a single timed or lap-based segment of a race.
* Drivers race on assigned lanes for a specified number of laps or time duration.
* When a heat ends, drivers rotate lanes or sit out before the next heat starts.

---

## 🏁 Race
A **Race** is a competition session run under one set of rules.
* A race contains one or more scheduled **Heats**.
* The application adds laps and times from all completed heats to calculate final standings.

---

## 🏆 Event
An **Event** is a competition package that combines multiple races.
* An event contains a list of race formats run in sequence (for example, *Qualifying*, *Sprint*, and *Final*).
* The application completes Race 1, saves standings, and opens Race 2.

---

## 📅 Championship
A **Championship** tracks driver and team points across multiple races or events.
* The system accumulates points over a series of races.
* Point drop rules let you discard a driver's worst race scores.

---

## 🏎️ Lane and Track
* **Lane**: A physical slot on the track with a lane number (1 to 8) and a color.
* **Track**: The physical track layout, including lane count and section resolution.

---

## 👥 Driver and Team
* **Driver**: An individual competitor profile.
* **Team**: A group of drivers combined for endurance or relay races.

---

## 🔄 Heat Rotation Style
A rotation algorithm that assigns drivers to lanes across heats (for example, *Round Robin* or *European Round Robin*).

---

## 🎮 Demo Mode
A test mode where the server generates simulated laps. Use this mode to test rules without timing hardware.

---

## 🏁 Fractional Last Laps & Allow Finish
* **Fractional Last Laps**: Rules for scoring incomplete laps when a heat ends, measuring progress in hundredths of a lap (0..99).
* **Automatic Calculation**: Automatically estimates partial lap fractions from timing data (ON), or prompts race officials with a manual entry dialog to record physical track positions (OFF).
* **Allow Finish**: In automatic mode, keeps track power active under the checkered flag so trailing cars can cross the finish line to complete their final lap (ON), or cuts power immediately across all lanes at the heat cutoff (OFF).
