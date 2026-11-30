# 📷 Verwendung der Gepetto-Kamera mit Race Director

**Gepetto Race Director** fungiert als offizielle Begleit-App für den **Gepetto Slot Car Lap Counter**. Dabei verwandelt die Lap-Counter-App ein beliebiges Kameragerät (Smartphone, Tablet oder einen PC mit USB-Webcam) in ein optisches Kamerasensorsystem, während der Race Director Rennregeln, Durchgangsrotationen, Anzeigetafeln und die Telemetrie steuert.

---

## 🏗️ 1. Physischer Kamera-Aufbau

1. **Kamera positionieren**: Platzieren Sie das Kameragerät (Smartphone oder PC mit Überkopf-USB-Webcam) direkt über der Start-/Ziellinie mit Blick senkrecht nach unten auf die Spuren.
2. **Beleuchtung**: Sorgen Sie für eine gleichmäßige, schattenfreie Beleuchtung im Erfassungsbereich der Kamera, um eine optimale optische Runderfassung zu gewährleisten.
3. **Kamera-App starten**: Öffnen Sie die App **Gepetto Slot Car Lap Counter** und aktivieren Sie den optischen Zeitmessungs-/Kamera-Modus.

---

## 🌐 2. Netzwerkverbindung & Erkennung

1. **Gleiches lokales Netzwerk**: Stellen Sie sicher, dass sich beide Geräte (der Computer mit **Race Director** und das Gerät mit **Lap Counter**) im **selben WLAN-Netzwerk** bzw. Subnetz befinden. (Hinweis: Wenn sowohl Lap Counter als auch Race Director auf PCs ausgeführt werden, können sie auch auf demselben PC laufen.)
2. **Automatische Erkennung**: Die Kamera des Lap Counters meldet sich automatisch über mDNS und Highspeed-WebSockets im lokalen Netzwerk an.

---

## 🛠️ 3. Kamera auf Ihrer Strecke konfigurieren

> **Tipp**: Die in Race Director vordefinierte **Standardstrecke** ist bereits standardmäßig für die **Gepetto-Kamera** vorkonfiguriert – sie ist direkt Plug-and-Play-fähig! Verbinden Sie einfach beide Geräte mit demselben lokalen Netzwerk.

Wenn Sie jedoch Einstellungen anpassen, weitere Kameras hinzufügen oder eine eigene Strecke einrichten möchten:
1. Öffnen Sie in Race Director **Setup -> Strecken**.
2. Wählen Sie Ihre Strecke aus und klicken Sie auf **Strecke bearbeiten** (oder erstellen Sie eine neue mit **`+ Strecke hinzufügen`**).
3. Klicken Sie im Bereich **Kamera-Zeitmessung** auf **`+ Gepetto Kamera`**.
4. Vergeben Sie den Dienstnamen oder belassen Sie den Standardwert für die automatische Erkennung.
5. Klicken Sie auf **Strecke speichern**.

---

## 🔍 4. Verbindung überprüfen

So prüfen Sie, ob Race Director und die Gepetto-Kamera erfolgreich verbunden sind:

1. **Rennsitzung initialisieren**:
   - Wählen Sie **Rennsteuerung** (über das Menü auf dem Desktop oder die Navigationsleiste auf Mobilgeräten/Tablets).
   - Wählen Sie die konfigurierte Strecke und fügen Sie Fahrer hinzu.
   - Klicken Sie auf **🏁 Rennsitzung initialisieren**.
2. **Symbolleiste im aktiven Rennen prüfen**:
   - Nach dem Laden des Bildschirms **Aktives Rennen** zeigt das **Kamera-Status-Badge** in der Leiste den Verbindungsstatus an. Ein grünes Kamerasymbol bzw. `CONNECTED` bestätigt den aktiven WebSocket-Datenstrom.
3. **Kamera-Referenzbild testen (`📷 SNAP`)**:
   - Klicken Sie in der Symbolleiste auf **`📷 SNAP`**.
   - Race Director sendet einen Befehl an das Kameragerät, um ein neues Referenzbild für die Hintergrundkalibrierung aufzunehmen.
   - Eine erfolgreiche Aufnahme bestätigt die fehlerfreie Zwei-Wege-Kommunikation.

---

## 🏎️ 5. Durchgänge fahren & Live-Zeitmessung

* **Synchroner Start**: Klicken Sie auf **▶️ Start** im Race Director (oder direkt in der Lap Counter App). Der Countdown und die Zeitmessung starten auf beiden Geräten synchron.
* **Präzise Runderfassung**: Sobald Fahrzeuge die Start-/Ziellinie unter der Kamera überqueren, werden Rundenimpulse in Echtzeit an den Race Director übertragen.
* **Live-Telemetrie**: Race Director berechnet Rundenzeiten, Bestzeiten sowie Abstände in Echtzeit und aktualisiert alle Anzeigetafeln.

---

## ⏱️ 6. Synchronisation angebrochener Runden & Priorität

* **Automatische Synchronisation**: Race Director synchronisiert den Modus für angebrochene Runden (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) beim Rennstart automatisch an die Kamera.
* **Einstellungserhalt**: Die Kamera behält diese Einstellungen auch nach einer Trennung von Race Director bei.
* **Eine Kamera pro Strecke**: Die Synchronisation angebrochener Runden unterstützt eine Kamera pro Strecke.
* **Versionskompatibilität**: Ältere Kamera-Versionen ohne Unterstützung angebrochener Runden melden sicher `0` Bruchteile an den Race Director.
* **Prioritätsregel**: Wenn Kamera und Race Director bei den absolvierten vollen Runden einer Spur übereinstimmen, übernimmt Race Director den von der Kamera gemeldeten Bruchteil. Weichen die Rundenzahlen ab, verwendet Race Director seine eigene Berechnung.
