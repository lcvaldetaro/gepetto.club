# ⏱️ Aktives Rennen: Heat Live-Timing & Rangliste (Leaderboard)

Der Bildschirm **Aktives Rennen** ist die primäre Steuerzentrale mit **Heat Live-Timing** und der **Rangliste (Leaderboard)**:

---

## 📱 Heat Live-Timing Dashboard

* **Desktop & Breites Querformat (≥ 720dp)**:
  - **Linker Bereich (Erweitert)**: **Heat Live-Timing Tabelle** mit allen Spurdaten (Spurnummer, Farbcode, Fahrername/Fahrzeug, Runden, schnellste/letzte Runde, Gesamtzeit sowie Live-Kraftstoffanzeige und Prozentwert bei aktiver Kraftstoffsimulation). Tippen auf eine Zeile öffnet das **Einzelspur Live-Timing** (`ActiveLaneView`).
  - **Rechter Bereich (Skalierte Spalte)**:
    1. **Rennflaggen-Feld**: Animierte Rennflagge (`GREEN`, `YELLOW`, `RED`, `WHITE`, `FINISH`).
    2. **Durchgangszähler**: Zeigt den aktuellen Durchgangsfortschritt (`HEAT X OF Y`).
    3. **Vertikale Rangliste**: Kompakte Vorschau inklusive Kraftstoffprozent pro Fahrer bei aktiver Kraftstoffsimulation. Tippen öffnet die Vollbild-**Rangliste** (`ActiveLeaderboardView`).
    4. **Rekorde-Feld**: Allzeit-Bestzeit, Rekordpunktzahl, Renn-Bestzeit und Durchgangs-Bestzeit.
    5. **Vorschau nächster Durchgang**: Eingeteilte Fahrer und Spuren für den kommenden Durchgang.
* **Mobiles Hochformat & Kompakt (< 720dp)**:
  - **Kopfzeile**: Rennname, Statusbadge, 3-Punkte-Menü und Button **"Tippen für vollständige Rangliste ↗"**.
  - **Statuszeile**: Flaggen- und Durchgangsfeld nebeneinander.
  - **Aktionsleiste**: Rennleitungs-Schaltflächen.
  - **Scrollbare Heat Live-Timing Karten**: Spurkarten mit Zeitnahme-Messwerten sowie Kraftstoffanzeige und Prozentwert bei aktiver Kraftstoffsimulation.

---

## 🕹️ Aktionsleiste der Rennleitung

* **`📷 SNAP`** *(bei verbundener Gepetto-Kamera)*: Nimmt ein Referenzbild zur optischen Kalibrierung auf.
* **`🛑 STOP`** *(bei verbundener Gepetto-Kamera)*: Während einer Zu-Ende-Fahren-Phase beendet die **Stopp (Kamera)**-Taste den Durchgang sofort und weist nicht durchs Ziel gefahrenen Autos `0` Bruchteile zu. In anderen Zuständen beendet sie die optische Erkennung.
* **`▶️ Start` / `⏸️ Pause` / `▶️ Fortsetzen`**:
  - `Start`: Startet den Countdown für den aktuellen Durchgang.
  - `Pause`: Pausiert den Heat-Timer und setzt die gelbe Flagge, ohne den Kamerastream zu stoppen (sodass Nachlaufphasen auf der Kamera weiterlaufen).
  - `Fortsetzen`: Setzt einen pausierten Durchgang fort.
* **`⏩ Nächster Durchgang`**: Schließt den aktuellen Durchgang ab und wechselt zum nächsten.
* **`🔄 Durchgang wiederholen`**: Setzt Zeit und Runden des Durchgangs auf Null zurück.
* **`⏭️ Durchgang überspringen`**: Beendet den Durchgang ohne Wertung.
* **`⏳ Durchgang verschieben`**: Verschiebt den Durchgang an das Ende des Zeitplans.
* **`🏁 Rennen beenden`**: Beendet das gesamte Rennen und öffnet die Endergebnisse.

### Manueller Dialog für angebrochene Runden
Wenn `NoneManualSegments` aktiv ist, öffnet sich am Ende des Durchgangs automatisch ein Dialogfenster auf allen verbundenen Race Director Bildschirmen und der Kamera. Offizielle passen die Bruchteile (0..99) über `-10 / -1 / +1 / +10` Schritt-Tasten an. Die erste Eingabe von einem beliebigen Client oder der Kamera schließt den Vorgang ab.

---

## 🏆 Rangliste / Leaderboard (`ActiveLeaderboardView`)

* **Layouts**:
  - **Hochformat**: 1 Fahrer pro Zeile mit detaillierten Messwerten.
  - **Querformat**: 2 Fahrer pro Zeile im 2-Spalten-Kartenraster.
* **Ansichtsmodi**:
  - **Kompakte Ansicht**: Zeigt maximal viele Fahrer gleichzeitig.
  - **Karten-Ansicht**: Großzügige Fahrerkarten mit hohem Kontrast für Monitore.

---

## 🏎️ Einzelspur Live-Timing (`ActiveLaneView`)

Tippen auf eine **Spurkarte oder Zeile** öffnet die detaillierte **Einzelspur Live-Timing** Ansicht:
* **Fahrer-Dashboard**: Name, Team/Fahrzeug, Spurfarbe, Rang, Runden und Abstände.
* **Rundenzeiten**: Letzte Runde, Bestzeit, Durchschnitt und Gleichmäßigkeit.
* **Tankanzeige**: Live-Füllstand und Verbrauch bei aktiver Kraftstoffsimulation. Während eines Boxenstopps wird die Kraftstoffkarte cyan, zeigt **PIT** und der Kraftstoffstand steigt in Echtzeit an.
* **Rundentabelle & Sparkline**: Chronologische Rundentabelle mit Pace-Trendgraph.

> **📱 Android — Exportierte Dateien:**
> Alle exportierten Dateien werden direkt im **Downloads**-Ordner Ihres Geräts gespeichert:
> - CSV: `{Rennname}_export.csv`
> - Excel: `{Rennname}_export.xlsx`
> - Bericht: `{Rennname}_report.html`

