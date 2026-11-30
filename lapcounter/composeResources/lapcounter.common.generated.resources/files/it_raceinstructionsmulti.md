# Istruzioni per la configurazione della gara utilizzando più dispositivi

Segui questi passaggi per condurre con successo una gara di slot car utilizzando il Contagiri Gepetto Slot Car. Ci sarà un dispositivo per la Telecamera, un altro per il Commissario. Opzionalmente, ogni pilota potrebbe usare il proprio dispositivo per eseguire il modulo Pilota.

### 1. Registra i Piloti
Questo deve essere fatto solo una volta ed è opzionale.

#### 1.1 Utilizzo di un telefono come telecamera
Utilizzando il telefono che verrà usato come telecamera, tocca l'icona **Piloti** e aggiungi tutti i piloti che potrebbero partecipare ai tuoi eventi di gara.

#### 1.2 Utilizzo di una webcam collegata a un computer
Utilizzando il computer a cui è collegata la webcam, fai clic sull'icona **Piloti** e aggiungi tutti i piloti che potrebbero partecipare ai tuoi eventi di gara.

#### 1.3 Utilizzo di un computer per inserire da remoto i nomi dei piloti sul dispositivo telecamera
Può essere difficile inserire i nomi su un piccolo telefono. Segui quindi questi passaggi:
*   Sul telefono che verrà utilizzato come Telecamera, tocca l'icona **Telecamera** e avvia la telecamera.
*   Sul computer, fai clic sull'icona **Piloti**. Quando viene visualizzata la schermata dei piloti, attendi finché il messaggio in basso non mostra che il computer è connesso alla telecamera.
*   Inserisci i nomi, che verranno memorizzati sul telefono utilizzato come telecamera.

### 2. Configura la Pista
Sullo stesso dispositivo, tocca l'icona **Pista** per:
*   Impostare il tipo di manche (**Prove libere**, **Manche a tempo** o **Manche a giri**).
*   Definire il **Numero di Giri** o la **Durata della Manche**.
*   Impostare i **Colori** per ogni corsia.
*   Configurare il **Tempo Minimo sul Giro** e il **Tempo Massimo sul Giro** per garantire un rilevamento accurato ed evitare falsi positivi.
*   Configura l'**Avviso di tempo (secondi)** (secondi prima del termine della manche) per le gare a tempo (oppure 0 per disattivare).
*   Attiva **Giri Finali Frazionati** per accreditare l'ultimo giro parziale a fine manche; attiva il **Calcolo Automatico** per calcolarlo dai tempi sul giro (spento: inserimento manuale) e, con questo attivo, attiva **Consenti Arrivo** per tenere la pista accesa finché ogni auto ripassa il traguardo o finché non scade un timeout di sicurezza. In una **Manche a giri**, l'app non attende il vincitore.

### 3. Configura la Gara
Sullo stesso dispositivo, tocca l'icona **Gara**:
*   Inserisci il **Nome Gara** (ad es. "Gara Proxy Nord Italia") e la **Data**.
*   Imposta il **Numero di Manche**.
    *   *Nota: potresti vedere un errore finché non vengono selezionati i piloti. Il numero totale di manche deve essere un multiplo del numero di piloti.*
*   Tocca l'icona **Piloti** all'interno di questa schermata per selezionare i piloti specifici per questo evento.
    *   Il numero di piloti può superare il numero di corsie; l'app mescolerà e genererà automaticamente la rotazione equa delle manche.
    *   Puoi anche scegliere semplicemente il numero di piloti, per una gara con piloti senza nome.
*   **Attiva / Disattiva Corsie**: Tocca qualsiasi cerchio numerato di corsia per attivare o disattivare corsie specifiche.
    *   Se gareggi con meno piloti rispetto alle corsie fisiche della pista (es. 3 piloti su 4 corsie) o devi escludere una corsia difettosa, disattiva semplicemente le corsie inutilizzate.
    *   I piloti ruoteranno equamente solo tra le corsie attive.
    *   Le corsie disattivate vengono completamente ignorate durante la gara: la fotocamera non conterà giri né riprodurrà suoni su di esse, e appariranno oscurate nell'intestazione di gara.

### 4. Posiziona la Telecamera
Sul dispositivo Telecamera, naviga nella schermata **Telecamera**:
*   Monta il dispositivo in modo sicuro sopra la pista.
*   Posiziona la telecamera in modo che ogni corsia sia allineata con la sua corrispondente **Zona di Rilevamento Gialla**.
*   La zona di rilevamento dovrebbe essere posizionata leggermente *prima* della linea fisica di partenza/arrivo.

### 5. Avviare e Gestire la Gara dal dispositivo Commissario
Su un **secondo dispositivo**, apri la schermata **Commissario**:
*   **Verifica Connessione**: dovresti vedere un messaggio verde che indica che il dispositivo è connesso con successo alla telecamera tramite WebSockets.
*   **Scatta Riferimento (Scatta)**: assicurati che non ci siano auto sulla pista e tocca "Scatta" per catturare l'immagine di base. Dovresti sentire il suono dell'otturatore dal dispositivo telecamera.
*   **Avvia Gara**: Tocca il pulsante "Inizio". Sentirai un conto alla rovescia di 5 secondi seguito da un segnale acustico di partenza!
*   **Interruzioni di Gara / Track Calls (Pausa/Ripresa)**: Durante la manche, usa l'icona del **Pulsante di Accensione** per le interruzioni di gara. Toccandola, la gara viene temporaneamente sospesa, la corrente della pista viene interrotta (se il relè smart è collegato), il rilevamento si arresta e il tempo si blocca. Toccandola di nuovo, parte un conto alla rovescia di 5 secondi per ripristinare la corrente in sicurezza e riprendere la gara senza perdere giri.
*   **Conclusione Manche**: Al raggiungimento dell'obiettivo, la manche termina automaticamente e i risultati vengono salvati e trasmessi a tutti i dispositivi collegati (Commissario, Piloti, Billboard).
    *   La classifica generale somma i giri di ogni pilota in tutte le manche. Per le regole, consulta **Visualizzazione Risultati e Classifica** nella scheda **Giri Frazionati**.

