# Connect on Public Wi-Fi

## Why the Devices Cannot Find Each Other on Public Wi-Fi

You can take your slot car track to a public location. For example, a hotel, a hobby shop, a community center, a school, or a coffee shop. At that location, you can connect all your devices to the same public Wi-Fi network. But possibly the devices do not connect to each other.

This occurs because public networks have privacy barriers. These barriers protect the users from each other:
- **Barriers between devices**: All your devices show the same Wi-Fi name. But the public network does not let the devices communicate directly with each other. The devices can connect only to the internet.
- **Blocked announcements**: Usually, LapCounter devices find each other automatically. Each device sends an announcement on the local network. Public networks block these announcements to decrease the wireless traffic.

You can use one of these three procedures to connect your devices at all locations.

---

## Procedure 1: Use Your Phone as a Personal Hotspot (Recommended)

This is the easiest and most reliable procedure when you are away from home. Your phone makes its own private Wi-Fi network. You do not use the Wi-Fi of the location.

A personal hotspot operates like a home router. It has no privacy barriers between your devices. The Camera and the other screens find each other immediately. **You do not need cellular data.** The devices communicate locally through Wi-Fi.

### Procedure:

#### Step 1: Turn On the Hotspot on Your Phone
- **Android**:
  1. Open the **Settings** app on your phone.
  2. Tap **Network & internet** (or **Connections** on Samsung devices).
  3. Tap **Hotspot & tethering**. Then select **Wi-Fi hotspot**.
  4. Set the switch to **ON**.
  5. Write down the **Hotspot name** and the **Hotspot password** that the screen shows.
- **iPhone / iPad**:
  1. Open the **Settings** app.
  2. Tap **Personal Hotspot**.
  3. Set **Allow Others to Join** to on.
  4. Write down the **Wi-Fi Password** that the screen shows.

#### Step 2: Connect Your Other Devices to the Hotspot
1. On each of your other devices (for example, the Steward tablet or the Billboard screen), open the **Wi-Fi settings**.
2. Select the hotspot name of your phone from the list of networks.
3. Type the hotspot password and connect.

#### Step 3: Open LapCounter
- Open LapCounter on all the devices. The Steward screen and the Billboard screen find the Camera and connect to it automatically.

---

## Procedure 2: Connect Manually with the IP Address and the Port

If you must use the Wi-Fi of the location, you can connect without automatic discovery. On the other devices, type the network address of the Camera (its IP address and its port number).

Each device on a Wi-Fi network has an **IP address** (for example, `192.168.1.50`). The Camera receives connections on a **port** (for example, `8080`).

> **Port 0:** The default port of the Camera is `0`. With port `0`, the device selects a temporary port and announces it through automatic discovery (mDNS). Public Wi-Fi blocks automatic discovery. Thus, the other devices cannot find this temporary port, and you cannot use port `0` for a manual connection. Before you set up the other screens, set a fixed port on the Camera phone.

### Procedure:

#### Step 1: Set a Fixed Port on the Camera Phone
1. Open LapCounter on the **Camera device**.
2. Tap the **Settings** icon (gear).
3. Scroll down to the **Name**, **IP Address**, and **Port** fields. On a TV, these fields are in the **Camera WebSockets** section.
4. Find the **Port** field. If it shows `0`, tap it and type a fixed port number (for example, `8080`).
5. Close **Settings**.

#### Step 2: Find the IP Address and the Port of the Camera
1. On the Camera device, open the **Camera** screen.
2. Look at the top of the screen (or at the camera data banner). The screen shows the local network address of the Camera in this format:
   `192.168.1.50:8080`
   - The numbers before the colon (`192.168.1.50`) are the **IP address**.
   - The number after the colon (`8080`) is the **port**.

#### Step 3: Type the Address on the Steward Device or the Billboard Device
1. Open LapCounter on the other device (Steward or Billboard).
2. Tap the **Settings** icon (gear).
3. Scroll to the **Name**, **IP Address**, and **Port** fields. On a TV, these fields are in the **Camera WebSockets** section.
4. In the **IP Address** field, type the IP address of the Camera (for example, `192.168.1.50`).
5. In the **Port** field, type the same port as on the Camera (for example, `8080`).
6. Close **Settings**. The device tries to connect directly to the Camera.

*NOTE: Some public Wi-Fi networks block all direct communication between devices. On these networks, the connection stops after some time, also when the IP address is correct. If this occurs, use Procedure 1 (personal hotspot) or Procedure 3 (travel router).*

---

## Procedure 3: Use a Travel Router

Do you race frequently at clubs, hobby shops, or community centers? Then a small travel router is a good item for your race kit.

A travel router is a small Wi-Fi unit. You connect it to a wall outlet or to a USB battery. It makes a private Wi-Fi network only for your slot car equipment:
- You do not need an internet connection. LapCounter needs only local Wi-Fi between the devices.
- Other people at the location do not cause interference. The connection is fast.

### Procedure:
1. Connect the travel router to electrical power.
2. Connect your Camera phone, your Steward tablet, and your Billboard screen to the Wi-Fi network of the router.
3. Open LapCounter on all the devices. The devices connect automatically.
