# Set Up the Network

## The Three Roles
You can use more than one device on your local network. Each device has one of these three roles:

* **Camera**: This device is attached above the start/finish line of the track. It detects the cars in the detection zones. It sends the race data to the other devices.
* **Steward**: A second phone, tablet, or computer on the same network. The race official uses the Steward to control the race. For example, the official starts and stops heats and makes track calls.
* **Billboard**: A display for large screens and smart TVs. The Billboard receives live data from the Camera. It shows the standings, the lap times, the best laps, and the heat rotation to the drivers.

### Set Up More Than One Device

1. Connect all the devices (Camera, Steward, and Billboard) to the same Wi-Fi router.
2. On the Camera device, open the app. Then open the **Camera** screen.
3. On the Steward device or the Billboard device, open the app. Then open the **Steward** screen or the **Billboard** screen. The device finds the Camera and connects to it automatically.
4. If you use a web browser, the browser cannot find the Camera automatically. Type the IP address and the port of the Camera. The Camera screen shows these values (for example, `192.168.1.50:8080`). For a manual connection, the port of the Camera must not be 0. Refer to "Connect on Public Wi-Fi".
5. When the other screens show the race data, attach the Camera phone above the track. After this step, you do not have to touch the Camera phone to pause, reset, or set up the race.

### Recommendations

* **Speed**: To get the shortest delay between the Camera and the TV, use a 5 GHz Wi-Fi band. You can also use a local router that is only for the slot car room and that has no internet connection.
* **Sound**: The app speaks announcements and lap data. If you use more than one device, connect the Steward device or the TV to the sound system of the room. Then all the drivers can hear the announcements.

### More Than One Track on the Same Wi-Fi Network

If there is more than one track on the same Wi-Fi network, each track has its own Camera, Steward, and TV.

Give each track its own service name. Set it in the **Name** field of **Settings**. This prevents the screens of Track 1 from connecting to the Camera of Track 2.

1. On all the devices of Track 1 (Camera 1, Steward 1, TV 1), open **Settings**. Set the **Name** field to `_track1._tcp` (or `_redtrack._tcp`).
2. On all the devices of Track 2 (Camera 2, Steward 2, TV 2), open **Settings**. Set the **Name** field to `_track2._tcp` (or `_bluetrack._tcp`).
3. In **Settings**, set a **Track Name** for each track (for example, "Main Oval" or "Hillclimb Track"). All the scoreboards show this name. Thus, each person can see the track that their device is connected to.
4. If you use a web browser, type the IP address and the port of the Camera of that track. For example, type `192.168.1.50:8080` for Track 1 and `192.168.1.51:8081` for Track 2.
