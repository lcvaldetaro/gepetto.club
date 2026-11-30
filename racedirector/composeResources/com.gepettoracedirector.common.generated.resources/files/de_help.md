# Gepetto Race Director Benutzerhandbuch

Willkommen beim **Gepetto Race Director**, einem umfassenden Rennmanagementsystem für Slotcar-Rennen. Die Anwendung arbeitet nahtlos mit dem optischen Kamerasystem des **Gepetto Slot Car Lap Counter** und dem Hintergrundserver zusammen, um Echtzeit-Telemetrie, Laufplanung, Fahrerverwaltung, Meisterschaftstabellen und Rennhistorien bereitzustellen.

---

## 📷 Verwendung der Gepetto-Kamera mit Race Director

**Gepetto Race Director** steuert die Rennabläufe für die optische Zeitmessung des **Gepetto Slot Car Lap Counter**:
* **Kamera-Aufbau**: Platzieren Sie das Kameragerät mit der Lap-Counter-App (Smartphone oder PC mit USB-Webcam) auf einer Brücke direkt über der Start-/Ziellinie.
* **Netzwerk**: Stellen Sie sicher, dass sich beide Geräte im **selben WLAN-Netzwerk** befinden (bei PCs können beide auch auf demselben PC laufen).
* **Streckenkonfiguration**: Die Standardstrecke in Race Director ist bereits vorkonfiguriert (Plug-and-Play). Für eigene Strecken öffnen Sie **Setup -> Strecken** und fügen unter Kamera-Zeitmessung **`+ Gepetto Kamera`** hinzu.
* **Verbindung überprüfen**:
  1. Wählen Sie auf der **Startseite** die **Rennsteuerung**, wählen Sie Ihre Strecke und klicken Sie auf **🏁 Rennsitzung initialisieren**.
  2. Prüfen Sie in der Symbolleiste für **Aktives Rennen** das grüne **Kamera-Status-Badge** für die aktive WebSocket-Verbindung.
  3. Klicken Sie auf **`📷 SNAP`**, um ein Referenzbild aufzunehmen und die Zwei-Wege-Kommunikation zu testen.
* **Rennsynchronisation**: Das Starten eines Heats startet Countdown und Rundenerfassung auf beiden Geräten synchron.

---

## 🚀 Schnellstart: Ihr erstes Rennen starten

1. **Serverstatus überprüfen**:
   - Stellen Sie sicher, dass der Server online ist (`SERVER ONLINE` in der oberen rechten Ecke).
   - Bei Offline-Status in den **Einstellungen** (`Datei -> Einstellungen` oder Reiter **Einstellungen**) den lokalen Server aktivieren und Port `8077` prüfen.
2. **Setup-Daten hinzufügen**:
   - In **Setup -> Fahrer** Fahrerprofile anlegen.
   - In **Setup -> Strecken** ein Streckenlayout erstellen.
   - In **Setup -> Rennen** ein Rennregelformat (z. B. 5 Runden Round Robin) definieren.
3. **Rennsteuerung konfigurieren**:
   - Wählen Sie auf der **Startseite** die Option **Rennsteuerung** (über das Menü auf dem Desktop oder den Reiter **Rennsteuerung** auf Mobilgeräten):
     - Auf breiten Bildschirmen Fahrer links per **`+`** oder **Alle hinzufügen** auswählen, rechts Strecke & Format wählen.
     - Auf Mobilgeräten im Reiter **👥 Rennfahrer** Fahrer wählen, dann zum Reiter **🏁 Rennsteuerung** wechseln.
4. **Gepetto-Kamera verbinden (Für echte Rennen)**:
   - Die **Gepetto-Kamera** auf dem **Lap Counter** muss sich im selben Netzwerk wie der **Race Director** befinden, und der Kamerabildschirm darauf muss geöffnet sein, bevor Sie ein echtes Rennen starten. (Wenn es sich nur um eine Demo handelt, ist dies natürlich nicht erforderlich).
5. **Rennen initialisieren und starten**:
   - Klicken Sie auf **🏁 Rennsitzung initialisieren**.
   - Auf dem Bildschirm **Aktives Rennen** auf **▶️ Start** klicken (oder an der Kamera starten)!

---

## 🏁 Der Rennsteuerungs-Bildschirm

Der **Rennsteuerungs**-Bildschirm wird durch Auswahl von **Rennsteuerung** auf der **Startseite** aufgerufen.

### 📱 Adaptive Layouts
* **Desktop & Breites Querformat (≥ 720dp)**: 2-Spalten-Nebeneinander-Layout (**Rennfahrer** links, **Rennsitzungskonfigurator** rechts).
* **Mobiles Hochformat & Kompakt (< 720dp)**: Reiter-Layout mit **🏁 Rennsteuerung** und **👥 Rennfahrer (N)** sowie **"Fertig, zum Renn-Setup 🏁"**.

### 1. Rennfahrer (Fahrer-Pool)
* **`+` / `−`**: Fahrer zwischen Teilnehmern und Bank verschieben.
* **Alle hinzufügen / Alle entfernen**: Schnellverwaltung des Rosters.
* **Zufällig**: Durchmischen für faire Laufrotationen.
* **Suchleiste**: Schnelle Fahrersuche.

### 2. Rennsitzungskonfigurator
* **Aktiver Datenbank-Umschalter** *(Nur Admin)*.
* **Meisterschaftsauswahl**: Verknüpfung mit Liga oder **Keine (Eigenständig)**.
* **Renn- oder Event-Modus**: Umschalten zwischen Einzelrennen (`Rennen`) und Turnieren (`Event`).
* **Streckenauswahl**: Mit Kamera-Badge (📷).
* **Demo-Modus aktivieren**: Programmgesteuerte Rundensimulation.
* **🏁 Rennsitzung initialisieren**: Initialisiert die Sitzung und öffnet das Dashboard.

---

## ⏱️ Aktives Rennen: Heat Live-Timing & Rangliste (`Aktives Rennen`)

### 📱 Adaptive Dashboard-Layouts
* **Desktop & Breites Querformat (≥ 720dp)**: Telemetrietabelle links, skalierte Spalte rechts (Flagge, Laufzähler, Bestenliste, Rekorde, nächster Lauf).
* **Mobiles Hochformat & Kompakt (< 720dp)**: Kopfzeile mit Exportmenü & Bestenliste, Flaggen-/Laufstatus, Aktionsleiste und scrollbare Spurkarten.

### 🕹️ Live-Aktionsleiste
* **`📷 SNAP`** / **`🛑 STOP`**: Optische Kamera erfassen oder trennen.
* **`▶️ Start` / `⏸️ Pause` / `▶️ Fortsetzen`**: Countdown starten, pausieren oder fortsetzen.
* **`⏩ Nächster Lauf`**: Zum nächsten Lauf vorrücken.
* **`🔄 Lauf neu starten`**: Lauf von 0 neu starten.
* **`⏭️ Lauf überspringen`**: Lauf abbrechen und vorrücken.
* **`⏳ Lauf verschieben`**: Lauf an das Ende des Plans schieben.
* **`🏁 Rennen beenden`**: Rennen sofort beenden und Ergebnisse speichern.

### 3-Punkte-Menü (Exportieren)
* **Rennen speichern**, **Als CSV exportieren**, **Als Excel exportieren**, **Als PDF exportieren**.

---

## 🏆 Live-Bestenliste (`ActiveLeaderboardView`)

* **Hochformat**: 1 Fahrer pro Zeile mit vollständigen Telemetriewerten.
* **Querformat**: 2 Fahrer pro Zeile im Kartenraster.
* **Kompakte Ansicht** vs. **Großbildschirm-Ansicht**.
* Podium-Medaillen, Spurfarben, Runden, Abstände, Durchschnitts-/Medianzeiten und Tankanzeigen.

---

## 🏎️ Einzelspur Live-Timing (`ActiveLaneView`)

* **Hero-Banner**: Name, Rang, Runden, Abstände.
* **Timing-Kacheln (1 Zeile mit 4 Werten)**: **LETZTE RUNDE**, **BESTE RUNDE**, **DURCHSCHNITT**, **KONSTANZ**.
* **Kraftstoffstatus**, **Rundentabelle & Sparkline**, **Rekordvergleich** und **Spurumschalter (`[L1]`, `[L2]`, ...)**.
* Während eines Boxenstopps wird die Kraftstoffanzeige cyan, zeigt **PIT** und der Kraftstoffstand steigt in Echtzeit an.

---

## 👤 Fahrer-Setup (`Setup -> Fahrer`)
Fahrerprofile erstellen und verwalten.

---

## 🏎️ Strecken-Setup & Editor (`Setup -> Strecken`)
Streckenlayouts mit 1–8 Spuren, Farben, Längen und optischer Gepetto-Kamerazeitmessung konfigurieren.

---

## 🏁 Rennen-Setup (`Setup -> Rennen`)
Rotationsstile: Round Robin, Friendly Round Robin, European Round Robin, Single Heat, Single Heat Solo, Single Heat Solo All Lanes, Single Heat Solo All Lanes Accumulate.

---

## 👥 Weitere Setup-Optionen (`Setup -> Teams`, `Setup -> Events`, `Setup -> Meisterschaften`)
Teams, mehretappige Events und Meisterschaften mit Punkteabzugregeln verwalten.

---

## 🔍 Datenbanksuchfunktion (`Verlauf -> Suche`)
Echtzeitsuche nach Fahrern, Strecken, Rennen, Events, Meisterschaften und Teams mit Direktübernahme in die Rennsteuerung.

---

## 🏁 Rennhistorien-Protokoll (`Verlauf -> Rennhistorie`)
Archiv aller absolvierten Rennen mit Filterung, Rundenaufschlüsselung und CSV-Export.

---

## 🛡️ Benutzer-Setup (`Setup -> Benutzer`)
Verwaltung von Benutzerkonten und Rollen (**Admin**, **Director**, **None**).

---

## ⚙️ Systemeinstellungen (`Einstellungen`)
Erscheinungsbild (Themes), Sprachauswahl, integrierter Server (Haupt-Renncomputer vs. Zweitbildschirm, Port 8077, Dienstname racedirector für Zuschauer-Bildschirme und Lap Counter Billboard-TVs) und Gefahrenbereich (nur Admin) für Datenbank-Backups (.zip Export/Import und Reset).
