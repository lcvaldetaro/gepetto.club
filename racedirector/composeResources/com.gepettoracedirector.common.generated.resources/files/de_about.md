# Gepetto Race Director

**Gepetto Race Director** ist die Begleit-App zum **Gepetto Slot Car Lap Counter**, entwickelt für Slotcar-Rennfahrer und Club-Veranstalter, die umfassende Funktionen eines professionellen Rennmanagementsystems (RMS) benötigen.

Während der Gepetto Slot Car Lap Counter die optische Rundenzählung und Zeitmessung über eine Gerätekamera oder einen PC mit USB-Webcam übernimmt, erweitert der **Race Director** Ihre Rennen zu einer kompletten Plattform: mit intelligenter Laufplanung, Fahrerverwaltung, Meisterschaftstabellen, Telemetrieanalysen, Zuschauer-Displays und Unterstützung mehrerer Geräte im Netzwerk.

---

## 🏎️ Hauptmerkmale & Funktionen

* **Begleit-App zum Gepetto Lap Counter**:
  Direkte Verbindung mit dem optischen Zeitmesssystem des **Gepetto Slot Car Lap Counter** über schnelle WebSockets zur Echtzeitübertragung aller Rundenimpulse.
* **Billboard-TV-Integration**:
  Wenn der **Gepetto Lap Counter** auf einem Fernseher läuft, kann sich dessen **Billboard** direkt mit dem Race Director verbinden, um die aktuelle **Rangliste (Leaderboard)** und das **Heat Live Timing** anzuzeigen.
* **Umfassende Rennformate & Lauf-Rotationen**:
  Unterstützt zahlreiche Renn-Engines wie **Round Robin**, **Friendly Round Robin** (ausgeglichene Pausen), **European Round Robin** (Spurwechsel ungerade/gerade), **Einzel-Shootouts** und **Solo-Zeitfahren**.
* **Echtzeit-Telemetrie & Live-Dashboards**:
  Live-Spurzeiten, automatische Rundenerfassung, Abstands- und Intervallberechnung zum Führenden, Bestzeiten-Hervorhebung und Rundenverlauf-Diagramme.
* **Ranglisten- & Live-Timing-Displays**:
  Anpassungsfähige Anzeigetafeln für externe Monitore, Boxen-Bildschirme und Fernseher.
* **Streckenkonfiguration**:
  Mehrspuriger Strecken-Designer (1 bis 8 Spuren) mit individuellen Spurfarben, Spurlängen und Sektorenauflösungen.
* **Fahrer-, Team- & Meisterschaftsverwaltung**:
  Verwaltung von Fahrerprofilen, Team-Staffeln für Langstreckenrennen und Ligen mit Streichresultat-Regeln.
* **Rennhistorie, Analysen & Export**:
  Chronologisches Archiv absolvierter Rennen mit detaillierter Rundenanalyse und Export nach **CSV**, **Excel (.xlsx)** und **PDF**.
* **Mehrsprachig & Plattformübergreifend**:
  Verfügbar für macOS, Windows, Linux und Android, vollständig in 6 Sprachen lokalisiert.

---

## 🌐 Architektur & Ökosystem

Gepetto Race Director basiert auf einer **Client-Server-Architektur**:
* **Server-Engine**: Steuert den Rennstatus, Zeitmessereignisse, Lauf-Rotationen und Datenbankspeicherung.
* **Client-Oberfläche**: Reaktionsschnelle Benutzeroberfläche lokal oder auf mehreren Geräten im WLAN.
* **Lap Counter & Billboard-TV-Anbindung**: Verbindet sich nahtlos mit der **Gepetto Slot Car Lap Counter** Kamera (auf Smartphone, Tablet oder PC mit USB-Webcam). Läuft der Lap Counter auf einem Fernseher, verbindet sich dessen **Billboard** mit dem Race Director, um das **Leaderboard** und das **Heat Live Timing** in Echtzeit anzuzeigen.

---

## 📖 Hilfe & Dokumentation

Ausführliche Schritt-für-Schritt-Anleitungen und Detailerklärungen finden Sie im integrierten Handbuch unter **Hilfe -> Benutzerhandbuch** im Hauptmenü.
