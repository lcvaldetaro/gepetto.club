# Verbindung in öffentlichen WLAN-Netzwerken

## Warum sich Geräte in öffentlichen WLAN-Netzen nicht finden

Wenn Sie Ihre Slotcar-Bahn an einem öffentlichen Veranstaltungsort aufbauen—beispielsweise in einem Hotel, Modellbau-Club, Gemeindezentrum oder Café—kann es vorkommen, dass Sie Ihr Kamera-Smartphone und Ihre Anzeigegeräte (wie Tablet, Laptop oder Smart-TV) mit demselben öffentlichen WLAN verbinden, diese sich jedoch gegenseitig nicht erkennen.

Der Grund dafür sind strikte Sicherheitsbarrieren in öffentlichen Netzwerken, die fremde Nutzer voneinander abschirmen:
- **Unsichtbare Barrieren zwischen Geräten**: Auch wenn alle Ihre Geräte denselben WLAN-Namen anzeigen, blockiert das öffentliche Netz den direkten Datenaustausch zwischen ihnen. Die Geräte dürfen nur auf das Internet zugreifen, nicht jedoch mit anderen Geräten im selben Raum kommunizieren.
- **Blockierte Ankündigungen**: LapCounter-Geräte finden sich normalerweise automatisch, indem sie eine kleine lokale Meldung über das Netzwerk senden. Öffentliche Netze sperren diese lokalen Meldungen, um Bandbreite zu sparen.

Glücklicherweise gibt es drei einfache Wege, Ihre Bahn-Geräte überall zuverlässig miteinander zu verbinden.

---

## Alternative 1: Eigenen Hotspot am Smartphone einrichten (Empfohlen)

Dies ist die einfachste, schnellste und zuverlässigste Methode, wenn Sie unterwegs Rennen fahren. Anstatt das WLAN des Veranstaltungsorts zu nutzen, baut eines Ihrer Smartphones ein eigenes privates Funknetz auf.

Ein Smartphone-Hotspot arbeitet genau wie ein heimischer WLAN-Router: Es gibt keine künstlichen Sperren zwischen Ihren Geräten. Die Kamera und die Bildschirme finden sich sofort und arbeiten vollkommen verzögerungsfrei. **Dafür ist nicht einmal mobiles Internet erforderlich**—die Geräte verständigen sich rein lokal über das WLAN.

### So richten Sie es ein:

#### Schritt 1: Hotspot am Smartphone einschalten
- **Unter Android**:
  1. Öffnen Sie die App **Einstellungen**.
  2. Tippen Sie auf **Netzwerk & Internet** (oder **Verbindungen** bei Samsung-Geräten).
  3. Tippen Sie auf **Hotspot und Tethering** und wählen Sie **WLAN-Hotspot** (oder Mobiler Hotspot).
  4. Schalten Sie den Hotspot **EIN**.
  5. Notieren Sie den angezeigten **Hotspot-Namen** und das **Passwort**.
- **Auf dem iPhone / iPad**:
  1. Öffnen Sie die App **Einstellungen**.
  2. Tippen Sie auf **Persönlicher Hotspot**.
  3. Aktivieren Sie die Option **Zugriff für andere erlauben**.
  4. Notieren Sie das angezeigte **WLAN-Passwort**.

#### Schritt 2: Weitere Geräte mit dem Hotspot verbinden
1. Öffnen Sie auf Ihren anderen Geräten (z. B. Rennleiter-Tablet oder Anzeigebildschirm) die **WLAN-Einstellungen**.
2. Wählen Sie den Namen Ihres Smartphone-Hotspots aus der Liste der verfügbaren Netze.
3. Geben Sie das Passwort ein und stellen Sie die Verbindung her.

#### Schritt 3: LapCounter öffnen
- Starten Sie LapCounter auf allen Geräten. Das Rennleiter-Tablet und der Billboard-Bildschirm erkennen Ihre Kamera automatisch und verbinden sich umgehend!

---

## Alternative 2: Manuelle Verbindung über IP-Adresse und Port

Wenn Sie im WLAN des Veranstaltungsorts bleiben müssen, können Sie die automatische Suche umgehen, indem Sie die genaue Netzwerkadresse der Kamera (ihre IP-Adresse und Portnummer) direkt auf den anderen Geräten eintragen.

Jedes Gerät im WLAN erhält eine eindeutige digitale Hausnummer, die sogenannte **IP-Adresse** (z. B. `192.168.1.50`). Die Kamera empfängt Verbindungsanfragen auf einem Übertragungskanal, dem **Port** (z. B. `8080`).

> **Wichtiger Hinweis zu Port 0:** Standardmäßig ist der Port der Kamera in LapCounter auf `0` eingestellt. Ein Port `0` weist das Gerät an, im Hintergrund einen zufälligen temporären Port zu wählen und über die automatische Erkennung (mDNS) bekannt zu geben. Da öffentliche WLAN-Netzwerke diese Erkennung jedoch blockieren, können andere Geräte diesen Port nicht finden, und Port `0` kann nicht für manuelle Verbindungen genutzt werden. Sie müssen daher zuerst am Kamera-Smartphone eine feste Portnummer vergeben, bevor Sie die anderen Bildschirme einrichten.

### So richten Sie es ein:

#### Schritt 1: Eine feste Portnummer am Kamera-Smartphone einstellen
1. Öffnen Sie LapCounter auf dem **Kamera-Gerät**.
2. Tippen Sie auf das **Einstellungen**-Symbol (Zahnrad).
3. Scrollen Sie zu den Feldern **Name**, **IP-Adresse** und **Port**. Auf einem TV befinden sich diese Felder im Bereich **Kamera-WebSockets**.
4. Suchen Sie das Feld **Port**. Wenn dort `0` steht, ändern Sie die Zahl auf einen festen Port wie `8080`.
5. Verlassen Sie die Einstellungen.

#### Schritt 2: IP-Adresse und Port der Kamera notieren
1. Wechseln Sie auf dem Kamera-Gerät zur **Kamera-Ansicht**.
2. Schauen Sie auf den oberen Bildschirmrand (oder in den Infobereich der Kamera). Dort steht die lokale Netzwerkadresse in folgendem Format:
   `192.168.1.50:8080`
   - Die Ziffern vor dem Doppelpunkt (`192.168.1.50`) sind die **IP-Adresse**.
   - Die Ziffern nach dem Doppelpunkt (`8080`) sind der **Port**.

#### Schritt 3: Adresse auf dem Steward- oder Billboard-Gerät eingeben
1. Öffnen Sie LapCounter auf dem Zweitgerät (Rennleiter-Tablet oder Anzeigebildschirm).
2. Tippen Sie auf das **Einstellungen**-Symbol (Zahnrad).
3. Scrollen Sie zu den Feldern **Name**, **IP-Adresse** und **Port**. Auf einem TV befinden sich diese Felder im Bereich **Kamera-WebSockets**.
4. Tragen Sie im Feld **IP-Adresse** die IP-Adresse der Kamera ein (z. B. `192.168.1.50`).
5. Tragen Sie im Feld **Port** dieselbe Portnummer ein, die Sie an der Kamera vergeben haben (z. B. `8080`).
6. Verlassen Sie die Einstellungen. Das Gerät verbindet sich nun direkt mit der Kamera, ohne auf die automatische Suche angewiesen zu sein.

*Hinweis: Wenn das öffentliche WLAN die direkte Verbindung zwischen Geräten vollständig blockiert, schlägt auch dieser manuelle Verbindungsaufbau fehl. Nutzen Sie in diesem Fall Alternative 1 (Hotspot) oder Alternative 3 (Reiserouter).*

---

## Alternative 3: Einen mobilen Reiserouter verwenden

Wenn Sie regelmäßig auf Club-Bahnen, bei Rennveranstaltungen oder in Vereinsheimen fahren, ist ein kleiner mobiler Reiserouter eine erstklassige Lösung.

Ein Reiserouter ist eine kompakte, preiswerte WLAN-Box, die über die Steckdose oder eine USB-Powerbank betrieben wird. Sie spannt ein eigenes, völlig unabhängiges WLAN exklusiv für Ihre Rennbahn auf:
- Kein Internetzugang erforderlich—LapCounter arbeitet rein lokal zwischen den Geräten.
- Maximale Geschwindigkeit und Zuverlässigkeit ohne Störungen durch fremde WLAN-Nutzer.

### So richten Sie es ein:
1. Schließen Sie den Reiserouter an den Strom an.
2. Verbinden Sie Kamera-Smartphone, Rennleiter-Tablet und Anzeigebildschirm mit dem WLAN des Reiserouters.
3. Starten Sie LapCounter auf allen Geräten. Alles verbindet sich vollautomatisch mit bester Leistung!
