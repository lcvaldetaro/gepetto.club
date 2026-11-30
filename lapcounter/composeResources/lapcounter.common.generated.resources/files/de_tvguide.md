# Anleitung zur Rennsteuerung per TV-Fernbedienung auf Android TV und Fire TV

Verwandeln Sie Ihren Großbildfernseher in eine interaktive Rennanzeige für Zuschauer und in eine Rennleiter-Konsole. Wenn Sie Gepetto Slot Car Lap Counter auf **Android TV** oder **Amazon Fire TV** nutzen, können Sie Telemetriedaten live verfolgen und die Läufe direkt mit der Fernbedienung steuern.

---

## 📺 Übersicht und Bahnverbindung

* **Live-Zuschaueranzeige**: Der Anzeigebildschirm (Billboard) bietet eine Vollbildansicht von Rennständen, Führungsrunden, Fahrerzeiten und animierten Rennflaggen.
* **Automatische WLAN-Verbindung**: Sobald sich Ihr TV im selben WLAN wie das Kameragerät befindet, verbindet sich die App automatisch über WebSockets (mDNS / Bonjour) ohne manuelle Einrichtung.
* **Automatische Bahnstromsteuerung**: In Verbindung mit einem Shelly Smart Switch schaltet die Fernbedienung den Bahnstrom beim Start, bei Rennunterbrechungen und im Ziel automatisch ein und aus.

---

## 🎮 Rennen mit der TV-Fernbedienung steuern

Auf dem Anzeigebildschirm können Sie das Rennen mit den Standard-Medientasten der Fernbedienung steuern:

| Taste | Aktion | Verhalten und Beschreibung |
|---|---|---|
| **Wiedergabe / Play (▶)** | **Lauf starten / fortsetzen** | Startet den akustischen 5-Sekunden-Countdown (5... 4... 3... 2... 1...). Bei 0 Sekunden schaltet der Bahnstrom ein und das Rennen beginnt. Bei Rennunterbrechung startet Play den 5-Sekunden-Countdown zur Wiederaufnahme. |
| **Pause (⏸) / Stopp (⏹)** | **Rennunterbrechung (Gelbe Flagge)** | Hält das Rennen sofort an, trennt den Bahnstrom, schwenkt die gelbe Flagge und spielt die Sprachansage (*"Gelbe Flagge, Rennunterbrechung!"*). Während eines Countdowns bricht die Taste den Countdown ab. |
| **Play / Pause (⏯)** | **Intelligente Umschalttaste** | Fernbedienungen mit kombinierter Play/Pause-Taste passen sich automatisch an: Startet den Lauf im Stillstand; ruft Rennunterbrechung im Rennen auf; setzt bei Pause fort; bricht aktive Countdowns ab. |
| **Rücklauf (⏮ / <<)** | **Runden des Laufs löschen** | Löscht die Runden und Zeiten des aktuellen Laufs (`CLEAN`). Während des Rennens, bei Pause oder während des Countdowns strikt gesperrt. |
| **Schneller Vorlauf (⏭ / >>)** | **Kamera-Referenzfoto aufnehmen** | Erfasst ein neues Referenzbild auf der Kamera (`TAKE_PICTURE`). Während des Rennens, bei Pause oder während des Countdowns strikt gesperrt. |

---

## 🎯 Chromecast und minimalistische Fernbedienungen (Universal D-Pad Leiste)

Minimalistische Fernbedienungen (wie die der **Chromecast mit Google TV**) besitzen keine separaten Wiedergabe-, Pause- oder Spultasten.

Um die volle Kontrolle auf jedem TV-Gerät zu gewährleisten:
1. Drücken Sie **Steuerkreuz nach unten (D-Pad Down)**, um den Fokus auf die untere Steuerleiste des Bildschirms zu legen.
2. Navigieren Sie mit **Links / Rechts** zwischen:
   * **Start / Rennunterbrechung**: Grüne Play-Taste zum Starten/Fortsetzen; gelbe Pause-Taste für Rennunterbrechung; rote Taste zum Abbrechen des Countdowns.
   * **Runden löschen**: Löscht den aktuellen Lauf im Stillstand.
   * **Foto aufnehmen**: Nimmt das Referenzbild der Sensoren im Stillstand auf.
3. Drücken Sie **Auswahl / Mitte (Center/Select)**, um die fokussierte Schaltfläche zu betätigen. Fokussierte Tasten sind durch einen türkisfarbenen Rahmen hervorgehoben.

---

## 🔒 Sicherheitsverriegelungen für den Rennablauf

Um versehentliche Fehleingaben auszuschließen:
* **Schutz im laufenden Rennen**: Die Funktionen "Löschen" und "Foto aufnehmen" sind während eines aktiven Laufs (`started == true`) komplett deaktiviert.
* **Schutz bei Rennunterbrechung**: Bei gelber Flagge bleiben Löschen und Fotoaufnahme vollständig gesperrt, damit beim Einsetzen von Fahrzeugen keine Rundendaten verloren gehen.
* **Countdown-Sperre**: Während des 5-Sekunden-Countdowns sind Löschen und Fotoaufnahme ebenfalls gesperrt.
