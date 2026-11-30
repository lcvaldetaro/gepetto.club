# Camera Setup and Car Detection Guide

The **Gepetto Slot Car Lap Counter** uses the camera of your device to count the laps and measure the lap times. Use this guide to get the most accurate detection.

---

## 1. Camera Position and Orientation

* **Position**: Put your phone (or the USB webcam of a computer) on the start/finish bridge. Point the camera straight down at the start/finish line.
* **Orientation**: Turn the device to **landscape** orientation. The image must include all the lanes.
* **Light**: Use bright light that is equal across the start/finish area. The light must not flicker. Do not use strong lights from one side. These lights make long shadows of the cars in the adjacent lanes.

---

## 2. Put the Detection Zones in Position

When you open the Camera screen, you see a yellow rectangle for each active lane. Each rectangle has a number. These rectangles are the **detection zones**.

* **Movement**: You can move a detection zone to any position on the screen. You can move it across the lanes or along the track. The zones are not locked to the lanes.
* **Alignment**: Drag each zone until it is directly above the slot of its lane.
* **Staggered finish lines**: Your track can have a curved or staggered start/finish line. If so, move each zone along the track to the line of its lane.

---

## 3. Adjust the Height of the Detection Zones

* **Height control**: The height control is on the camera screen (`📐 Height: [ − ] 20% [ + ]`).
* **Adjustment**: Tap `+` or `−` to change the height of **all the detection zones** at the same time. Each tap changes the height by 2%. The range is 10% to 60%. All the zones always have the same height.
* **Center**: When the height changes, the center of each zone does not move. Thus, zones that you staggered along the track stay in their positions.
* **Recommendation**: Make the zone tall enough to catch fast cars in at least one video frame. Make the zone short enough so that it does not cover other parts of the track. The default height of 20% is correct for most tracks.

---

## 4. Adjust the Detection Sensitivity

Use the **Sensitivity** control on the camera screen (`⚡ Sensitivity: [ − ] 10% [ + ]`) to adjust the detection sensitivity. The range is **3% to 40%**. The default is **10%**.

* **Adjustment**: Tap `+` or `−`. Each tap changes the sensitivity by **1%**.
* **Automatic save**: The app saves each change immediately. The app keeps the value when you close the app.
* **A lower number gives more sensitivity**:
  * Low values (for example, **3% to 8%**) detect small changes in the image.
  * High values (for example, **15% to 30%**) detect only large changes in color and contrast.
* **Recommendations**:
  * **Increase the sensitivity (use a lower %)** if the app does not count the laps of a car. This can occur with very fast cars, or with dark cars on a dark track.
  * **Decrease the sensitivity (use a higher %)** if the app counts laps that did not occur. Changes in the room light, moving shadows, or small movements of the camera can cause these incorrect laps.
* Start with the default value of **10%**. Do some test laps. Then adjust the value for your track.

---

## 5. Reset the Detection Settings

To set the camera detection back to the default settings, do these steps:
1. In the bottom toolbar, tap **Reset Detection** (↺). A dialog box opens: *"Are you sure you want to reset detection? All detection zones, height, and sensitivity will return to default settings."*
2. Tap **Reset Detection** in the dialog box. If you tap **Cancel**, the app does not change the settings.

The reset makes these changes:
  * All the detection zones go back to their default center positions.
  * The zone height goes back to the default of **20%**.
  * The sensitivity goes back to the default of **10%**.
  * The app deletes the baseline picture. You must take a new baseline picture.

---

## 6. Take the Baseline Picture ("Snap") and Start the Race

The camera compares each live video frame with a picture of the empty track. This picture is the **baseline picture**.

1. Remove all the cars, controllers, and hands from the camera image.
2. In the bottom toolbar, tap **Snap** (camera icon).
3. You hear a camera shutter sound. The flag icon shows the **Before Start** flag (red by default). The Camera is ready.
4. Tap the flag (or tap **Start** on a connected Steward device). A 5-second countdown starts. At the end of the countdown, the race starts. The flag shows the **Running** flag (green by default).
5. When the heat gets to its number of laps or to the end of its time, the heat stops automatically. The flag shows the **Finished** flag (checkered by default).

---

## 7. Control the Race from the Camera Device and Make Track Calls (Pause / Continue)

You can control the race on the Camera device. You do not need a different Steward device.

* **Race Control**: Tap **Race Control** to open the live data panel. The panel shows the driver positions, the number of laps, and the lap times.
* **Track call (pause)**: If a car comes out of its slot, or if there is a track problem, tap the **Power Button** icon. Then:
  * The car detection stops immediately.
  * If you use a smart switch (for example, a Shelly switch), the track power goes off immediately.
  * The race timer stops. The app keeps all the laps and all the positions.
  * The heat does **not** stop.
* **Continue the race**: Tap the **Power Button** icon again. A 5-second countdown with warning beeps starts. At 0 seconds, the track power comes on again, and the car detection starts again. The race continues from the point where it stopped.

---

## 8. The "Clear Laps" Button

* **Clear Laps**: Tap **Clear Laps** in the bottom toolbar to delete all the race data and start again.
* **Confirmation**: A dialog box opens: *"Are you sure you want to clear the current laps? All laps and race data will be reset."*
* Tap **Clear Laps** in the dialog box. Then the app deletes the current laps, the heat data, and the standings. This confirmation prevents accidental loss of race data.

---

## 9. Camera Zoom, Movement Detection, and a New Baseline Picture

* **Zoom**: If the camera is high above the track, or if it has a wide-angle lens, pinch the screen to zoom. Zoom until the lanes fill the image.
* **Movement detection**: The app monitors the camera for movement. If the camera moves or vibrates strongly, a warning shows on the screen. The app deletes the baseline picture automatically.
* **New baseline picture**: After a movement or a zoom change, the app deletes the baseline picture. Make sure that the track is clear. Then tap **Snap** to take a new baseline picture.

---

## 10. Turn Lanes On and Off

You can use only some of the lanes of your track. For example, you can race on 3 lanes of a 4-lane track. You can also turn off a lane that has dirty contacts.

* **Turn a lane on or off**: In **Race Setup** (🏁), tap a numbered lane circle in the lane row. This turns the lane ON (active) or OFF.
* **Rotation**: The drivers move only through the active lanes. The app does not put a driver on a lane that is off.
* **Detection**: The camera ignores all movement on the lanes that are off. A car on a lane that is off does **not** add laps, make lap sounds, or stop the heat.
* **Display**: On the Camera screen, the lane header shows the lanes that are off with a dim color. It shows `"-"` for the driver name and the lap count. The Steward standings do not show these lanes.
* **Save**: The app saves the lane settings immediately. The settings do not change when you go to other screens. They also do not change when you select drivers or change the number of drivers.
