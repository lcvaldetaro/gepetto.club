# 🏎️ Strecken-Setup & Strecken-Editor (`Setup -> Strecken`)

Verwalten Sie physische Slotcar-Streckenkonfigurationen, visuelle Spurfarben und Hardware-Schnittstellen.

---

## 📱 Adaptives Layout
* **Desktop & Breites Querformat (≥ 720dp)**: Master-Detail-Ansicht mit Streckenliste links und detaillierter Spur- & Schnittstellenkonfiguration rechts.
* **Mobiles Hochformat & Kompakt (< 720dp)**: Scrollbare Streckenkarten. Tippen Sie auf eine Karte, um Details anzuzeigen oder den Editor zu öffnen.

---

## 🛠️ Strecken-Setup Steuerelemente
* **`+ Strecke hinzufügen`**: Neue Streckenkonfiguration anlegen.
* **`Strecke bearbeiten`**: Ausgewählte Strecke im Strecken-Editor öffnen.
* **`Strecke löschen`**: Ausgewählte Strecke dauerhaft aus der Datenbank entfernen.

---

## 🎨 Strecken-Editor Funktionen
* **Streckeneigenschaften**: Name, Streckenabschnitt-Auflösung (Standard: 100).
* **Spur-Designer**: `+ Spur hinzufügen` & `Entfernen` (konfiguriert 1 bis 8 physische Spuren), Reihenfolge (`▲` / `▼`), benutzerdefinierte Spur- & Textfarben, Spurlängen.
* **Standardwerte für Bruchteil-Schlussrunden**:
  - Legt Voreinstellungen für die Strecke fest (**Bruchteil-Schlussrunden**, **Automatische Berechnung**, **Zu-Ende-Fahren erlauben**).
  - Beim Speichern werden diese Werte über `UPDATE_TRACK` automatisch an verbundene **Gepetto Lap Counter** Kameras übertragen.
* **Kamera-Zeitmessung**:
  - **`+ Gepetto Kamera`**: Optische Hochgeschwindigkeits-Kameras mit WebSocket-Dienst für die verbundene **Gepetto Slot Car Lap Counter** Kamera konfigurieren.
* **Aktionsleiste**: `Strecke speichern`, `Als neu speichern (Kopie)`, `Rückgängig`, `Wiederholen`, `Abbrechen`.
