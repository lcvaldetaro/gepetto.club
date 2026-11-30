# ⛽ Kraftstoff- & Boxenstopp-Simulation

Race Director simuliert Kraftstoffverbrauch und Boxenstopp-Betankung für Slotcar-Rennen.

---

## 1. Übersicht

Das Kraftstoffsimulationssystem bietet:
* **Rundenzeitbasierter Verbrauch**: Schnellere Runden verbrauchen mehr Kraftstoff; langsamere Runden weniger.
* **Kamerabasierte Boxenstopps**: Boxenstopps werden bei Zieldurchfahrt automatisch erkannt, wenn die Lap-Counter-Kamera aktiv ist.
* **Regeln bei leerem Tank**: Fahrzeuge ohne Kraftstoff erhalten die schwarze Flagge und Runden werden nicht mehr gewertet.
* **Kraftstoffübernahme zwischen Durchgängen**: Kraftstoff kann in den nächsten Durchgang mitgenommen oder vor jedem Durchgang zurückgesetzt werden.

---

## 2. Konfigurationseinstellungen

Die Kraftstoffsimulation wird unter **Setup -> Rennen** eingestellt:
1. Rennformat auswählen und auf **Bearbeiten** klicken (oder **Neues Rennformat erstellen**).
2. Den Reiter **"Wertung & Regeln"** öffnen.
3. Nach unten zur Karte **"Kraftstoff- & Boxenstopp-Simulation"** scrollen und den Schalter **Kraftstoffsimulation aktivieren** auf **EIN** stellen.

### Parameter

* **Tankkapazität (Einheiten)**: Gesamtes Fassungsvermögen des Kraftstofftanks. Standard: `100.0`.
* **Ref.-Rundenzeit (Sek.)**: Referenz-Rundendauer. Bei dieser Zeit wird genau der Referenzverbrauch verbrannt. Standard: `6.0` Sekunden.
* **Ref.-Rundenverbrauch (Einh.)**: Kraftstoffverbrauch während einer Runde mit der Referenzzeit. Standard: `4.0` Einheiten.
* **Boxen-Reservegrenze (Einheiten)**: Maximaler Kraftstoffstand, der einen Boxenstopp erlaubt. Liegt der Tank darüber, ist kein Betanken möglich. Standard: `25.0` Einheiten.
* **Min. Boxenstopp-Rundenzeit (Sek.)**: Minimale Rundenzeit zur Erfassung eines Boxenstopps. Kürzere Rundenzeiten gelten als normale Rennrunden. Standard: `10.0` Sekunden.
* **Max. Boxenstopp-Rundenzeit (Sek.)**: Rundenzeit, die den Tank zu 100 % füllt. Längere Zeiten gelten als Abflüge neben der Strecke ohne Betankung. Standard: `16.0` Sekunden.

---

## 3. Kraftstoffverbrauch pro Runde

Der Verbrauch auf jeder gültigen Runde richtet sich nach der Rundenzeit:
* Schnellere Runden erfordern mehr Vollgas und verbrauchen mehr Kraftstoff.
* Langsamere Runden verbrauchen weniger Kraftstoff.
* Das System setzt eine Untergrenze von 10 % des Referenzverbrauchs (0.1 × Ref.-Rundenverbrauch), sodass langsame Runden stets etwas Kraftstoff verbrauchen.
* Der Kraftstoffstand kann nicht unter Null fallen.

---

## 4. Boxenstopps und Betankung (Lap-Counter-Kamera)

Auf Strecken mit der Lap-Counter-Kamera werden Boxenstopps bei Zieldurchfahrt abgeleitet:

1. **Berechtigungsprüfung**: Der aktuelle Kraftstoffstand muss kleiner oder gleich der **Boxen-Reservegrenze** sein.
2. **Boxenfensterprüfung**: Die Rundenzeit muss im Zeitfenster zwischen **Min. Boxenstopp-Rundenzeit** und **Max. Boxenstopp-Rundenzeit** liegen.
3. **Fahrverbrauch**: Der reguläre Fahrverbrauch für die Runde wird abgezogen.
4. **Betankung**: Der Tank wird proportional zur im Boxenfenster verbrachten Zeit gefüllt:
   * Bei der **Min. Boxenstopp-Rundenzeit** wird kein Kraftstoff hinzugefügt.
   * Bei der **Max. Boxenstopp-Rundenzeit** wird der Tank vollständig auf 100 % der **Tankkapazität** gefüllt.
   * Zwischen Minimal- und Maximalzeit erfolgt die Betankung linear:
     `Nachgetankt = (Tankkapazität - Aktueller Kraftstoff) * (Rundenzeit - Min. Boxenzeit) / (Max. Boxenzeit - Min. Boxenzeit)`
5. **Abflugschutz**: Runden über der **Max. Boxenstopp-Rundenzeit** gelten als Abflüge oder Rennverzögerungen. Es wird kein Kraftstoff nachgetankt.

### Live-Kraftstoffanzeige während eines Boxenstopps

Die Lap-Counter-Kamera sieht die Boxengasse nicht. Das System berechnet die Betankung bei der Zieldurchfahrt. Während des Boxenstopps zeigen die Kraftstoffanzeigen den Kraftstoffstand an, den das Fahrzeug erhält, wenn es in diesem Moment die Ziellinie überquert:

* Die Anzeige startet, wenn die Zeit seit der letzten Zieldurchfahrt die **Min. Boxenstopp-Rundenzeit** erreicht und der Kraftstoffstand kleiner oder gleich der **Boxen-Reservegrenze** ist. Die Kraftstoffanzeige wird cyan und zeigt **PIT**.
* Bei der **Min. Boxenstopp-Rundenzeit** sinkt der Wert zuerst um den Fahrverbrauch für eine Runde. Danach steigt der Wert bis zur **Max. Boxenstopp-Rundenzeit** an. Zu diesem Zeitpunkt ist der Tank voll.
* Bei der Zieldurchfahrt übernimmt das Fahrzeug den angezeigten Wert.
* Überquert das Fahrzeug die Ziellinie nicht vor der **Max. Boxenstopp-Rundenzeit**, fügt das System keinen Kraftstoff hinzu. Die Anzeige zeigt wieder den Kraftstoffstand von vor dem Boxenstopp.
* Die Rundenzeit enthält die Fahrzeit von der Box bis zur Ziellinie. Verlassen Sie die Box daher, bevor die Anzeige 100 % zeigt.
* Ein Fahrzeug, das auf der Strecke stehen bleibt (zum Beispiel nach einem Abflug), zeigt ebenfalls **PIT**, wenn der Kraftstoffstand kleiner oder gleich der **Boxen-Reservegrenze** ist. Überquert dieses Fahrzeug die Ziellinie im Boxenfenster, erhält es Kraftstoff.
* Wenn Sie das Rennen während eines Boxenstopps pausieren, stoppt die Anzeige. Die Kamera misst die Rundenzeit weiter. Daher kann der Kraftstoffstand an der Ziellinie von der Anzeige abweichen.

---

## 5. Verhalten bei leerem Tank

Wenn der Kraftstoff eines Fahrzeugs Null erreicht:
* Die Spur erhält den Status **SCHWARZE FLAGGE** (BLACK).
* Nach der Standardregel `DO_NOT_COUNT_LAPS` werden nachfolgende Zieldurchfahrten abgelehnt und nicht mehr gewertet, bis das Fahrzeug nachtankt.

---

## 6. Telemetrie- und Benutzeroberflächenanzeigen

* **Aktives Rennen (`ActiveRaceView`)**:
  - Jede belegte Spurzeile zeigt eine Kraftstoffspalte oder ein Abzeichen mit Fortschrittsbalken und Kraftstoffprozent an.
  - Während eines Boxenstopps färbt sich die Anzeige cyan und zeigt **PIT**, während der Kraftstoffstand steigt. Dies gilt für sensorbasierte Boxenstopps, Demo-Boxenstopps und Boxenstopps mit der Lap-Counter-Kamera (siehe Abschnitt 4).
  - Die vertikale Rangliste zeigt für jeden Fahrer ein ⛽-Kraftstoffprozent-Abzeichen an.
* **Einzelspur-Ansicht (`ActiveLaneView`)**:
  - Eigene Kraftstoffkarte mit Fortschrittsbalken.
  - Anzeige des aktuellen Füllstands und Prozentwerts bezogen auf die Tankkapazität.
  - Farbcodierung: **Grün** (> 40 %), **Gelb** (15 %–40 %), **Rot** (≤ 15 %) und **Cyan** während eines Boxenstopps.
  - Während eines Boxenstopps zeigt die Kraftstoffkarte **PIT**, und der Kraftstoffstand steigt in Echtzeit an.
  - Schätzung der verbleibenden Runden basierend auf dem letzten Verbrauch.
* **Rangliste (`ActiveLeaderboardView`)**:
  - Große Fahrerkarten zeigen ein eigenes Messfeld mit Kraftstoffprozent an.
  - Kompakte Karten zeigen ein ⛽-Symbol mit Kraftstoffprozent.
