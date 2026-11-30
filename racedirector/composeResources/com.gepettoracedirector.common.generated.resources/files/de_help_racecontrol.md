# 🏁 Der Rennsteuerungs-Bildschirm

Der **Rennsteuerungs**-Bildschirm wird durch Auswahl von **Rennsteuerung** auf der **Startseite** (über das obere Menü auf dem Desktop oder die Navigationsleiste auf Mobilgeräten/Tablets) aufgerufen. Er ist die Zentrale, in der Sie teilnehmende Fahrer definieren, Rennregeln konfigurieren, die Strecke auswählen und Rennsitzungen starten.

---

## 📱 Adaptive Layouts auf verschiedenen Geräten

Race Director passt sein Layout dynamisch an Ihre Bildschirmgröße und Ausrichtung an:

* **Desktop & Breites Querformat (≥ 720dp)**:
  - Zeigt ein **2-Spalten-Nebeneinander-Layout**:
    - **Linke Spalte**: **Rennfahrer** (Fahrer-Pool und Roster-Steuerung).
    - **Rechte Spalte**: **Rennsitzungskonfigurator** (Meisterschaft, Renn-/Event-Format, Strecke, Demo-Modus und Initialisierung).
* **Mobiles Hochformat & Kompakt (< 720dp)**:
  - Zeigt ein intuitives **Reiter-Layout (Tabs)**:
    - Reiter **🏁 Rennsteuerung**: Datenbank, Meisterschaft, Rennformat, Strecke und Demo-Modus konfigurieren.
    - Reiter **👥 Rennfahrer (N)**: Fahrer suchen, hinzufügen, auf die Bank setzen und mischen. Enthält die Schnellnavigationstaste: **"Fertig, zum Renn-Setup 🏁"**.

---

## 👥 1. Rennfahrer (Fahrer-Pool)

Verwaltet das Fahrer-Roster für die anstehende Rennsitzung:
* **Ausgewählte Teilnehmer**: Fahrer, die aktiv am Rennen teilnehmen.
* **Verfügbare Fahrer**: Registrierte Fahrer in der Datenbank, die derzeit auf der Bank sitzen.

### Steuerelemente:
* **`+` Schaltfläche**: Fügt einen verfügbaren Fahrer zu den **Ausgewählten Teilnehmern** hinzu.
* **`−` Schaltfläche**: Entfernt einen Fahrer und setzt ihn zurück in den Pool der **Verfügbaren Fahrer**.
* **Alle hinzufügen**: Verschiebt alle registrierten Fahrer sofort in die Teilnehmerliste.
* **Alle entfernen**: Setzt alle Teilnehmer sofort zurück auf die Bank.
* **Zufällig**: Mischt die Reihenfolge der Teilnehmerliste zufällig. **Wichtig**: Laufpläne werden exakt in der Reihenfolge dieser Liste generiert. Mischen verhindert, dass dieselben Fahrer ständig in aufeinanderfolgenden Läufen antreten.
* **Suchleiste**: Schnelles Filtern nach Namen.

---

## ⚙️ 2. Rennsitzungskonfigurator

1. **Aktiver Datenbank-Umschalter** *(Nur Admin)*: Wechseln Sie direkt aus dem Setup-Panel zwischen Datenbankinstanzen.
2. **Meisterschaftsauswahl**: Verknüpfen Sie das Rennen mit einer Meisterschaft oder wählen Sie **Keine (Eigenständig)**.
3. **Renn- oder Event-Modus**:
   - **`Rennen`**: Einzelnes Rennformat ausführen.
   - **`Event`**: Mehretappiges Meisterschaftsturnier ausführen.
4. **Streckenauswahl**: Wählen Sie die Strecke. Zeigt ein Kamera-Symbol (📷), wenn optische Kameras konfiguriert sind.
5. **Demo-Modus aktivieren**: Simuliert Rundenzeiten programmgesteuert zum Offline-Testen.
6. **🏁 Rennsitzung initialisieren Schaltfläche**: Initialisiert die Sitzung auf dem Server und leitet zum Live-Dashboard weiter.
