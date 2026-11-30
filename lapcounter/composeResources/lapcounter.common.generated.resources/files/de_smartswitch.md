# Leitfaden für intelligente Schalter (Smart Switch): Automatische Bahnstrom-Steuerung

Lap Counter kann sich direkt mit einem intelligenten Schalterrelais im lokalen WLAN verbinden, um die Stromversorgung Ihrer Autorennbahn automatisch zu steuern.

---

## ⚡ Hardware-Anforderungen

> **WICHTIG:** Der intelligente Schalter **muss ein Shelly-Schalter sein (1. Generation oder 4. Generation / Gen 1 oder Gen 4)**.

### Unterstützte Geräte:
* **Shelly 1. Generation (Gen 1)**: Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (Gen 1 Firmware).
* **Shelly 4. Generation (Gen 4 / Plus / Pro Serie)**: Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1 und Gen 4-kompatible Relais.
* Andere Smart-Plugs oder Drittanbieter-Geräte, die nicht die standardmäßige lokale Shelly Gen 1 / Gen 4 HTTP-REST-API implementieren, werden nicht unterstützt.

---

## 🏎️ So funktioniert die automatische Bahnstrom-Steuerung

Nach der Konfiguration steuert Lap Counter den Bahnstrom während des Rennens vollautomatisch:

1. **Rennstart (Countdown)**:
   * Wenn Sie auf die Flagge tippen, um einen Lauf zu starten, beginnt ein 5-Sekunden-Countdown mit Warntönen (5... 4... 3... 2... 1...).
   * Während des Countdowns bleibt der Bahnstrom **AUS**, um Frühstarts zu verhindern.
   * Bei 0 Sekunden (grünes Licht / hoher Ton) wird der Strom sofort **EINGESCHALTET** und die optische Rundenerfassung beginnt.

2. **Track Call (Pause / Gelbe Flagge)**:
   * Durch Antippen des **Ein/Aus-Symbols (Power)** auf dem Kamerabildschirm wird ein Track Call ausgelöst (z. B. wenn ein Fahrzeug abfliegt oder geborgen werden muss).
   * Der Bahnstrom wird sofort abgeschaltet (**AUS**), sodass alle Fahrzeuge unverzüglich stoppen.
   * Die Rundenerfassung pausiert und die Rennzeit friert ein, ohne dass Runden verloren gehen oder der Lauf vorzeitig beendet wird.

3. **Track Call fortsetzen**:
   * Ein erneutes Antippen des Power-Symbols startet einen 5-sekündigen Countdown zur Fortsetzung.
   * Bei 0 Sekunden wird der Bahnstrom wieder **EINGESCHALTET** und das Rennen nahtlos fortgesetzt.

4. **Lauf-Ende (Zielflagge)**:
   * Sobald ein Lauf beendet ist (alle Runden absolviert oder Zeit abgelaufen), wird der Bahnstrom sofort **ABGESCHALTET**.
   * Dies stoppt alle Fahrzeuge unmittelbar und verhindert Unfälle nach Zieldurchfahrt.

5. **Rennen zurücksetzen / löschen**:
   * Beim Zurücksetzen oder Löschen des Rennens wird sichergestellt, dass der Bahnstrom sicher abgeschaltet bleibt.

---

## 🔌 Installation & Einrichtung (über die Schalter-App)

### Schritt 1: Physische Verkabelung

> **WARNUNG:** TRENNEN SIE DIE STROMVERSORGUNG, BEVOR SIE DIE KABEL ANSCHLIESSEN. EINIGE SHELLY-RELAIS WERDEN MIT NETZSPANNUNG BETRIEBEN. NETZSPANNUNG KANN TÖDLICH SEIN. WENN SIE NICHT SICHER SIND, WIE SIE DAS RELAIS ANSCHLIESSEN, LASSEN SIE ES VON EINER ELEKTROFACHKRAFT ANSCHLIESSEN.

* Bei Relais mit potentialfreien Kontakten (wie Shelly 1 oder Shelly Plus 1) verbinden Sie die Klemmen **`I` (Eingang)** und **`O` (Ausgang)** in Reihe mit der positiven Gleichstromleitung zwischen Netzteil und Bahn bzw. Reglerboxen.
* Wenn Sie einen Shelly Plug verwenden, stecken Sie das Bahn-Netzteil / den Trafo einfach in den Zwischenstecker.

### Schritt 2: Schalter über die Hersteller-App installieren
* Laden Sie die offizielle Schalter-App herunter und öffnen Sie diese (z. B. die **Shelly Smart Control** App für iOS/Android).
* Folgen Sie den Anweisungen in der Schalter-App, um das neue Gerät hinzuzufügen und mit Ihrem lokalen 2,4-GHz-WLAN zu verbinden.

### Schritt 3: IP-Adresse in der Schalter-App ermitteln
* Sobald die Installation abgeschlossen ist, verwenden Sie die Schalter-App, um die zugewiesene IP-Adresse des Schalters zu ermitteln:
  1. Öffnen Sie das Gerät in der Shelly-App.
  2. Gehen Sie zu **Einstellungen (Settings)** -> **Geräteinformationen (Device Information)** / **Netzwerk (Network)** (oder WLAN-Einstellungen).
  3. Notieren Sie die **IP-Adresse** (z. B. `192.168.1.120`).
* **Tipp:** Wir empfehlen, im WLAN-Router oder in der App eine feste IP-Adresse (DHCP-Reservierung) zuzuweisen, damit sich die IP-Adresse nicht ändert.

---

## 📱 Konfiguration in Lap Counter

1. Öffnen Sie Lap Counter und rufen Sie den **Startbildschirm** auf.
2. Tippen Sie in der oberen Leiste auf das **Einstellungen-Symbol** (⚙️).
3. Gehen Sie in den Einstellungen zum Bereich **Intelligenter Schalter** und tippen Sie auf **Schalter konfigurieren**. Verwenden Sie das Feld **Schalter IP-Adresse**.
4. Geben Sie die in der Schalter-App ermittelte IP-Adresse ein (z. B. `192.168.1.120`).
5. Tippen Sie auf die Schaltfläche **Schalter testen**.
6. Die App kommuniziert direkt mit dem Schalter (`http://<ip>/shelly`):
   * **Online (Grün)**: Verbindung erfolgreich. Lap Counter zeigt die erkannte Geräte-ID an (z. B. `shellyplus1-a0a3b3`) und speichert die IP automatisch.
   * **Nicht erreichbar (Rot)**: Keine Verbindung möglich. Prüfen Sie, ob die IP-Adresse mit der Angabe in der Schalter-App übereinstimmt und sich beide Geräte im selben WLAN befinden.

---

## 🛠️ Fehlerbehebung & Tipps

* **Schalter wird als „Nicht erreichbar“ angezeigt**:
  * Prüfen Sie, ob sich `http://<ip>/shelly` im Browser des Lap-Counter-Geräts öffnen lässt.
  * Stellen Sie sicher, dass im WLAN-Router keine Client-Isolation (AP Isolation) aktiv ist.
  * Überprüfen Sie, ob der Router dem Gerät eine andere IP zugewiesen hat.
* **Modell-Generation prüfen**:
  * Vergewissern Sie sich, dass es sich um ein Shelly-Modell der **1. Generation (Gen 1)** oder **4. Generation (Gen 4)** handelt.
* **WLAN-Signalqualität**:
  * Sorgen Sie für eine zuverlässige WLAN-Abdeckung an der Rennbahn für sofortige Relais-Schaltzeiten.
