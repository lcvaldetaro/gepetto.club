# What's New in Gepetto Slot Car Lap Counter

This update introduces the Race Director Race Management System (RMS) companion app, along with improvements to TV remote control, fractional laps, timed heats, race flags, smart switches, and camera controls. These are the changes:

---

## 🏁 Race Director: Race Management System (RMS) Companion App
* **Complete Race Management**: Gepetto Race Director is the official companion Race Management System (RMS) for the Lap Counter camera.
* **Automatic Camera Synchronization**: Race Director connects directly to your Lap Counter camera across your local Wi-Fi network. The camera provides precise optical lap detection and timing, while Race Director manages race formats, lane assignments, and scoring.
* **Advanced Driver Rotations**: Run multi-driver events with automatic heat rotations across all lanes, including Round Robin, European Round Robin, Friendly Round Robin, and custom rotation schemes.
* **Championships & Databases**: Track drivers, teams, season standings, points championships, and detailed race history logs with export to Excel and CSV.
* **Live Telemetry & Spectator Billboards**: Broadcast live race leaderboards and telemetry to TVs, tablets, PCs, and web browsers over the local network.
* **Available Now**: Install on Android devices from Google Play, or run on Desktop (macOS and Windows). Look for the Race Director banner on the home screen to learn more!

---

## 📺 Android TV Remote Race Control and Billboard
* **Race control with the remote**: Start heats and make track calls with your Android TV or Fire TV remote on the Billboard screen.
* **Play and Pause buttons**: Push Play to start the 5-second countdown to the green flag. Push Pause or Stop to make a track call immediately. The track call turns off the track power and shows the yellow flag.
* **Remotes with one Play/Pause button**: This button starts a heat when the heat is stopped. During a race, it makes a track call. When the race is paused, it continues the race. During a countdown, it stops the countdown.
* **Clear and Snap buttons**: When the heat is stopped, push Rewind (<<) to clear the heat. Push Fast-Forward (>>) to take a baseline picture.
* **On-screen control bar**: Some remotes do not have playback buttons (for example, Chromecast with Google TV). With these remotes, push D-Pad Down to go to the on-screen Start/Track Call, Clear, and Snap buttons.
* **Track call banner**: A large yellow "TRACK CALL" banner shows on the Billboard when a device makes a track call.
* **Voice announcements in your language**: The app speaks track call warnings in English, Portuguese, Spanish, German, French, or Italian.
* **New "TV" guide tab**: For the full remote control instructions, see the new "TV" tab in the User Guide.

---

## 📷 Camera and Race Control Changes

### 1. Fractional Last Laps: Credit for the Last Lap
* **Hundredths of a lap**: Drivers now get credit for the part of their last lap that they completed. In a lap heat, this applies to all the drivers except the winner. In a timed heat, it applies to all the drivers, including the leader. Fractional last laps are calculated and displayed to one hundredth of a lap (1/100th lap resolution, 0% to 99%), producing precise totals such as **9.58 laps**.
* **Automatic or manual**: Set **Fractional Last Laps** in **Track Setup**. The app can calculate fractions automatically (with or without the **Allow Finish** option), or a race official can enter them using the `-10 / -1 / +1 / +10` stepper buttons (0 to 99) in the heat finish dialog.
* **Standings**: The race standings and billboards sort drivers by their total laps from all the heats, to one hundredth of a lap. If two drivers have the same total, the driver with the lower total time is in front. When Race Director controls the race, the **Race Director** billboard shows the standings from Race Director, which can use different scoring rules.
* **Guide**: For settings, formulas, and standings rules, see the **Fractional Laps** tab in the User Guide.

---

### 2. Time Warning Announcements for Timed Heats
* **Warning**: In timed heats, the app now speaks a warning before the end of the heat. For example: *"30 seconds remaining!"* or *"1 minute remaining!"*.
* **Settings**: In **Track Setup**, type a number of seconds (from 1 second to 10 minutes). Or tap a preset value (`15s`, `30s`, `45s`, `60s`, `90s`, or `120s`). To turn off the warning, tap `Off`.
* **On/off switch**: To stop only this warning, go to **Settings (⚙️) -> Voice Notifications -> Heat time warning announcement**. The other announcements continue.
* **All devices**: The Camera sends the warning to all the connected Steward, TV Billboard, and Race Control displays.

---

### 3. Race Flags That You Can Change
You can now set the flag color for each of the five heat states: Before Start, Running, Paused, Last Lap, and Finished. Go to **Track Setup -> Race Flags**. The app now shows the white "Last Lap" flag automatically and speaks a "Last Lap" announcement. This operates for lap heats and for timed heats. The flags now have black outlines, so you can see them better. The Camera, Race Control, Steward, and Billboard screens always show the same flag.

---

### 4. Smart Switch (Automatic Track Power)
* **Shelly switches**: The app operates with Shelly smart switches and plugs of Generation 1 and Generation 4. For example: Shelly 1, Shelly Plus 1, Shelly Plug US/EU.
* **Wi-Fi setup**: Use the official Shelly app to install the switch and connect it to your local network. Then find the IP address of the switch in the Shelly app.
* **Setup in Lap Counter**: Type the IP address of the switch in **Settings (⚙️) -> Configure Smart Switch**. Tap **Test Switch**. Make sure that the status is online.
* **Automatic control**: The track power comes on at 0 seconds of the start countdown. It goes off immediately when you make a track call. It goes off automatically when a heat stops.
* **Guide**: For the wiring, setup, and troubleshooting instructions, see the new **Smart Switch** tab in the User Guide.

---

### 5. Race Control on the Camera Screen
* **Live data on the Camera**: On the Camera screen, tap the **Race Control** button (speedometer icon). A panel with the live standings opens.
* **Standings and lane data**: See the lap counts, the best laps, and the gaps between the drivers. You do not need a second Steward device.

---

### 6. Detection Zone and Sensitivity Controls
* **Height control**: Change the height of all the detection zones at the same time with the on-screen control (`📐 Height: [ − ] 20% [ + ]`).
* **Sensitivity control**: Change the detection sensitivity in steps of 1% (`⚡ Sensitivity: [ − ] 10% [ + ]`). Use this control to stop incorrect laps, or to detect dark cars on dark tracks.
* **Free movement**: Move the detection zones to any position across or along the track. Then you can align the zones with staggered or curved start/finish lines.
* **Reset Detection with confirmation**: The bottom toolbar has a **Reset Detection** button (↺). A dialog box asks for a confirmation (*"Are you sure you want to reset detection?"*). The reset sets the detection zones, the height, and the sensitivity back to their default values. It also deletes the baseline picture.
