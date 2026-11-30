# Gepetto Club Slot Car Rundenzähler und Zeitmessung

Gepetto liebt Slotcar-Rennen wirklich sehr. Er hat diese App erstellt, um einen zuverlässigen Rundentimer und Rundenzähler für Slotcar-Rennen zu haben. Sie erfordert keine Registrierung und ist eine rein telefonbasierte Lösung.

Die Hauptkomponenten: eine Kamera, eine Rennleiter-Komponente, eine Fahrer-Komponente und eine Anzeigetafel-Komponente. Sie können alle auf einem einzigen Gerät laufen oder über mehrere Geräte (Telefone, Tablets, Computer und Fernseher) in Ihrem lokalen Netzwerk verteilt werden.

*   **Die Kamera**: Sollte oben auf einer Startbrücke mit Blick auf die Strecke platziert werden.
*   **Die Rennleiter-Komponente**: Wird verwendet, um ein Rennen zu starten oder zu stoppen und um Platzierungen, Rundenzeiten usw. anzuzeigen.
*   **Die Fahrer-Komponente**: Bestimmt für einen einzelnen Rennfahrer, zeigt sie die Rundenzeiten, die Anzahl der Runden und die beste Runde an. Optional können die Rundenzeiten auch angesagt werden.
*   **Die Anzeigetafel-Komponente**: Bestimmt für die Anzeige auf einem großen Bildschirm, zeigt sie die aktuellen Rennplatzierungen und die Zwischenergebnisse des aktuellen Durchgangs dynamisch an.

Diese Komponenten kommunizieren über Ihr lokales Netzwerk: Die Kamera fungiert als Server, und die anderen Komponenten verbinden sich automatisch mit ihr. Das bedeutet, dass sich die Geräte im selben WLAN-Netzwerk befinden müssen.

## Die Kamera-Komponente
Die Kamera-Komponente ist der wichtigste Teil des Systems. Sie beginnen mit der Aufnahme eines Referenzfotos der Strecke. Die Kamera erkennt, wenn Autos vor ihr vorbeifahren, indem sie den Live-Feed dynamisch mit diesem Referenzfoto vergleicht.

Positionieren Sie Ihr Telefon (oder Ihre an einen Computer angeschlossene Webcam) oben auf der Start-/Zielbrücke und tippen Sie auf das Kamera-Symbol. Sie sollten ein Bild der Strecke mit gelben Überlagerungen sehen, die die Erkennungszonen darstellen. Nehmen Sie danach das Referenzfoto auf. Das Flaggen-Symbol wechselt von grau zu rot, was bedeutet, dass Sie startbereit sind. Wenn Sie auf die rote Flagge tippen, wird sie grün und beginnt, die Runden zu zählen und zu stoppen.

Sie können mit zwei Fingern zoomen, bis jede Spur innerhalb der in der Kameraansicht gezeigten Führungen ausgerichtet ist. Dies funktioniert am besten, wenn Ihr Telefon eine Weitwinkelkamera unterstützt; andernfalls müssen Sie Ihr Telefon möglicherweise höher positionieren. Sie können die gelben Erkennungszonen anpassen, um sie präziser zu machen. Die Genauigkeit der gestoppten Runden beträgt ca. 1/30 Sekunde, abhängig von der Leistung Ihres Telefons.

## Die Rennleiter-Komponente
Die Rennleiter-Komponente kann auf einem anderen Gerät gestartet werden. Tippen Sie einfach auf das Symbol mit der Zielflagge, um sie zu starten. Es dauert einige Sekunden, um eine Verbindung zur Kamera-Komponente herzustellen. Sobald die Verbindung steht, können Sie das Referenzfoto aufnehmen, das Rennen starten oder stoppen und die Rundenzähler und Platzierungen für alle Spuren direkt vom zweiten Gerät aus sehen. Durch Tippen auf eine bestimmte Spur wird die Fahrer-Komponente für diese Spur aufgerufen.

## Die Fahrer-Komponente
Sie können die Fahrer-Komponente öffnen, indem Sie auf die Farbsymbole auf dem Hauptbildschirm tippen oder indem Sie eine Spur innerhalb der Rennleiter-Komponente auswählen. In der Fahrer-Komponente sehen Sie viele der gleichen Informationen, die auch in der Rennleiter-Komponente verfügbar sind, aber Sie können das Rennen nicht starten oder stoppen. Optional können Sie auf das Lautsprecher-Symbol tippen, um die Rundenzeiten laut vorlesen zu lassen. Kopfhörer werden empfohlen.

## Die Anzeigetafel-Komponente
Wenn die App auf einem Android TV-Gerät, Google TV oder Android TV läuft (und bald FireTV), ermöglicht sie die Anzeige der Zwischenplatzierungen des Rennens und der Zwischenplatzierungen des aktuellen Durchgangs. Sie ermöglicht es auch, dass eine Fahrer-Komponente auf einem großen Bildschirm läuft. Die Anzeigetafel-Komponente kann auch auf jedem großen Android-Gerät ausgeführt werden, wie z. B. einem großen Tablet oder einem Chromebook-Laptop. Sie können auch einen Mac oder einen Windows-Computer verwenden.

## Ausführen mehrerer Komponenten auf einem einzigen Gerät
Obwohl dies nicht das ideale Setup ist, können Sie die Kamera- und die Rennleiter-Komponente nebeneinander ausführen. Platzieren Sie dazu Ihr Telefon im Querformat auf der Brücke und richten Sie die Kamera-Komponente ein. Sobald Sie bereit sind, tippen Sie auf das Symbol **Rennleitung**, um die Rennleiter-Komponente in einer Split-Screen-Ansicht aufzurufen.

Wenn Sie die Kamera- und die Fahrer-Komponente nebeneinander ausführen möchten, richten Sie die Kamera wie oben beschrieben ein und tippen Sie dann auf den gewünschten Spur-Infobereich, um die Fahrer-Komponente neben dem Kamera-Feed zu starten.
