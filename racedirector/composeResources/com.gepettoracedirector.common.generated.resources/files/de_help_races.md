# 🏁 Rennen-Setup (`Setup -> Rennen`)

Der Bildschirm **Rennen-Setup** definiert wiederverwendbare Rennregeln, Wertungssysteme, Timing-Parameter und Heat-Rotationsvorlagen. Beim Erstellen oder Bearbeiten eines Rennformats (+ Format hinzufügen) sind die Einstellungen in drei Registerkarten unterteilt: **Allgemein**, **Zeit & Runden** und **Wertung & Regeln**.

---

## 1. Allgemeine Einstellungen (`Reiter 1`)

* **Formatname**: Aussagekräftiger Name für die Rennvorlage (z. B. *"Club GT3 20 Runden"*, *"3-Minuten-Zeitqualifying"*).
* **Zielstrecke**: Wählt die mit diesem Format verknüpfte Strecke aus und legt die physische Spuranzahl (1 bis 8 Spuren) sowie Streckenmerkmale fest.
* **Trainingslauf**: Wenn aktiviert, läuft das Rennen als offenes, unbewertetes Training und vergibt keine Punkte für Meisterschaftswertungen.

### Heat-Rotationsstile
Heat-Rotationen bestimmen, wie die teilnehmenden Fahrer auf die Durchgänge (Heats) verteilt und den physischen Spuren der Strecke zugewiesen werden. Race Director unterstützt **9 Rotationsmechanismen**:

1. **Round Robin (`RoundRobin`)**:
   * **Funktionsweise**: Das faire Standard-Rotationsformat. Jeder Fahrer durchläuft der Reihe nach jede Spur der Strecke (1 → 2 → 3 → ... bis zu 8 Spuren).
   * **Aussetzrunden**: Wenn mehr Fahrer als Spuren vorhanden sind, setzen die Fahrer abwechselnd in einer ausgewogenen zyklischen Reihenfolge aus.
   * **Ideal für**: Vereinsrennen und offizielle Meisterschaften, bei denen jeder Fahrer auf jeder Spur antreten muss.

2. **Friendly Round Robin (`FriendlyRoundRobin`)**:
   * **Funktionsweise**: Ein geselliges Round-Robin-Format für Rennen mit mehr Fahrern als Spuren. Die Reihenfolge der aussetzenden Fahrer wird umgekehrt, um aufeinanderfolgende Pausen zu verhindern und abwechslungsreiche Gegnerpaarungen zu gewährleisten.
   * **Ideal für**: Freizeitrechnen, Clubabende und Rennen mit Fahrern unterschiedlicher Erfahrungsstufen.

3. **European Round Robin (`EuropeanRoundRobin`)**:
   * **Funktionsweise**: Versetzte Rotation nach europäischen Slot-Car-Clubregeln. Fahrer wechseln zwischen ungeraden Spuren in aufsteigender Reihenfolge und geraden Spuren in absteigender Reihenfolge (z. B. 1 → 3 → 4 → 2 bei 4 Spuren; 1 → 3 → 5 → 6 → 4 → 2 bei 6 Spuren).
   * **Ideal für**: Sanftere Übergänge zwischen Innen-, Außen- und Mittelspuren.

4. **Single Heat (`SingleHeat`)**:
   * **Funktionsweise**: Einzeldurchgangs-Format (Sprint/Shootout). Die Fahrer werden gleichmäßig auf die minimale Anzahl von Heats aufgeteilt, und jeder Fahrer fährt in **genau einem** Heat.
   * **Ideal für**: Kurze Sprints, Vorläufe, K.-o.-Finals und Einzelausscheidungen.

5. **Single Heat Solo (`SingleHeatSolo`)**:
   * **Funktionsweise**: Einzel-Zeitfahren oder Qualifying. Für jeden Fahrer wird genau ein Heat auf einer bestimmten Spur (**Solo Lane Index**) erstellt. Alle anderen Spuren bleiben frei.
   * **Ideal für**: Qualifying auf einer Spur, Höchstgeschwindigkeitsläufe und Fahrzeugabstimmungen.

6. **Single Heat Solo - All Lanes (`SingleHeatSoloAllLanes`)**:
   * **Funktionsweise**: Solo-Trainingslauf, bei dem der Fahrer **allen Spuren gleichzeitig** zugewiesen ist. Runden werden auf jedem überfahrenen Spursensor erfasst.
   * **Ideal für**: Freies Training, Sensorkalibrierung und Streckentests.

7. **Single Heat Solo - All Lanes Accumulate (`SingleHeatSoloAllLanesAccumulate`)**:
   * **Funktionsweise**: Wie *Single Heat Solo - All Lanes*, jedoch werden Runden und Punkte über mehrere Durchgänge hinweg kumulativ gewertet.
   * **Ideal für**: Mehrteilige Solo-Langstreckenprüfungen und kumulatives Zeitfahren.

8. **Benutzerdefinierte Sequenz (Round Robin) (`CustomRoundRobin`)**:
   * **Funktionsweise**: Zyklische Rotation entlang einer festgelegten physischen Bahnreihenfolge (z. B. 1 → 3 → 2 → 4) mit Unterstützung für geplante Pausenläufe (`0`) für Streckenpostendienste.
   * **Editor**: Interaktiver Sequenz-Ersteller zum Hinzufügen, Verschieben und Testen von Bahnreihenfolgen sowie zum Speichern/Laden von Vorlagen.
   * **Ideal für**: Spezielle Bahnübergänge oder feste Streckenposten-Einteilungen.

9. **Benutzerdefinierte Matrix (Teilnehmertabelle) (`Custom`)**:
   * **Funktionsweise**: Verwendet feste Nachschlagetabellen (z. B. USRA, ISRA oder Clubtabellen) mit exakten Heat- und Spurzuordnungen pro Teilnehmerzahl.
   * **Editor**: Auswahl aus Vorlagen passend zur Spuranzahl mit Verknüpfung zum Matrix-Editor unter Benutzerdefinierte Rotationen.
   * **Ideal für**: Offizielle Meisterschaften und sanktionierte Verbandsrennen mit strengen Startaufstellungsrastern.

---

## 2. Zeit & Runden (`Reiter 2`)

Konfiguriert, wie Heats enden, wie die Bahnstromabschaltung geregelt wird und wie Heat-Ranglisten berechnet werden.

### Heat-Endemethode
* 🏁 **Rundenbasiert (`Lap`)**: Der Heat endet, wenn ein Fahrer die angegebene Rundenanzahl vollendet.
* ⏱ **Zeitbasiert (`Timed`)**: Der Heat läuft über eine feste Countdown-Dauer in Sekunden.

### Endwert (Runden / Dauer)
* **Rundenanzahl** (Rundenbasiert): Erforderliche Rundenzahl zum Beenden des Heats (z. B. `15` Runden).
* **Renndauer** (Zeitbasiert): Gesamte Renndauer in Sekunden (z. B. `180` Sekunden = 3 Minuten). Der Editor zeigt die formatierte Dauer in Minuten und Sekunden in Echtzeit an.

### Bruchteil-Schlussrunden (Fractional Last Laps)
Bestimmt, wie unvollständige Runden gewertet werden und ob nachfolgende Fahrer ihre laufende Runde beenden dürfen. Verwendet das einheitliche 3-Schalter-System von Lap Counter:

* **Bruchteil-Schlussrunden** (Schalter):
  - **AUS**: Bruchteil-Runden sind deaktiviert. Es zählen nur vollständige Runden vor dem Zielschluss. Der Bahnstrom schaltet sofort auf allen Spuren ab.
  - **EIN**: Unvollständige Runden werden als Dezimalbruchteile (0..99 Hundertstel) gewertet.
* **Automatische Berechnung** (Schalter, sichtbar wenn Bruchteil-Schlussrunden EIN ist):
  - **AUS (Manuelle Eingabe)**: Der Bahnstrom schaltet bei Heat-Ende sofort ab. Ein manueller Dialog mit `-10 / -1 / +1 / +10` Schritt-Tasten (0..99) öffnet sich auf allen Race Director- und Lap Counter-Bildschirmen zur manuellen Eingabe der Fahrzeugpositionen.
  - **EIN (Automatisch)**: Das System berechnet Bruchteile automatisch aus den Zeitdaten.
* **Zu-Ende-Fahren erlauben (Allow Finish)** (Schalter, sichtbar wenn Automatische Berechnung EIN ist):
  - **AUS (Sofortstopp)**: Der Bahnstrom schaltet sofort ab. Bruchteile werden automatisch anhand der Durchschnittszeiten berechnet.
  - **EIN (Laufende Runde beenden)**: Der Strom bleibt aktiv, bis jedes Fahrzeug die Ziellinie einmal überquert. Die Dauer der letzten Runde bestimmt den genauen Bruchteil; danach schaltet die Spur ab.

### Heat-Rangliste & Tiebreaker
* **Heat-Wertungsmethode**: Bestimmt die Rangfolge der Fahrer innerhalb eines Heats:
  * `LAP_COUNT`: Nach absolvierten Runden (höchste zuerst).
  * `FASTEST_LAP`: Nach der schnellsten Einzelrundenzeit im Heat (niedrigste zuerst).
  * `TOTAL_TIME`: Nach gesamter verstrichener Rennzeit.
* **Heat-Tiebreaker**: Entscheidend bei Gleichstand nach der Hauptwertung:
  * `FASTEST_LAP_TIME`: Die schnellere Einzelrunde entscheidet.
  * `MEDIAN_LAP_TIME`: Die Median-Rundenzeit entscheidet (resistent gegen Unfall-Ausreißer).
  * `AVERAGE_LAP_TIME`: Die Durchschnittsrundenzeit über den Heat entscheidet.

---

## 3. Wertung & Regeln (`Reiter 3`)

Konfiguriert die Gesamtwertung des Rennens, Streichergebnisse und Hardware-Timingregeln.

### Gesamtwertung
* **Gesamtwertungsmethode**: Bestimmt, wie die Heat-Ergebnisse aller Fahrer zum Rennergebnis zusammengeführt werden:
  * `LAP_COUNT`: Gesamtsumme der gefahrenen Runden über alle Heats.
  * `FASTEST_LAP`: Schnellste Einzelrunde über alle Heats hinweg.
  * `TOTAL_TIME`: Kumulierte Gesamtfahrzeit.
  * `AVERAGE_LAP`: Durchschnittliche Rundenzeit über alle gewerteten Heats.
* **Gesamt-Tiebreaker**: Entscheidungsregel bei Gleichstand in der Gesamtwertung (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME` oder `AVERAGE_LAP_TIME`).
* **Streichergebnisse (Dropped Heats)**: Anzahl der schlechtesten Heats, die für jeden Fahrer bei der Gesamtwertung gestrichen werden (z. B. `1` schlechtester Durchgang gestrichen).

### Timing- & Countdown-Regeln (Sekunden)
* **Minimale Rundenzeit (s)**: Entprellfilter für Sensoren (z. B. `2,0` s). Jeder Impuls, der schneller als dieser Schwellenwert registriert wird, wird als Störsignal oder Reflexion verworfen.
* **Startzeit (s)**: Countdown-Dauer in Sekunden vom Klick auf Start bis zur Freigabe des Rennens mit der grünen Flagge (z. B. `5,0` s).
* **Start-Zufallszeit (s)**: Maximaler Zufallsaufschlag auf den Start-Countdown (z. B. `2,0` s), um Frühstarts zu verhindern.
* **Neustartzeit (s)**: Countdown-Dauer bei der Wiederaufnahme des Rennens nach einer Unterbrechung (z. B. `3,0` s).
* **Neustart-Zufallszeit (s)**: Zufallsaufschlag auf den Neustart-Countdown.
* **Automatischer Wechsel (Auto Advance) (s)**: Pausenzeit zwischen den Heats. Bei Werten größer als `0` wechselt das System automatisch zum nächsten Heat und startet den Countdown, sobald die Pause abgelaufen ist.

### Kraftstoff- und Boxenstopp-Simulation
Simuliert Kraftstoffverbrauch und Boxenstopps für analoge Slotcars.
* **Kraftstoffsimulation aktivieren**: Schaltet die Kraftstoffsimulation für das Rennen ein oder aus.
* **Tankkapazität (Einheiten)**: Maximale Kraftstoffeinheiten, die das Fahrzeug aufnehmen kann (Standard: `100.0`).
* **Ref.-Rundenzeit (Sek.)**: Referenz-Rundendauer, bei der genau der Referenzverbrauch anfällt (Standard: `6.0`).
* **Ref.-Rundenverbrauch (Einh.)**: Kraftstoffverbrauch bei einer Referenz-Rundenzeit (Standard: `4.0`). Schnellere Runden verbrauchen mehr Kraftstoff.
* **Boxen-Reservegrenze (Einheiten)**: Maximaler Kraftstoffstand, der einen Boxenstopp erlaubt (Standard: `25.0`). Liegt der Stand darüber, ist kein Boxenstopp möglich.
* **Min. Boxenstopp-Rundenzeit (Sek.)**: Minimale Rundendauer zur Erfassung eines Boxenstopps (Standard: `10.0`).
* **Max. Boxenstopp-Rundenzeit (Sek.)**: Rundendauer für eine vollständige Betankung auf 100 % (Standard: `16.0`). Längere Zeiten gelten als Abflüge ohne Betankung.
* **Kamera-Erkennung**: Bei Verwendung der Lap-Counter-Kamera werden Boxenstopps automatisch anhand der Rundenzeiten im Boxenfenster erkannt. Während des Boxenstopps zeigen die Kraftstoffanzeigen die Betankung in Echtzeit an. Siehe den Leitfaden **Kraftstoff & Boxenstopps**.

