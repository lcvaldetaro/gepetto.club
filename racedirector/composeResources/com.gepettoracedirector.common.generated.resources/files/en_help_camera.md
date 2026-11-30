# 📷 Use the Gepetto Camera with Race Director

**Gepetto Race Director** works with the **Gepetto Slot Car Lap Counter** camera application. The Lap Counter application uses a device camera (smartphone, tablet, or computer with a webcam) as an optical timing sensor. The Race Director manages race rules, rotations, scoreboards, and telemetry.

---

## 🏗️ 1. Physical Camera Setup

1. **Position the Camera**: Place the camera directly above the start and finish line. Point the camera down at the track lanes.
2. **Set the Lighting**: Make sure that the lighting across all lanes is steady and uniform.
3. **Start the Camera Application**: Open the **Gepetto Slot Car Lap Counter** application and start the camera timing mode.

---

## 🌐 2. Network Connection and Discovery

1. **Local Network**: Connect both devices to the same local Wi-Fi network or subnet.
   * *Note: If both applications run on computers, they can run on the same computer.*
2. **Automatic Discovery**: The Lap Counter camera announces its service on the local network with mDNS and WebSockets.

---

## 🛠️ 3. Configure the Camera on Your Track

The default track in Race Director is already configured for the Gepetto Camera. Connect both devices to the same local network to start racing.

To change settings or configure a custom track:
1. Open **Setup -> Tracks** in Race Director.
2. Select your track and click **Edit Track** (or click **+ Add Track**).
3. In the **Camera Timing Interface** section, click **+ Gepetto Camera**.
4. Set the camera service name or keep the default name for automatic discovery.
5. Click **Save Track**.

---

## 🔍 4. How to Verify Connection

Follow these steps to verify that Race Director connects to the camera:

1. **Initialize a Race Session**:
   - Open **Race Control** from the main menu or navigation bar.
   - Select your track and add participating drivers.
   - Click **Initialize Race Session**.
2. **Check the Toolbar Badge**:
   - On the **Active Race** screen, check the toolbar for the **Camera Status Badge**. A green camera icon or `CONNECTED` badge shows that the WebSocket connection is active.
3. **Test the Camera Snapshot (`SNAP`)**:
   - Click **SNAP** on the toolbar.
   - Race Director sends a command to the camera to capture a new background reference image.
   - If the camera captures the image, two-way communication works correctly.

---

## 🏎️ 5. Start Heats and Live Timing

* **Synchronized Starts**: Click **Start** in Race Director or on the camera device. The countdown timers synchronize automatically.
* **Lap Detection**: When cars cross the start and finish line under the camera, the camera sends lap events to Race Director in real time.
* **Live Telemetry**: Race Director calculates lap times, fastest laps, and intervals, and updates the spectator scoreboards.

---

## ⏱️ 6. Fractional Lap Synchronization and Authority

* **Automatic Synchronization**: Race Director automatically synchronizes the track's fractional scoring mode (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) to the camera upon race start.
* **Camera Setting Retention**: The camera retains these synchronized settings even after disconnecting from Race Director.
* **Single Camera Per Track**: Fractional last lap synchronization supports one camera per track.
* **Version Compatibility**: Older camera versions without fractional lap support safely report `0` fraction to Race Director.
* **Camera Authority Rule**: In automatic modes, if the camera and Race Director agree on the number of completed whole laps for a lane, Race Director uses the camera's reported fractional lap for that lane. If lap counts disagree, Race Director falls back to its own calculated fraction.
