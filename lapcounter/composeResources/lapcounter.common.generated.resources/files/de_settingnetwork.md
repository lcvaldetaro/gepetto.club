# Netzwerk einrichten

## Die drei Rollen
Sie können mehr als ein Gerät in Ihrem lokalen Netzwerk verwenden. Jedes Gerät hat eine dieser drei Rollen:

* **Kamera**: Dieses Gerät ist über der Start-/Ziellinie der Strecke befestigt. Es erkennt die Autos in den Erkennungszonen. Es sendet die Renndaten an die anderen Geräte.
* **Rennleiter**: Ein zweites Telefon, Tablet oder ein Computer im selben Netzwerk. Der Rennleiter steuert damit das Rennen. Zum Beispiel startet und stoppt er Durchgänge und löst Track Calls aus.
* **Anzeigetafel**: Eine Anzeige für große Bildschirme und Smart-TVs. Die Anzeigetafel empfängt Live-Daten von der Kamera. Sie zeigt den Fahrern die Platzierungen, die Rundenzeiten, die besten Runden und die Durchgangsrotation.

### Mehrere Geräte einrichten

1. Verbinden Sie alle Geräte (Kamera, Rennleiter und Anzeigetafel) mit demselben WLAN-Router.
2. Öffnen Sie auf dem Kamera-Gerät die App. Öffnen Sie dann den Bildschirm **Kamera**.
3. Öffnen Sie auf dem Rennleiter-Gerät oder dem Anzeigetafel-Gerät die App. Öffnen Sie dann den Bildschirm **Rennleiter** oder **Anzeigetafel**. Das Gerät findet die Kamera und verbindet sich automatisch.
4. Ein Webbrowser kann die Kamera nicht automatisch finden. Geben Sie im Browser die IP-Adresse und den Port der Kamera ein. Der Kamerabildschirm zeigt diese Werte (zum Beispiel `192.168.1.50:8080`). Für eine manuelle Verbindung darf der Port der Kamera nicht 0 sein. Siehe „Verbindung in öffentlichen WLAN-Netzwerken“.
5. Wenn die anderen Bildschirme die Renndaten zeigen, befestigen Sie das Kameratelefon über der Strecke. Danach müssen Sie das Kameratelefon nicht mehr berühren, um das Rennen anzuhalten, zurückzusetzen oder einzurichten.

### Empfehlungen

* **Geschwindigkeit**: Für die kürzeste Verzögerung zwischen der Kamera und dem TV verwenden Sie ein 5-GHz-WLAN-Band. Sie können auch einen lokalen Router ohne Internetverbindung nur für den Slot-Car-Raum verwenden.
* **Ton**: Die App spricht Ansagen und Rundendaten. Wenn Sie mehrere Geräte verwenden, verbinden Sie das Rennleiter-Gerät oder den TV mit der Tonanlage des Raums. Dann hören alle Fahrer die Ansagen.

### Mehrere Strecken im selben WLAN-Netzwerk

Wenn mehrere Strecken im selben WLAN-Netzwerk sind, hat jede Strecke eigene Kamera, eigenen Rennleiter und eigenen TV.

Geben Sie jeder Strecke einen eigenen Dienstnamen. Stellen Sie ihn im Feld **Name** in den **Einstellungen** ein. So verbinden sich die Bildschirme von Strecke 1 nicht mit der Kamera von Strecke 2.

1. Öffnen Sie auf allen Geräten von Strecke 1 (Kamera 1, Rennleiter 1, TV 1) die **Einstellungen**. Stellen Sie das Feld **Name** auf `_track1._tcp` (oder `_rotestrecke._tcp`).
2. Öffnen Sie auf allen Geräten von Strecke 2 (Kamera 2, Rennleiter 2, TV 2) die **Einstellungen**. Stellen Sie das Feld **Name** auf `_track2._tcp` (oder `_blauestrecke._tcp`).
3. Stellen Sie in den **Einstellungen** für jede Strecke einen **Streckennamen** ein (zum Beispiel „Hauptoval“ oder „Bergstrecke“). Alle Anzeigetafeln zeigen diesen Namen. So sieht jeder, mit welcher Strecke sein Gerät verbunden ist.
4. Wenn Sie einen Webbrowser verwenden, geben Sie die IP-Adresse und den Port der Kamera dieser Strecke ein. Zum Beispiel `192.168.1.50:8080` für Strecke 1 und `192.168.1.51:8081` für Strecke 2.
