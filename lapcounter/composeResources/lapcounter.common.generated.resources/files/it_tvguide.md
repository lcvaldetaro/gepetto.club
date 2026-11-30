# Guida al Controllo Gara da Telecomando su Android TV e Fire TV

Trasforma la tua TV a grande schermo in un tabellone interattivo per gli spettatori e in una console di direzione gara. Eseguendo Gepetto Slot Car Lap Counter su **Android TV** o **Amazon Fire TV**, puoi visualizzare la telemetria in tempo reale e gestire le manche direttamente con il telecomando della tua TV.

---

## 📺 Panoramica e Connessione con la Pista

* **Tabellone Spettatori dal Vivo**: La schermata Tabellone mostra a schermo intero classifiche, giri del leader, telemetria dei piloti, tempi sul giro e animazioni delle bandiere.
* **Connessione Wi-Fi Automatica**: Quando la TV è collegata alla stessa rete Wi-Fi locale del dispositivo Fotocamera, l'app individua e si connette alla pista automaticamente tramite WebSockets (mDNS / Bonjour) senza alcuna configurazione manuale.
* **Controllo Automatico Alimentazione Pista**: Con uno Smart Switch Shelly configurato, i comandi da telecomando attivano e disattivano l'alimentazione della pista durante partenze, interruzioni e traguardi.

---

## 🎮 Gestione della Gara con il Telecomando TV

Nella schermata Tabellone, puoi controllare la gara con i tasti multimediali standard del telecomando, senza dover toccare il telefono o il mouse:

| Tasto Telecomando | Azione | Comportamento e Descrizione |
|---|---|---|
| **Riproduci / Play (▶)** | **Avvia / Riprendi Manche** | Avvia il conto alla rovescia sonoro di 5 secondi (5... 4... 3... 2... 1...). A 0 secondi, la pista si accende e la gara inizia. Se la manche è interrotta con bandiera gialla, premendo Play si avvia il conto di 5 secondi per ripartire. |
| **Pausa (⏸) / Stop (⏹)** | **Interruzione Gara (Bandiera Gialla)** | Interrompe istantaneamente la gara, toglie tensione alla pista, espone la bandiera gialla ed emette l'annuncio vocale (*"Bandiera gialla, interruzione gara!"*). Durante il conto alla rovescia, annulla la partenza. |
| **Play / Pausa (⏯)** | **Tasto Multifunzione Intelligente** | I telecomandi con tasto unico Play/Pausa si adattano automaticamente: avvia la manche se ferma; interrompe se in corsa; riprende se in pausa; annulla il conto alla rovescia se in corso. |
| **Riavvolgi (⏮ / <<)** | **Azzera Giri della Manche** | Cancella giri e tempi della manche attuale (`CLEAN`). Rigorosamente disabilitato durante la gara, in pausa o durante il conto alla rovescia. |
| **Avanzamento Rapido (⏭ / >>)** | **Acquisisci Foto di Riferimento** | Scatta una nuova immagine di riferimento sulla Fotocamera (`TAKE_PICTURE`). Rigorosamente disabilitato durante la gara, in pausa o durante il conto alla rovescia. |

---

## 🎯 Chromecast e Telecomandi Minimalisti (Barra D-Pad Universale)

I telecomandi compatti (come quello del **Chromecast con Google TV**) non hanno tasti fisici Play, Pausa o Riavvolgi.

Per garantire il pieno controllo su qualsiasi TV:
1. Premi **D-Pad Giù** sul telecomando per spostare la selezione sulla barra dei controlli in basso.
2. Usa **D-Pad Sinistra / Destra** per navigare tra:
   * **Avvia / Interruzione**: Tasto verde Play per avviare/riprendere; tasto giallo Pausa per interrompere; tasto rosso per annullare il conto alla rovescia.
   * **Azzera Giri**: Cancella i dati della manche quando la gara è ferma.
   * **Scatta Foto**: Registra la linea di base dei sensori ottici quando la gara è ferma.
3. Premi **Centro / Seleziona** per attivare il comando selezionato. I pulsanti evidenziati mostrano un bordo ciano ad alto contrasto e una scala ingrandita.

---

## 🔒 Sicurezza e Protezione della Gara

Per evitare comandi accidentali durante la competizione:
* **Blocco Durante la Gara**: I comandi Azzera e Scatta foto sono rigorosamente disabilitati mentre una manche è in corso (`started == true`).
* **Blocco in Interruzione Gara**: Durante una bandiera gialla, Azzera e Scatta foto rimangono totalmente bloccati per impedire la perdita di giri mentre le macchinine vengono rimesse in corsia.
* **Blocco in Conto alla Rovescia**: Azzera e Scatta foto sono bloccati durante il conto alla rovescia di 5 secondi.
