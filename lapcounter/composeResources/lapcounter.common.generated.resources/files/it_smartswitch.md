# Guida all'Interruttore Intelligente (Smart Switch): Controllo Automatico della Pista

Lap Counter può collegarsi direttamente a un relè o interruttore intelligente sulla rete Wi-Fi locale per automatizzare l'alimentazione della pista per slot car.

---

## ⚡ Requisiti Hardware

> **IMPORTANTE:** L'interruttore intelligente **deve essere uno switch Shelly (1ª Generazione o 4ª Generazione / Gen 1 o Gen 4)**.

### Dispositivi Supportati:
* **Shelly 1ª Generazione (Gen 1)**: Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (firmware Gen 1).
* **Shelly 4ª Generazione (Gen 4 / serie Plus / Pro)**: Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1 e relè compatibili Gen 4.
* Altre prese intelligenti o modelli non supportati che non implementano l'API REST HTTP locale standard di Shelly Gen 1 / Gen 4 non sono compatibili.

---

## 🏎️ Come Funziona l'Automazione della Pista

Una volta configurato, Lap Counter gestisce la corrente della pista in modo completamente automatico durante le gare:

1. **Partenza della Manche (Conto alla Rovescia)**:
   * Toccando la bandiera per avviare una manche, inizia un conto alla rovescia di 5 secondi con segnali acustici (5... 4... 3... 2... 1...).
   * L'alimentazione della pista rimane **SPENTA** durante il conto alla rovescia per impedire partenze anticipate.
   * A 0 secondi (luce Verde / segnale acuto), la corrente viene istantaneamente **ATTIVATA** e inizia il rilevamento ottico dei tempi sul giro.

2. **Track Call (Pausa / Bandiera Gialla)**:
   * Toccando **l'icona del pulsante di accensione (Power)** nella schermata della Fotocamera si attiva un Track Call di emergenza (ad es. se un'auto esce di pista o deve essere recuperata).
   * L'alimentazione della pista viene immediatamente staccata (**SPENTA**) per fermare subito tutte le auto.
   * Il rilevamento dei giri si interrompe e il cronometro della gara si congela, senza perdere i giri registrati e senza avanzare alla manche successiva.

3. **Ripresa del Track Call**:
   * Toccando nuovamente l'icona Power parte il conto alla rovescia di 5 secondi per la ripresa.
   * A 0 secondi, la corrente della pista viene **RIATTIVATA** e la gara riprende regolarmente.

4. **Fine Manche (Bandiera a Scacchi)**:
   * Quando una manche termina (giri completati o tempo scaduto), la corrente viene immediatamente **STACCATA**.
   * Questo ferma le auto sul posto, evitando incidenti dopo il traguardo.

5. **Ripristino / Cancellazione Gara**:
   * Cancellare o reimpostare la gara garantisce che l'alimentazione della pista rimanga spenta in totale sicurezza.

---

## 🔌 Installazione e Configurazione (usando l'App dell'Interruttore)

### Passo 1: Cablaggio Fisico

> **AVVERTENZA:** SCOLLEGARE L'ALIMENTAZIONE ELETTRICA PRIMA DI COLLEGARE I CAVI. ALCUNI RELÈ SHELLY FUNZIONANO CON LA TENSIONE DI RETE. LA TENSIONE DI RETE PUÒ UCCIDERE. SE NON SIETE SICURI DI COME COLLEGARE IL RELÈ, RIVOLGETEVI A UN ELETTRICISTA QUALIFICATO.

* Per relè a contatti puliti (come Shelly 1 o Shelly Plus 1), collegare i morsetti **`I` (Ingresso)** e **`O` (Uscita)** in serie con la linea CC positiva tra l'alimentatore e le corsie della pista o le pulsantiere.
* In alternativa, se si usa una presa Shelly Plug, collegare semplicemente l'alimentatore della pista alla presa intelligente.

### Passo 2: Installare l'Interruttore Tramite la sua App
* Scaricare e aprire l'applicazione ufficiale dell'interruttore (ad es. l'app **Shelly Smart Control** per iOS/Android).
* Seguire le istruzioni sullo schermo nell'app per aggiungere il nuovo dispositivo e connetterlo alla rete Wi-Fi locale a 2,4 GHz.

### Passo 3: Rilevare l'Indirizzo IP Tramite l'App dell'Interruttore
* Una volta completata l'installazione, utilizzare la stessa app dell'interruttore per scoprire l'indirizzo IP assegnato al dispositivo:
  1. Aprire il dispositivo all'interno dell'app Shelly.
  2. Andare su **Impostazioni (Settings)** -> **Informazioni sul dispositivo (Device Information)** / **Rete (Network)** (o impostazioni Wi-Fi).
  3. Individuare **l'indirizzo IP** (ad esempio: `192.168.1.120`).
* **Consiglio:** Raccomandiamo di impostare un indirizzo IP statico o una prenotazione DHCP sul router o nell'app affinché l'IP non cambi mai nel tempo.

---

## 📱 Configurazione in Lap Counter

1. Aprire Lap Counter e andare alla **Schermata Principale**.
2. Toccare l'icona **Impostazioni** (⚙️) nella barra superiore.
3. Nelle Impostazioni, andare alla sezione **Interruttore Intelligente** e toccare **Configura Interruttore**. Usare il campo **Indirizzo IP dell'interruttore**.
4. Inserire l'indirizzo IP dell'interruttore rilevato tramite la sua app (ad esempio: `192.168.1.120`).
5. Toccare il pulsante **Testa Interruttore**.
6. L'app comunicherà direttamente con il dispositivo (`http://<ip>/shelly`):
   * **Online (Verde)**: Connessione riuscita. Lap Counter mostra l'ID del dispositivo rilevato (ad es.: `shellyplus1-a0a3b3`) e salva l'IP automaticamente.
   * **Non Raggiungibile (Rosso)**: Impossibile raggiungere l'interruttore. Verificare che l'indirizzo IP corrisponda a quello indicato dall'app dell'interruttore e che entrambi i dispositivi siano connessi alla stessa rete Wi-Fi.

---

## 🛠️ Risoluzione dei Problemi e Suggerimenti

* **L'interruttore risulta "Non Raggiungibile"**:
  * Verificare se è possibile aprire `http://<ip>/shelly` nel browser dello stesso dispositivo che esegue Lap Counter.
  * Assicurarsi che l'isolamento dei client (AP Isolation) sia disattivato sul router Wi-Fi.
  * Verificare che il router non abbia assegnato un nuovo indirizzo IP tramite DHCP.
* **Verifica della Generazione del Modello**:
  * Verificare che il proprio switch sia un modello Shelly di **1ª Generazione (Gen 1)** o **4ª Generazione (Gen 4)**.
* **Copertura Segnale Wi-Fi**:
  * Assicurarsi che ci sia una buona ricezione Wi-Fi vicino alla pista per tempi di risposta immediati del relè.
