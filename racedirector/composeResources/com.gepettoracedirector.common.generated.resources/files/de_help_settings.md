# ⚙️ Systemeinstellungen (`Einstellungen`)

Der Bildschirm **Einstellungen** dient zur Anpassung von Design, Sprache, Netzwerkverbindungen und Datenbanksicherungen:

---

## 🎨 1. Anwendungsdesign (Theme)

Passen Sie das Erscheinungsbild der Benutzeroberfläche an:
* **🖥️ System-Design**: Passt sich automatisch den Hell-/Dunkel-Einstellungen Ihres Betriebssystems an.
* **☀️ Heller Modus**: Kontrastreiche helle Darstellung für Tageslicht und gut beleuchtete Räume.
* **🌙 Dunkler Modus**: Angenehmes dunkles Design für Rennstrecken-Displays, Rennleitung und Boxenräume.

---

## 🌐 2. Sprache & Lokalisierung

* **Sprachauswahl**: Ändern Sie die Sprache der Benutzeroberfläche jederzeit.
* **Unterstützte Sprachen**: Deutsch, Englisch, Spanisch (*Español*), Französisch (*Français*), Italienisch (*Italiano*) und Portugiesisch (*Português*).
* **System-Standard**: Wählen Sie *System*, um die Spracheinstellung des Betriebssystems zu übernehmen.

---

## 🖥️ 3. Server- & Netzwerkkonfiguration

Diese Einstellungen steuern die Kommunikation über Ihr lokales WLAN-Netzwerk. Race Director kann sowohl auf Desktop als auch auf Android als Server oder Client betrieben werden:
* **Auf Desktop**: Der lokale Server ist standardmäßig aktiviert.
* **Auf Android**: Der lokale Server ist **standardmäßig deaktiviert**, um Akku und Systemressourcen zu schonen. Bei Deaktivierung fungiert Android als schlanker Client. Um Rennen direkt auf Ihrem Android-Gerät zu hosten, schalten Sie einfach **Lokalen Server ausführen** auf **EIN**.

Die Bedeutung der Felder unterscheidet sich, je nachdem, ob der Server **EIN** oder **AUS** geschaltet ist:

### Wenn der Server EIN ist (Dieses Gerät ist der Haupt-Rennserver)
Nutzen Sie diesen Modus, wenn dieser Computer oder Ihr Android-Gerät das Rennen leitet, Zeiten erfasst und die Kamera anbindet:
* **Lokalen Server ausführen**: Auf **EIN** belassen.
* **Server-Port** (Standard: `8077`): Der Kommunikationskanal auf **diesem Gerät**, über den sich Zusatzgeräte verbinden.
* **WebSocket-Dienstname** (Standard: `racedirector`): Der Netzwerk-Name **dieses Geräts**. Wenn der **Gepetto Lap Counter** auf einem Fernseher läuft, kann sich dessen **Billboard**-Ansicht automatisch mit diesem Namen verbinden, ohne dass eine IP-Adresse eingegeben werden muss. Auch weitere Zuschauer-Bildschirme nutzen diesen Namen.
* **Lokale IP-Adresse**: Zeigt zur Information die IP-Adresse **dieses Geräts** im lokalen Netzwerk an (hellgrau dargestellt).

### Wenn der Server AUS ist (Dieses Gerät ist ein Client / Zusatzbildschirm)
Nutzen Sie diesen Modus, wenn dieser Computer oder Ihr Android-Gerät nur als zweiter Bildschirm mit einem anderen Haupt-Rennrechner im Netzwerk verbunden ist:
* **Lokalen Server ausführen**: Auf **AUS** stellen.
* **Server-Port**: Der Port des **entfernten Haupt-Rennservers** (Standard: `8077`).
* **WebSocket-Dienstname**: Der Dienstname des **entfernten Haupt-Rennservers** zur automatischen Erkennung (Standard: `racedirector`).
* **Server-IP-Adresse**: Die IP-Adresse des **entfernten Haupt-Rennservers**. Die Eingabe der IP ist nur erforderlich, falls die automatische Erkennung über den Namen im Netzwerk fehlschlägt.

---

## ⚠️ 4. Gefahrenbereich & Datenbankverwaltung

*(Nur für Administratoren / Admin Only)*

Verwalten Sie Renn-Daten, Backups und Systemdaten:
* **Datenbank exportieren (Export DB)**: Sichert die aktive Datenbank in einer einzigen `.zip`-Datei zur Datensicherung oder zum Übertragen auf einen anderen PC.
* **Datenbank importieren (Import DB)**: Stellt eine zuvor gesicherte `.zip`-Datenbankdatei unter einem frei wählbaren Namen wieder her.
* **Auf Werkseinstellungen zurücksetzen (Reset DB)**: Setzt die Datenbank auf die Standard-Strecken, Beispielfahrer, Teams und Rennformate zurück.

> **📱 Android — Dateien & Ordner:**
> Alle Dateien werden im **Downloads**-Ordner Ihres Geräts gespeichert und von dort gelesen. Es werden feste Dateinamen verwendet, sodass kein Dateiauswahl-Dialog erscheint:
> - **Export DB** speichert als: `racedirector_backup.zip` *(jeder Export überschreibt die vorherige Datei)*
> - **Import DB** sucht nach: `racedirector_backup.zip` im Downloads-Ordner
> - **Einstellungen exportieren** speichert als: `gepettoracedirector_settings.json` *(jeder Export überschreibt die vorherige Datei)*
> - **Einstellungen importieren** sucht nach: `gepettoracedirector_settings.json` im Downloads-Ordner
>
> Um eine Sicherung von einem anderen Gerät wiederherzustellen, kopieren Sie die `.zip`-Datei in Ihren Downloads-Ordner und benennen Sie sie in `racedirector_backup.zip` um, bevor Sie auf Importieren tippen.

