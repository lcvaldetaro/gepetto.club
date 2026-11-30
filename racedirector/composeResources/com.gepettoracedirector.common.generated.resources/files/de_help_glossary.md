# 📖 Glossar & Begriffserklärungen

Erklärung der wichtigsten Begriffe und Hierarchien in **Gepetto Race Director**:

---

## ⏱️ Heat (Durchgang)
Ein **Heat** ist ein einzelner zeitlicher oder rundenbasierter Rennabschnitt.
* **Ablauf**: Eine Gruppe von Fahrern (einer pro Spur) fährt gleichzeitig auf der Strecke über eine festgelegte Rundenanzahl oder Zeit.
* **Rotation**: Nach Ende eines Durchgangs wechseln die Fahrer die Spuren oder werden durch aussetzende Fahrer ersetzt.

---

## 🏁 Rennen
Ein **Rennen** ist eine Gesamtwettbewerbssitzung, die nach einem bestimmten Regelwerk durchgeführt wird.
* **Zusammensetzung**: Ein Rennen besteht aus mehreren **Heats (Durchgängen)**.
* **Wertung**: Die App summiert Runden und Zeiten aller Durchgänge auf, um das Endergebnis zu ermitteln.

---

## 🏆 Event
Ein **Event** ist eine Veranstaltung, die **mehrere Rennen** nacheinander zusammenfasst (z. B. *Qualifikation* ➔ *Sprintrennen* ➔ *Hauptrennen*).

---

## 📅 Meisterschaft
Eine **Meisterschaft** ist eine langfristige Liga-Meisterschaft, die Fahrerpunkte über mehrere Renntage hinweg verfolgt (inklusive Streichergebnissen).

---

## 🏎️ Spur & Strecke
* **Spur (Lane)**: Eine physische Nut/Spur auf der Bahn mit einer Nummer (1–8) und einer Farbmarkierung.
* **Strecke (Track)**: Die Konfiguration der physischen Bahn (Spurenanzahl und Sektoreinteilung).

---

## 👥 Fahrer & Team
* **Fahrer**: Ein einzelnes Fahrerprofil (Name).
* **Team**: Zusammenschluss mehrerer Fahrer für Team- oder Staffelrennen.

---

## 🔄 Rotationsstil (Heat Rotation Style)
Die Regel, nach der Fahrer über die Durchgänge hinweg die Spuren wechseln (z. B. *Round Robin*, *European Round Robin*).

---

## 🎮 Demo-Modus
Ein Simulationsmodus, in dem der Server automatisch simulierte Rundendurchfahrten generiert.

---

## 🏁 Bruchteil-Schlussrunden & Zu-Ende-Fahren (Allow Finish)
* **Bruchteil-Schlussrunden**: Wertung unvollständiger Runden bei Heat-Ende in Hundertstel-Runden (0..99).
* **Automatische Berechnung**: Berechnet Rundenbruchteile automatisch anhand von Zeitdaten (EIN) oder öffnet einen manuellen Dialog zur Eingabe der Positionen (AUS).
* **Zu-Ende-Fahren erlauben**: Lässt den Bahnstrom aktiv, bis Fahrzeuge ihre laufende Runde beenden (EIN), oder schaltet den Strom sofort ab (AUS).
