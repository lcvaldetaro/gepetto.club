# ⚙️ System Settings (`Settings`)

Use the **Settings** screen to configure the theme, language, network connections, and database files.

---

## 🎨 1. Application Theme

Select the theme for the interface:
* **System Theme**: Matches the light or dark setting of your operating system.
* **Light Mode**: Light background for bright rooms.
* **Dark Mode**: Dark background for low-light pit areas and scoreboards.

---

## 🌐 2. Language

* **Language Selector**: Changes the interface language.
* **Supported Languages**: English, German (*Deutsch*), Spanish (*Español*), French (*Français*), Italian (*Italiano*), and Portuguese (*Português*).
* **System**: Follows the default language of your operating system.

---

## 🖥️ 3. Server and Network Configuration

Race Director can run as a server or as a client on Desktop and Android:
* **On Desktop**: The local server runs by default.
* **On Android**: The local server is off by default to save battery. To host races on Android, set **Run local Server** to `ON`.

### When Server is ON (This Device Hosts the Race)
Use this mode when this device controls the race and connects to the camera:
* **Run local Server**: Set to `ON`.
* **Server Port** (Default: `8077`): Network port where clients connect.
* **WebSocket Service Name** (Default: `racedirector`): Service name announced on the network. Companion displays and the Lap Counter Billboard find this name automatically.
* **Local IP Address**: Displays the IP address of this device.

### When Server is OFF (This Device is a Client or Display)
Use this mode when this device connects to a server running on another machine:
* **Run local Server**: Set to `OFF`.
* **Server Port**: The port of the remote race server (default: `8077`).
* **WebSocket Service Name**: The service name of the remote race server (default: `racedirector`).
* **Server IP Address**: The IP address of the remote race server. Enter this only if automatic discovery fails.

---

## ⚠️ 4. Database Management

*(Admin Only)*

* **Export DB**: Saves the active database to a compressed `.zip` backup file.
* **Import DB**: Restores a database from a `.zip` backup file.
* **Reset DB to Factory Defaults**: Restores the database to default starter data (sample tracks, drivers, and race formats).

> **📱 Android File Locations:**
> The application uses fixed filenames in your **Downloads** folder:
> - **Export DB**: Saves as `racedirector_backup.zip`.
> - **Import DB**: Reads from `racedirector_backup.zip`.
> - **Export Settings**: Saves as `gepettoracedirector_settings.json`.
> - **Import Settings**: Reads from `gepettoracedirector_settings.json`.
