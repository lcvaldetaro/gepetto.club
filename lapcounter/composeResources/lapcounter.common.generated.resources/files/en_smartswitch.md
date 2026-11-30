# Smart Switch Guide: Automatic Track Power Control

Lap Counter can control a smart switch on your local Wi-Fi network. The smart switch turns the electrical power of your slot car track on and off automatically.

---

## ⚡ Hardware Requirements

> **IMPORTANT:** You must use a **Shelly switch of Generation 1 or Generation 4 (Gen 1 or Gen 4)**.

### Applicable Devices:
* **Shelly Gen 1**: Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (Gen 1 firmware).
* **Shelly Gen 4 (Gen 4 / Plus / Pro series)**: Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1, and other relays that are compatible with Gen 4.
* Lap Counter does not operate with other smart plugs. It operates only with Shelly devices that use the Gen 1 / Gen 4 local HTTP REST interface.

---

## 🏎️ How the Automatic Track Power Operates

After you set up the smart switch, Lap Counter controls the track power automatically during races:

1. **Race start (countdown)**:
   * When you tap the flag to start a heat, a 5-second countdown starts, with warning beeps (5... 4... 3... 2... 1...).
   * During the countdown, the track power stays **OFF**. This prevents false starts.
   * At 0 seconds (green light and high beep), the track power comes **ON** immediately, and the lap timing starts.

2. **Track call (pause, yellow flag)**:
   * On the Camera screen, tap the **Power Button** icon to make a track call. For example, make a track call when a car comes out of its slot.
   * The track power goes **OFF** immediately. All the cars stop.
   * The lap detection stops, and the race timer stops. The app keeps all the laps. The heat does not change.

3. **Continue after a track call**:
   * Tap the **Power Button** icon again. A 5-second countdown starts.
   * At 0 seconds, the track power comes **ON** again, and the race continues.

4. **End of the heat (checkered flag)**:
   * When the heat stops (the last lap is complete or the time ends), the track power goes **OFF** immediately.
   * This stops all the cars immediately and prevents crashes after the finish.

5. **Clear or reset the race**:
   * When you clear the race or reset a heat, the track power goes **OFF**.

---

## 🔌 Installation and Setup (with the App of the Switch)

### Step 1: Connect the Wires

> **WARNING:** DISCONNECT THE ELECTRICAL POWER BEFORE YOU CONNECT THE WIRES. SOME SHELLY RELAYS USE MAINS VOLTAGE. MAINS VOLTAGE CAN KILL YOU. IF YOU ARE NOT SURE HOW TO CONNECT THE RELAY, GET HELP FROM A QUALIFIED ELECTRICIAN.

* Relays with dry contacts: for example, Shelly 1 or Shelly Plus 1. On these relays, connect the **`I` (Input)** and **`O` (Output)** terminals in series with the positive DC wire. This wire goes between your power supply and the track rails or the driver stations.
* If you use a Shelly Plug, connect the power supply (transformer) of the track to the smart plug.

### Step 2: Install the Switch with Its App
* Download and open the official app of the switch (for example, the **Shelly Smart Control** app for iOS or Android).
* Follow the instructions in the app of the switch. Add the new device and connect it to your local 2.4 GHz Wi-Fi network.

### Step 3: Find the IP Address in the App of the Switch
* After the installation, use the app of the switch to find the IP address of the switch:
  1. Open the device in the Shelly app.
  2. Go to **Settings** -> **Device Information** / **Network** (or the Wi-Fi settings).
  3. Find the **IP address** (for example: `192.168.1.120`).
* **Recommendation:** Give the switch a static IP address. Or reserve the DHCP address of the switch in your router or in the app of the switch. Then the IP address does not change.

---

## 📱 Set Up Lap Counter

1. Open Lap Counter and go to the **Home** screen.
2. Tap the **Settings** icon (⚙️) in the top bar.
3. In **Settings**, go to the **Smart Switch** section. Tap **Configure Smart Switch**.
4. In the **Switch IP Address** field, type the IP address of the switch (for example: `192.168.1.120`).
5. Tap **Test Switch**.
6. The app connects directly to the switch (`http://<ip>/shelly`). The result is one of these:
   * **Online (green)**: The connection is correct. Lap Counter shows the device ID (for example, `shellyplus1-a0a3b3`). Lap Counter saves the IP address automatically.
   * **Unreachable (red)**: The app cannot connect to the switch. Make sure that the IP address is the same as the address in the app of the switch. Make sure that the two devices are on the same Wi-Fi network.

---

## 🛠️ Troubleshooting

* **The switch shows "Unreachable"**:
  * On the device that operates Lap Counter, open `http://<ip>/shelly` in a web browser. Make sure that the page opens.
  * Make sure that AP isolation (client isolation) is off on your Wi-Fi router.
  * Make sure that the router (DHCP) did not give a new IP address to the switch.
* **Model generation**:
  * Make sure that your device is a **Gen 1** or **Gen 4** Shelly model.
* **Network delay**:
  * Make sure that the Wi-Fi signal is strong at the track table. Then the relay operates immediately.
