# Angebrochene Schlussrunden: Genaue Wertung für alle Fahrer

Beim traditionellen Slotcar-Rennsport endet ein Lauf sofort, wenn der Sieger die Ziellinie überquert oder die Laufzeit abläuft. In diesem Moment befinden sich alle anderen Fahrer meist mitten in ihrer Runde. Am Ende eines Laufs auf Zeit ist meist auch der Führende mitten in seiner Runde. Ohne angebrochene Runden erhalten sie für diese unvollendete Runde keine Wertung.

Die Funktion **Angebrochene Schlussrunden** löst dieses Problem, indem der unvollendete Teil der letzten Runde jedes berechtigten Autos als Prozentsatz (von 0% bis 99% in 1%-Schritten als Hundertstel-Runden) berechnet oder erfasst wird. Daraus ergeben sich effektive Gesamtrundenzahlen wie **9,58 Runden** oder **9,5 Runden**.

Berechtigt sind die Autos auf den aktiven Spuren:
* **Runden-Durchgang**: Alle Autos außer dem Sieger. Der Sieger hat alle Runden des Laufs beendet.
* **Zeit-Durchgang**: Alle Autos, auch der Führende.

---

## ⚙️ Einstellungen im Strecken-Setup

Sie können angebrochene Runden im **Strecken-Setup** einrichten. Drei hierarchisch abhängige Optionen stehen zur Verfügung:

1. **Angebrochene Schlussrunden** (Standard: **AUS**)
   * Der Hauptschalter für die Funktion.
   * Wenn **AUS**, wird wie bisher mit ganzen Runden gezählt. Die beiden nachfolgenden Optionen sind deaktiviert und ausgegraut.
   * Wenn **EIN**, werden angebrochene Runden für alle berechtigten Autos ausgewertet.

2. **Automatische Berechnung** (Standard: **AUS**)
   * *Nur aktivierbar, wenn Angebrochene Schlussrunden eingeschaltet ist.*
   * Wenn **EIN**, berechnet Lap Counter den Prozentsatz der angebrochenen Runde für jedes berechtigte Auto automatisch basierend auf der Auswahl von **Zieldurchfahrt erlauben**.
   * Wenn **AUS**, ist die Option „Zieldurchfahrt erlauben“ deaktiviert. Am Ende jedes Laufs erscheint ein **manueller Dialog**, in dem Rennleiter die Prozentsätze mit `-10 / -1 / +1 / +10` Schritt-Tasten (0% bis 99%) anhand der Position der Autos auf der Bahn vergeben können.

3. **Zieldurchfahrt erlauben** (Standard: **AUS**)
   * *Nur aktivierbar, wenn sowohl Angebrochene Schlussrunden als auch Automatische Berechnung eingeschaltet sind.*
   * Bestimmt die Art der automatischen Berechnung:
   * Wenn **AUS**, wird der Bahnstrom am Laufende sofort abgeschaltet. Der Bruchteil wird aus der verstrichenen Rennzeit auf dieser Runde geteilt durch die durchschnittliche Rundenzeit des Fahrers berechnet.
   * Wenn **EIN**, signalisiert die Zielflagge das Laufende, aber der Bahnstrom bleibt **AN**. Jedes berechtigte Auto darf seine letzte Runde beenden (genau eine Zählung). Bei einem Zeit-Durchgang gilt das auch für den Führenden. Der Bruchteil wird aus der Rennzeit bis zum Laufende geteilt durch die tatsächliche Rundenzeit berechnet. Diese letzte Zieldurchfahrt zählt nicht als volle Runde.

---

## 🧮 Automatische Berechnungsformeln

Wenn die Automatische Berechnung **EIN** ist, erfolgt die Berechnung basierend auf der Auswahl von **Zieldurchfahrt erlauben**:
* **`racingTime`**: Die Zeit, die das Auto in der unvollendeten Runde bis zum Laufende aktiv unterwegs war. Unterbrechungen durch Bahnstromabschaltungen (Track Calls) werden strikt herausgerechnet.
* **`avgLapTime`**: Die durchschnittliche Rundenzeit aller vollendeten Runden dieses Fahrers im aktuellen Lauf.
* **`lapTime`**: Die Gesamtzeit der letzten Runde, sobald das Auto während der Nachlaufphase die Ziellinie überquert.

Der Prozentsatz (**`pct`**) wird wie folgt berechnet (abgerundet auf volle 1% bzw. Hundertstel-Runden, 0..99):

### 1. Zieldurchfahrt erlauben ist AUS (Durchschnittsrunden-Methode)
```
Prozentsatz = (racingTime / avgLapTime) × 100%
```

* **Beispiel**: Ein Fahrer hat eine durchschnittliche Rundenzeit von 10,0 Sekunden und war bei Laufende 5,8 Sekunden auf seiner Schlussrunde unterwegs:
  * Verhältnis = 5,8 s / 10,0 s = 0,58
  * Prozentsatz = **58%** (0,58 Runden)
* Hatte der Fahrer zuvor 9 Runden vollendet, beträgt sein effektives Rundenergebnis **9,58 Runden**.

### 2. Zieldurchfahrt erlauben ist EIN (Tatsächliche Rundenzeit-Methode)
```
Prozentsatz = (racingTime / lapTime) × 100%
```

* **Beispiel**: Der Lauf endet, und der Bahnstrom bleibt an. Ein Auto war bei Laufende 5,8 Sekunden auf seiner letzten Runde unterwegs. Das Auto fährt weiter über die Ziellinie mit einer tatsächlichen Rundenzeit von 10,0 Sekunden:
  * Verhältnis = 5,8 s / 10,0 s = 0,58
  * Prozentsatz = **58%** (0,58 Runden)
* Jedes Auto wird in der Nachlaufphase nur einmal gewertet. Diese Zieldurchfahrt ergibt nur den Bruchteil. Sie zählt nicht als volle Runde, und die App addiert ihre Zeit nicht zur **Gesamtzeit** des Fahrers.
* Sobald alle berechtigten Autos das Ziel passiert haben (oder nach einem Sicherheits-Timeout), schaltet der Bahnstrom ab und die Ergebnisse werden fixiert.
* Das Sicherheits-Timeout beginnt am Laufende. Es entspricht der maximalen Rundenzeit der Bahn, beträgt aber mindestens 20 Sekunden.
* Um die Nachlaufphase vor dem Ende des Timeouts zu beenden, tippen Sie auf das **Netzschalter-Symbol**. Autos, die die Ziellinie nicht überquert haben, erhalten **0%**.

### Sicherheitsvorkehrungen
Wenn **Zieldurchfahrt erlauben** **AUS** ist:
* **Liegengebliebene oder abgeflogene Autos**: Wenn `racingTime` die konfigurierte maximale Rundenzeit erreicht oder überschreitet, oder das Verhältnis größer oder gleich 1,0 ist, wird der Bruchteil sicherheitshalber auf **0%** gesetzt.
* **Keine vollendete Runde**: Hat ein Fahrer noch keine einzige volle Runde beendet, beträgt der Bruchteil standardmäßig **0%**.

Wenn **Zieldurchfahrt erlauben** **EIN** ist:
* **Langsame letzte Runde**: Wenn `lapTime` länger als die maximale Rundenzeit der Bahn ist, beträgt der Bruchteil **0%**.
* **Keine Zieldurchfahrt nach dem Laufende**: Wenn das Auto die Ziellinie nicht vor dem Ende des Sicherheits-Timeouts überquert, beträgt der Bruchteil **0%**.
* **Keine Zieldurchfahrt während des Laufs**: Wenn das Auto die Ziellinie während des Laufs nie überquert hat, beträgt der Bruchteil **0%**, und die App wartet nicht auf dieses Auto. Eine volle Runde ist nicht nötig. Eine Zieldurchfahrt während des Laufs genügt.

---

## 📝 Manueller Eingabemodus (Automatische Berechnung AUS)

Wenn die Automatische Berechnung **AUS** ist, erfassen die Rennkommissare die Fahrzeugpositionen manuell:

1. **Sofortige Stromabschaltung**: Der Bahnstrom schaltet bei Laufende sofort ab.
2. **Dialog für angebrochene Runden**: Auf den Kamera- und Rennleiter-Bildschirmen öffnet sich ein Dialogfenster mit den Spuren aller berechtigten Autos, Fahrernamen, Spurfarben und vollendeten Runden. Bei einem Zeit-Durchgang zeigt es alle aktiven Spuren.
3. **Schritt-Tasten anpassen**: Offizielle passen den Prozentsatz (**0% bis 99%**) mithilfe von `-10 / -1 / +1 / +10` Tasten an.
4. **Sicherheitsbestätigung**: Beim Antippen von „Überspringen“ oder Schließen des Fensters erscheint eine Sicherheitsabfrage:
   > *„Wirklich keine angebrochenen Schlussrunden für die Spuren hinzufügen, die nicht gewonnen haben?“*

   Bei einem Zeit-Durchgang lautet die Abfrage:
   > *„Wirklich keine angebrochenen Schlussrunden hinzufügen?“*

   Dadurch wird ein versehentliches Verwerfen von Rennergebnissen verhindert.

---

## 🏆 Anzeige von Ergebnissen & Wertung

* **Effektive Runden**: Angebrochene Runden werden dezimal dargestellt: z. B. **9.58** (für 9 Runden + 58%), **9.5** (für 9 Runden + 50%) oder **9** (wenn der Bruchteil 0% beträgt).
* **Laufergebnis**: Die App sortiert die Fahrer nach ihren effektiven Runden im Lauf, auf die Hundertstel-Runde genau (0,01 Runden). Bei gleichen effektiven Runden liegt der Fahrer vorne, der diese Zahl voller Runden zuerst erreicht hat.
* **Gesamtwertung**: Für jeden Fahrer addiert die App die effektiven Runden aller Läufe. Der Fahrer mit der höchsten Summe ist Erster. Die Platzierungen in den Läufen ergeben keine Punkte. Nur die Runden zählen. Der Bildschirm **Rennergebnisse** und die **Anzeigetafel** zeigen die Gesamtwertung.
* **Gleichstand in der Gesamtwertung**: Haben zwei Fahrer dieselbe Summe, auf die Hundertstel-Runde genau, liegt der Fahrer mit der niedrigeren **Gesamtzeit** vorne.
* **Gesamtzeit**: Die Summe der Rundenzeiten aller vollen Runden, die die App für den Fahrer in allen Läufen gezählt hat. In jedem Lauf beginnt die Zeit, wenn das Auto die Linie zum ersten Mal überquert, nicht beim Startsignal. Die angebrochene letzte Runde ist nicht enthalten.
* **Angebrochene Schlussrunden AUS**: Diese Regeln gelten auch dann. Die Rundensummen enthalten dann nur volle Runden.

---

## 🔗 Integration mit Race Director

Wenn **Race Director** verbunden ist:
* Race Director synchronisiert die Optionen für angebrochene Runden beim Rennstart automatisch.
* Die Kamera behält diese Einstellungen nach der Trennung bei.
* Wenn Race Director das Rennen steuert, sendet Race Director die Laufergebnisse an den Lap Counter. Der Bildschirm **Rennergebnisse** und die **Anzeigetafel** berechnen daraus die Wertung nach den Regeln in dieser Anleitung.
* Die **Race Director**-Anzeigetafel zeigt die Wertung, die Race Director berechnet. Wenn Race Director andere Wertungsregeln verwendet, können die beiden Wertungen verschieden sein.
