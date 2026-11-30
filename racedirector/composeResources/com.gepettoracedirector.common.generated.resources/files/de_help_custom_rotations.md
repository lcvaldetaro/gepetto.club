# 🔄 Benutzerdefinierte Rotationen & Bahnsequenzen (`Setup -> Benutzerdefinierte Rotationen`)

Race Director bietet ein flexibles Verwaltungssystem für benutzerdefinierte Rotationen, mit dem Vereine, Verbände und Rennfahrer eigene Rennpläne, Bahnsequenzen und Tabellen für Teilnehmerzahlen für Bahnen mit 1 bis 8 Spuren konfigurieren können.

Zugriff über die Menüleiste unter **Setup -> Benutzerdefinierte Rotationen** (direkt nach *Rennen*) oder über das **Verwaltungszentrum**.

---

## 1. Unterscheidung der zwei benutzerdefinierten Rotationstypen

Beim Erstellen oder Verwalten von Rotationen stehen zwei unterschiedliche Typen zur Verfügung:

| Typ | Abzeichen | Beschreibung | Verwendet in Rennrotation |
|---|---|---|---|
| **Matrix-Tabelle** | `[ Matrix Table ]` | Eine Nachschlagetabelle für verschiedene Teilnehmerzahlen mit genauen Zuordnungen pro Lauf (z. B. USRA-Pläne). | **Benutzerdefinierte Matrix (Teilnehmertabelle)** |
| **Sequenz** | `[ Sequence ]` | Eine geordnete Abfolge physischer Bahnen (z. B. 1 → 3 → 2 → 4) mit Pausenläufen. | **Benutzerdefinierte Sequenz (Round Robin)** |

---

## 2. Benutzerdefinierte Sequenzen (`CustomRoundRobin`)

Das Format **Benutzerdefinierte Sequenz** legt die exakte Bahnreihenfolge fest, die Fahrer von Lauf zu Lauf durchlaufen.

### Funktionsweise
* Jeder Schritt gibt die physische Bahnnummer an (1 bis 8, z. B. `1, 3, 2, 4`).
* Alle Fahrer durchlaufen zyklisch die gleiche Sequenz.
* Am Ende der Sequenz beginnt der Fahrer wieder bei Schritt 1.

### Pausenläufe (Bahn 0)
* Das Einfügen eines `Pausenlaufs` (`0`) pausiert den Fahrer für einen Lauf (für Wartung, Streckenpostendienst oder Erholung).
* Beispiel: `[1, 2, Pause, 3, 4, Pause]`.

### Sequenz-Editor & Ersteller
* Verfügbar als eigenständiger Editor unter **Benutzerdefinierte Rotationen** und direkt im **Rennen-Setup**.
* Bahnen hinzufügen mit `+ Bahn`, Pausen mit `+ Pause`.
* Schritte neu ordnen mit `◀` und `▶`, entfernen mit `✕`.

---

## 3. Benutzerdefinierte Matrix-Tabellen (`Custom`)

Das Format **Matrix-Tabelle** bietet vollständige Kontrolle über Rennpläne mit fest definierten Fahrerzuordnungen pro Teilnehmerzahl (z. B. USRA-Regelwerke).

### Teilnehmermatrizen
* Enthält Registerkarten für verschiedene Fahreranzahlen (z. B. 4, 5, 6 und 8 Fahrer).
* Zeilen stellen Läufe dar, Spalten die physischen Bahnen.
* Jeder Lauf kann über `(✕)` gelöscht werden (mindestens 1 Lauf).

### Echtzeit-Fairness-Analyse
* Automatische Prüfung: **Ausgewogen** (gleiche Lauf- und Bahnverteilung) oder **Unausgewogen**.

### Basis-Generatoren
* Standard- und Europa-Round-Robin-Generatoren zur schnellen Erstellung fairer Tabellen.

---

## 4. Verwaltung & Vorlagen
* **Neu erstellen**: Auswahldialog zwischen Matrix-Tabelle und Sequenz.
* **Filterung**: Nach Typ (`Alle Typen`, `Matrix-Tabellen`, `Sequenzen`) und Bahnen (`4`, `6`, `8 Bahnen`).
* **Werksvorlagen**: Standardvorlagen sind schreibgeschützt (`[ Standard ]`). Änderungen werden automatisch als Kopie gespeichert. Beim Upgrade älterer Versionen werden Vorlagen automatisch nachgetragen.
