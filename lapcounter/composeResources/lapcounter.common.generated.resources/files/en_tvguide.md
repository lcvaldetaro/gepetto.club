# Android TV and Fire TV Remote Race Control Guide

You can use your TV as a Billboard for the spectators and as a race control panel. Gepetto Slot Car Lap Counter operates on **Android TV** and **Amazon Fire TV**. On these devices, you can see the live race data and control the heats with your TV remote control.

---

## 📺 Overview and Track Connection

* **Billboard**: The Billboard screen shows the live race data on the full screen: the standings, the laps of the leader, the driver data, the lap times, and the race flags.
* **Automatic Wi-Fi connection**: Connect the TV to the same local Wi-Fi network as your Camera device. The TV finds the Camera and connects to it automatically (mDNS / Bonjour). You do not have to set up the connection manually.
* **Track power**: If you use a Shelly smart switch, the race controls on your TV also control the track power. The power changes during starts, track calls, and finishes.

---

## 🎮 Control Races with Your TV Remote

On the Billboard screen, use the playback buttons of your TV remote to control the race. You do not need a phone or a mouse.

| Remote Button | Action | Result |
|---|---|---|
| **Play (▶)** | **Start / continue the heat** | Starts the 5-second countdown (5... 4... 3... 2... 1...). At 0 seconds, the track power comes on and the race starts. If the heat is paused for a track call, Play starts the 5-second countdown to continue. |
| **Pause (⏸) / Stop (⏹)** | **Track call (yellow flag)** | Stops the race immediately. Turns off the track power. Shows the yellow flag. Speaks the announcement *"Yellow flag, track call!"* in your language. During a countdown, it stops the countdown. |
| **Play / Pause (⏯)** | **Smart toggle** | Some remotes have one Play/Pause button. This button does the applicable action for the race state. If the heat is stopped, it starts the heat. During a race, it makes a track call. If the race is paused, it continues the race. During a countdown, it stops the countdown. |
| **Rewind (⏮ / <<)** | **Clear the heat laps** | Clears the laps and the timers of the current heat. Not available during a race, a pause, or a countdown. |
| **Fast-Forward (⏭ / >>)** | **Take a baseline picture** | Takes a new baseline picture on the Camera device. Not available during a race, a pause, or a countdown. |

---

## 🎯 Chromecast and Simple Remotes (On-Screen Control Bar)

Some remotes (for example, the **Chromecast with Google TV** remote) do not have Play, Pause, Rewind, or Fast-Forward buttons.

To control the race with these remotes, do these steps:
1. Push **D-Pad Down** on your remote. The focus moves to the control bar at the bottom of the Billboard screen.
2. Push **D-Pad Left / Right** to move between these buttons:
   * **Start / Track Call**: The green Play button starts or continues the race. The yellow Pause button makes a track call. During a countdown, the red Cancel button stops the countdown.
   * **Clear Laps**: Clears the data of the current heat when the heat is stopped.
   * **Snap Camera**: Takes a baseline picture when the heat is stopped.
3. Push **Center / Select** on your remote to use the selected button. The selected button has a cyan border and is larger.

---

## 🔒 Safety Locks

These locks prevent accidental button pushes from changing the race data:
* **During a race**: When a heat runs, the Clear and Snap functions are not available. This applies to the remote buttons and to the buttons in the control bar.
* **During a track call**: When a heat is paused for a track call (yellow flag), Clear and Snap are not available. Thus, if you touch the remote when you put the cars back on the track, you cannot delete the laps. Also, the app cannot take a baseline picture with cars in the detection zones.
* **During a countdown**: Clear and Snap are not available during the 5-second countdown.
