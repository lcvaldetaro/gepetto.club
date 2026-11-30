# Renn-Setup-Anweisungen bei Verwendung mehrerer Geräte

Befolgen Sie diese Schritte, um ein erfolgreiches Slotcar-Rennen mit dem Gepetto Slot Car Rundenzähler durchzuführen. Es wird ein Gerät für die Kamera und ein weiteres für den Rennleiter geben. Optional kann jeder Fahrer sein eigenes Gerät verwenden, um das Fahrer-Modul auszuführen.

### 1. Fahrer registrieren
Dies muss nur einmal gemacht werden und ist optional.

#### 1.1 Verwendung eines Telefons als Kamera
Tippen Sie auf dem Telefon, das für die Kamera verwendet wird, auf das Symbol **Fahrer** und fügen Sie alle Fahrer hinzu, die an Ihren Rennveranstaltungen teilnehmen könnten.

#### 1.2 Verwendung einer an einen Computer angeschlossenen Webcam
Klicken Sie auf dem Computer, an den die Webcam angeschlossen ist, auf das Symbol **Fahrer** und fügen Sie alle Fahrer hinzu, die an Ihren Rennveranstaltungen teilnehmen könnten.

#### 1.3 Verwendung eines Computers zur Ferneingabe der Fahrernamen auf dem Kameragerät
Es kann eine Herausforderung sein, Namen auf einem kleinen Telefon einzugeben. Befolgen Sie daher diese Schritte:
*   Tippen Sie auf dem Telefon, das als Kamera verwendet wird, auf das Symbol **Kamera**, um die Kamera zu öffnen.
*   Klicken Sie auf dem Computer auf das Symbol **Fahrer**. Wenn der Fahrer-Bildschirm angezeigt wird, warten Sie, bis die Meldung unten anzeigt, dass der Computer mit der Kamera verbunden ist.
*   Geben Sie die Namen ein, und sie werden auf dem Telefon gespeichert, das als Kamera verwendet wird.

### 2. Die Strecke konfigurieren
Tippen Sie auf demselben Gerät auf das Symbol **Strecke**, um:
*   Den Durchgangstyp festzulegen (**Training**, **Zeit-Durchgang** oder **Runden-Durchgang**).
*   Die **Anzahl der Runden** oder die **Durchgangsdauer** zu definieren.
*   Die **Farben** für jede Spur festzulegen.
*   Die **minimale Rundenzeit** und die **maximale Rundenzeit** zu konfigurieren, um eine genaue Erkennung zu gewährleisten und Fehlalarme zu vermeiden.
*   Konfigurieren Sie die **Zeitwarnung (Sekunden)** (Sekunden vor Heat-Ende) für zeitgesteuerte Heats (oder 0 zum Deaktivieren).
*   Aktivieren Sie **Angebrochene Schlussrunden**, um die angebrochene letzte Runde am Ende eines Durchgangs zu werten; schalten Sie die **Automatische Berechnung** ein, um sie aus den Rundenzeiten zu berechnen (aus: manuelle Eingabe), und aktivieren Sie zusätzlich **Zieldurchfahrt erlauben**, um den Strom eingeschaltet zu lassen, bis jedes Auto die Linie noch einmal überquert oder ein Sicherheits-Timeout abläuft. Bei einem **Runden-Durchgang** wartet die App nicht auf den Sieger.

### 3. Das Rennen einrichten
Tippen Sie auf demselben Gerät auf das Symbol **Rennen**:
*   Geben Sie den **Rennnamen** (z. B. „Proxy-Rennen Norddeutschland“) und das **Datum** ein.
*   Legen Sie die **Anzahl der Durchgänge** fest.
    *   *Hinweis: Möglicherweise wird ein Fehler angezeigt, bis Fahrer ausgewählt wurden. Die Gesamtzahl der Durchgänge muss ein Vielfaches der Anzahl der Fahrer sein.*
*   Tippen Sie in diesem Bildschirm auf das Symbol **Fahrer**, um die spezifischen Rennfahrer für diese Veranstaltung auszuwählen.
    *   Die Anzahl der Rennfahrer kann die Anzahl der Spuren übersteigen; die App wird die Fahrer automatisch mischen und eine faire Durchgang-Rotation generieren.
    *   Sie können auch einfach nur die Anzahl der Fahrer für ein Rennen mit unbenannten Fahrern auswählen.
*   **Aktive Spuren umschalten**: Tippen Sie auf einen nummerierten Spurkreis, um bestimmte Spuren zu aktivieren oder zu deaktivieren.
    *   Wenn Sie mit weniger Fahrern als den vorhandenen physischen Spuren fahren (z. B. 3 Fahrer auf einer 4-spurigen Bahn) oder eine defekte Spur deaktivieren müssen, schalten Sie die ungenutzten Spuren einfach aus.
    *   Die Fahrer rotieren fair ausschließlich über die aktiven Spuren.
    *   Deaktivierte Spuren werden während des Rennens vollständig ignoriert – die Kamera zählt darauf keine Runden und spielt keine Töne ab, und sie werden in der Rennkopfzeile abgeblendet dargestellt.

### 4. Die Kamera positionieren
Navigieren Sie auf dem Kamera-Gerät zum Bildschirm **Kamera**:
*   Befestigen Sie das Gerät sicher über der Strecke.
*   Positionieren Sie die Kamera so, dass jede Spur mit ihrer entsprechenden **gelben Erkennungszone** ausgerichtet ist.
*   Die Erkennungszone sollte etwas *vor* der physischen Start-/Ziellinie platziert werden.

### 5. Das Rennen über das Rennleiter-Gerät starten und leiten
Öffnen Sie auf einem **zweiten Gerät** den Bildschirm **Rennleiter**:
*   **Verbindung überprüfen**: Sie sollten eine grüne Meldung sehen, die anzeigt, dass das Gerät erfolgreich über WebSockets mit der Kamera verbunden ist.
*   **Referenzfoto aufnehmen (Foto)**: Stellen Sie sicher, dass sich keine Autos auf der Strecke befinden, und tippen Sie auf „Foto“, um das Referenzbild aufzunehmen. Sie sollten ein Verschlussgeräusch vom Kamera-Gerät hören.
*   **Rennen starten**: Tippen Sie auf die Schaltfläche „Start“. Sie hören einen 5-sekündigen Countdown, gefolgt von einem Startton, der den Beginn des Rennens signalisiert!
*   **Bahnunterbrechungen / Track Calls (Pause/Fortsetzen)**: Nutzen Sie während des Durchgangs das **Netzschalter-Symbol** für Bahnunterbrechungen. Durch Antippen wird das Rennen pausiert, der Bahnstrom abgeschaltet (falls ein Smart-Switch-Relais eingerichtet ist), die Erkennung gestoppt und die Zeit eingefroren. Ein erneutes Antippen startet einen 5-Sekunden-Countdown, um den Strom sicher wieder einzuschalten und das Rennen ohne Rundenverlust fortzusetzen.
*   **Abschluss des Durchgangs**: Bei Erreichen der Zielvorgabe wird der Durchgang automatisch abgeschlossen und die Ergebnisse werden gespeichert und an alle verbundenen Geräte übertragen (Rennleiter, Fahrer, Billboard).
    *   Die Gesamtwertung addiert die Runden jedes Fahrers aus allen Durchgängen. Die Regeln finden Sie unter **Anzeige von Ergebnissen & Wertung** im Reiter **Angebrochene Runden**.

