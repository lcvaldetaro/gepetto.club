# Neuigkeiten im Gepetto Slot Car Lap Counter

Willkommen zum neuesten Update! Wir stellen die Begleit-App Race Director Race Management System (RMS) vor, zusammen mit Verbesserungen bei der TV-Fernbedienung, angebrochenen Runden, Zeitansagen, anpassbaren Rennflaggen, Smart Switches und Kamerasteuerungen. Hier sind die wichtigsten Änderungen:

---

## 🏁 Race Director: Rennmanagement-System (RMS) Begleit-App
* **Vollständiges Rennmanagement**: Gepetto Race Director ist das offizielle Rennmanagement-System (RMS) als Begleit-App für die Lap-Counter-Kamera.
* **Automatische Kamerasynchronisation**: Race Director verbindet sich über das lokale WLAN direkt mit Ihrer Lap-Counter-Kamera. Die Kamera übernimmt die optische Runden- und Zeitmessung, während Race Director Rennformate, Spurzuweisungen und Wertungen steuert.
* **Erweiterte Fahrerrotationen**: Führen Sie Mehrfahrer-Rennen mit automatischer Spurrotation durch, einschließlich Round Robin, europäischem Round Robin, freundschaftlichem Round Robin und individuellen Rotationen.
* **Meisterschaften & Datenbanken**: Verwalten Sie Fahrer, Teams, Saisonwertungen, Punktemeisterschaften und detaillierte Rennprotokolle mit Export nach Excel und CSV.
* **Live-Telemetrie & Zuschauer-Anzeigen**: Übertragen Sie Live-Ranglisten und Telemetriedaten auf Fernseher, Tablets, PCs und Webbrowser im lokalen Netzwerk.
* **Jetzt verfügbar**: Auf Android-Geräten über Google Play installieren oder auf dem Desktop (macOS und Windows) nutzen. Tippen Sie auf das Race-Director-Banner auf dem Startbildschirm, um mehr zu erfahren!

---

## 📺 Rennsteuerung per TV-Fernbedienung auf Android TV & Interaktives Billboard
* **Vollständige Rennsteuerung per Fernbedienung**: Starten Sie Läufe und lösen Sie Rennunterbrechungen direkt mit der TV-Fernbedienung auf dem Anzeigebildschirm aus.
* **Play- und Pause-Tasten**: Drücken Sie Play für den 5-Sekunden-Countdown zum Start; drücken Sie Pause oder Stopp für eine sofortige Rennunterbrechung mit Stromabschaltung.
* **Intelligente Umschalttaste**: Fernbedienungen mit kombinierter Play/Pause-Taste starten den Lauf im Stillstand, unterbrechen im Rennen, setzen bei Pause fort und brechen Countdowns ab.
* **Direkte Schnelltasten für Löschen & Foto**: Rücklauf (<<) löscht den Lauf und schneller Vorlauf (>>) erfasst ein neues Sensor-Referenzbild im Stillstand.
* **Universelle D-Pad Steuerleiste**: Minimalistische Fernbedienungen ohne Medientasten (wie Chromecast mit Google TV) können mit Steuerkreuz nach unten die Tasten Start/Unterbrechung, Löschen und Foto ansteuern.
* **Gut sichtbares Warnbanner**: Ein leuchtend gelbes Banner "RENNUNTERBRECHUNG" erscheint sofort auf dem Anzeigebildschirm bei jeder Unterbrechung.
* **Lokalisierte Sprachansagen**: Akustische Warnmeldungen auf Deutsch, Englisch, Portugiesisch, Spanisch, Französisch oder Italienisch.
* **Neuer Reiter "TV" im Handbuch**: Vollständige Anleitungen zur Fernbedienung im neuen Reiter "TV" im Benutzerhandbuch.

---

## 📷 Wichtige Neuerungen bei Kamera & Rennleitung

### 1. Angebrochene Schlussrunden: Genaue Wertung für alle Fahrer
* **Hundertstel-Runden**: Fahrer erhalten eine Wertung für den unvollständigen Teil ihrer letzten Runde. Bei einem Runden-Durchgang gilt das für alle Fahrer außer dem Sieger. Bei einem Zeit-Durchgang gilt es für alle Fahrer, auch für den Führenden. Rundenbruchteile werden auf die Hundertstel-Runde genau berechnet und angezeigt (1/100-Runden-Auflösung, 0% bis 99%), was zu exakten Werten wie **9,58 Runden** führt.
* **Automatische Berechnung oder manuelle Eingabe**: Aktivieren Sie **Angebrochene Schlussrunden** im **Strecken-Setup**, um Bruchteile automatisch zu berechnen (mit oder ohne die Option **Zieldurchfahrt erlauben**) oder manuell über die `-10 / -1 / +1 / +10` Schritt-Tasten (0 bis 99) im Dialogfenster einzugeben.
* **Wertung**: Rennwertungen und Anzeigetafeln sortieren die Fahrer nach ihren gesamten Runden aus allen Durchgängen, auf die Hundertstel-Runde genau. Bei gleicher Summe liegt der Fahrer mit der niedrigeren Gesamtzeit vorne. Wenn Race Director das Rennen steuert, zeigt die **Race Director**-Anzeigetafel die Wertung von Race Director, die andere Wertungsregeln verwenden kann.
* **Benutzerhandbuch**: Alle Einstellungen, Berechnungsformeln und Wertungsregeln finden Sie im Reiter **Angebrochene Runden** im Benutzerhandbuch.

---

### 2. Sprachansage zur Vorwarnung bei zeitgesteuerten Heats
* **Vorwarn-Sprachansage**: Bei zeitgesteuerten Heats kündigt die App nun die verbleibende Zeit vor dem Heat-Ende an (z. B. *"Noch 30 Sekunden!"* oder *"Noch 1 Minute!"*).
* **Feine Granularität & Große Auswahl**: Unter **Strecken-Setup** können Sie eine beliebige Sekundenzahl (1-Sekunden-Genauigkeit bis zu 10 Minuten) eingeben oder Preset-Buttons antippen (`15s`, `30s`, `45s`, `60s`, `90s`, `120s` oder `Aus`).
* **Einstellungen-Steuerung**: In den **Einstellungen (⚙️) -> Sprachbenachrichtigungen -> Verbleibende-Heat-Zeit-Ansage** kann die Ansage separat ein- oder ausgeschaltet werden.
* **Netzwerksynchronisiert**: Die Warnung wird von der Kamera zuverlässig über WebSockets an alle angeschlossenen Steward-, TV-Billboard- und Race-Control-Geräte synchronisiert.

---

### 3. Anpassbare Rennflaggen & 5-Stufen-Flaggenmanagement
Sie können die Flaggenfarben für alle fünf Rennzustände (Vor dem Start, Laufend, Pausiert, Letzte Runde und Beendet) jetzt direkt unter **Strecken-Setup -> Rennflaggen** personalisieren. Dieses Update bietet eine automatische Erkennung der „Letzten Runde“ mit weißer Flagge und Sprachansagen für runden- und zeitbasierte Durchgänge, kontrastreiche Flaggengrafiken mit schwarzer Konturlinie sowie eine synchrone Flaggenanzeige auf Kamera-, Rennleitungs-, Steward- und Anzeigetafel-Bildschirmen.

---

### 4. Smart-Switch-Relais-Integration (Automatischer Bahnstrom)
* **Shelly-Hardware-Unterstützung**: Kompatibel mit Shelly-WLAN-Schaltern und -Steckdosen der 1. und 4. Generation (z. B. Shelly 1, Shelly Plus 1, Shelly Plug).
* **Einfache WLAN-Einrichtung**: Installieren Sie das Gerät mit der offiziellen Shelly-App im lokalen WLAN und ermitteln Sie dessen zugewiesene lokale IP-Adresse direkt in der App.
* **In-App-Konfiguration**: Tragen Sie die IP unter **Einstellungen (⚙️) -> Intelligenter Schalter** ein, tippen Sie auf **Schalter testen** und prüfen Sie den Online-Status in Echtzeit.
* **Vollautomatische Rennsteuerung**: Der Bahnstrom schaltet sich bei Sekunde 0 des Start-Countdowns ein, schaltet sich bei Bahnunterbrechung (Pause) sofort ab und trennt den Strom automatisch bei Durchgangsende.
* **Eigene Anleitung im Handbuch**: Im Benutzerhandbuch finden Sie jetzt den neuen Reiter **Intelligenter Schalter** mit ausführlichen Hinweisen.

---

### 5. Integrierte Rennleitung & Live-Telemetrie im Kamerabildschirm
* **Telemetrie direkt in der Kamera**: Tippen Sie auf **Rennleitung** im Kamerabildschirm, um die Live-Rangliste einzublenden.
* **Echtzeit-Übersicht**: Verfolgen Sie Rundenzeiten, Bestzeiten und Abstände zwischen Fahrern, ohne ein zweites Rennleiter-Gerät aufbauen zu müssen.

---

### 6. Feineinstellung der Erkennungszonen & Empfindlichkeit
* **Einheitlicher Höhen-Schrittschalter**: Passen Sie die Höhe aller Spur-Erkennungszonen gleichzeitig über das Bildschirmelement an (`📐 Höhe: [ − ] 20% [ + ]`).
* **Präzise Empfindlichkeitseinstellung**: Justieren Sie die Empfindlichkeit in feinen 1%-Schritten (`⚡ Empfindlichkeit: [ − ] 10% [ + ]`), um Geisterrunden auszuschließen oder dunkle Autos sicher zu erfassen.
* **Freie Positionierung**: Verschieben Sie Erkennungszonen beliebig auf dem Bildschirm, um gekrümmte oder versetzte Start-/Ziellinien perfekt abzudecken.
* **Erkennung zurücksetzen mit Sicherheitsbestätigung**: Die untere Symbolleiste verfügt über die Schaltfläche **Erkennung zurücksetzen** (↺) mit Bestätigungsdialog (*„Möchten Sie die Erkennung wirklich zurücksetzen?“*), um Erkennungszonen, Höhe, Empfindlichkeit und Referenzbild ohne versehentliche Betätigung zurückzusetzen.
