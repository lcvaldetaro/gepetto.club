# Connessione su Reti Wi-Fi Pubbliche

## Perché i dispositivi non si trovano sulle reti Wi-Fi pubbliche

Quando porti la tua pista per slot car in un luogo pubblico—come un hotel, un club, un negozio di modellismo, una scuola o un bar—è comune connettere il telefono della Fotocamera e gli schermi secondari (come tablet, portatile o Smart TV) alla stessa rete Wi-Fi pubblica, per poi accorgersi che rifiutano di connettersi tra loro.

Questo accade perché le reti pubbliche sono configurate con rigide barriere di privacy per proteggere gli utenti sconosciuti gli uni dagli altri:
- **Barriere invisibili tra i dispositivi**: Anche se tutti i tuoi dispositivi mostrano di essere collegati allo stesso nome Wi-Fi, la rete pubblica impedisce loro di comunicare direttamente tra loro. Possono solo accedere a Internet, ma non ad altri telefoni o tablet nella stessa stanza.
- **Annunci locali bloccati**: Di norma, i dispositivi LapCounter si individuano a vicenda inviando automaticamente un piccolo avviso sulla rete locale. Le reti pubbliche bloccano questi annunci per risparmiare larghezza di banda wireless.

Fortunatamente, esistono tre modi semplici per collegare i dispositivi della tua pista ovunque ti trovi.

---

## Alternativa 1: Trasforma il tuo smartphone in un Hotspot Personale (Consigliato)

Questo è il metodo più facile, rapido e affidabile quando gareggi lontano da casa. Invece di fare affidamento sul Wi-Fi del locale, uno dei tuoi telefoni crea una propria rete wireless privata.

Un hotspot personale si comporta esattamente come un router domestico: non ha barriere di privacy tra i tuoi dispositivi, consentendo alla fotocamera e agli schermi di trovarsi all'istante e funzionare a tempo zero. **Non sono nemmeno necessari i dati cellulari (Internet)**—i dispositivi comunicano localmente via Wi-Fi.

### Come configurarlo:

#### Passo 1: Attiva l'Hotspot sul tuo smartphone
- **Su Android**:
  1. Apri l'app **Impostazioni** del telefono.
  2. Tocca **Rete e internet** (o **Connessioni** sui dispositivi Samsung).
  3. Tocca **Hotspot e tethering**, quindi seleziona **Hotspot Wi-Fi** (o Router Wi-Fi).
  4. Attiva l'interruttore su **ON**.
  5. Annota il **Nome dell'hotspot** e la **Password** visualizzati sullo schermo.
- **Su iPhone / iPad**:
  1. Apri l'app **Impostazioni**.
  2. Tocca **Hotspot personale**.
  3. Attiva l'opzione **Consenti agli altri di accedere**.
  4. Annota la **Password Wi-Fi** visualizzata sullo schermo.

#### Passo 2: Connetti gli altri dispositivi all'Hotspot
1. Sugli altri tuoi dispositivi (come il tablet del Commissario/Steward o lo schermo del Billboard), apri le **Impostazioni Wi-Fi**.
2. Seleziona il nome dell'hotspot del tuo telefono dall'elenco delle reti disponibili.
3. Inserisci la password e collegati.

#### Passo 3: Apri LapCounter
- Apri LapCounter su tutti i dispositivi. Gli schermi di Steward e Billboard rileveranno automaticamente la Fotocamera e si connetteranno all'istante!

---

## Alternativa 2: Connessione manuale tramite Indirizzo IP e Porta

Se devi necessariamente rimanere sulla rete Wi-Fi del locale, puoi bypassare il rilevamento automatico digitando direttamente l'indirizzo di rete esatto della fotocamera (il suo indirizzo IP e numero di porta) sugli altri dispositivi.

A ogni dispositivo su una rete Wi-Fi viene assegnato un indirizzo digitale univoco chiamato **Indirizzo IP** (ad esempio `192.168.1.50`), e la fotocamera rimane in ascolto delle connessioni su un canale dedicato chiamato **Porta** (come `8080`).

> **Nota importante sulla Porta 0:** Per impostazione predefinita, LapCounter imposta la porta della fotocamera su `0`. Una porta `0` indica al dispositivo di selezionare una porta temporanea casuale e di trasmetterla tramite il rilevamento automatico (mDNS). Tuttavia, poiché il Wi-Fi pubblico blocca questo rilevamento automatico, gli altri dispositivi non possono trovarla e la porta `0` non può essere usata per connettersi manualmente. Devi quindi prima impostare un numero di porta fisso sullo smartphone della Fotocamera prima di configurare gli altri schermi.

### Come configurarlo:

#### Passo 1: Imposta una Porta fissa sullo smartphone della Fotocamera
1. Apri LapCounter sul **dispositivo della Fotocamera**.
2. Tocca l'icona delle **Impostazioni** (icona dell'ingranaggio).
3. Scorri fino ai campi **Nome**, **Indirizzo IP** e **Porta**. Su un TV, questi campi si trovano nella sezione **WebSocket Fotocamera**.
4. Trova il campo **Porta**. Se mostra `0`, modificalo inserendo una porta fissa, come `8080`.
5. Esci dalle Impostazioni.

#### Passo 2: Annota l'Indirizzo IP e la Porta della Fotocamera
1. Sul dispositivo della Fotocamera, vai alla schermata della **Fotocamera**.
2. Guarda in alto sullo schermo (o nel banner informativo della fotocamera). Vedrai l'indirizzo di rete locale mostrato in questo formato:
   `192.168.1.50:8080`
   - I numeri prima dei due punti (`192.168.1.50`) sono l'**Indirizzo IP**.
   - Il numero dopo i due punti (`8080`) è la **Porta**.

#### Passo 3: Inserisci l'indirizzo sul dispositivo Steward o Billboard
1. Apri LapCounter sul tuo dispositivo secondario (controller dello Steward o schermo del Billboard).
2. Tocca l'icona delle **Impostazioni** (icona dell'ingranaggio).
3. Scorri fino ai campi **Nome**, **Indirizzo IP** e **Porta**. Su un TV, questi campi si trovano nella sezione **WebSocket Fotocamera**.
4. Nel campo **Indirizzo IP**, digita l'indirizzo IP della fotocamera (es. `192.168.1.50`).
5. Nel campo **Porta**, inserisci lo stesso numero di porta configurato sulla fotocamera (es. `8080`).
6. Esci dalle Impostazioni. Il dispositivo tenterà ora di connettersi direttamente alla fotocamera senza dover attendere il rilevamento automatico.

*Nota: Se la rete Wi-Fi pubblica blocca completamente le comunicazioni dirette tra dispositivi, la connessione scadrà anche inserendo l'indirizzo IP. In tal caso, utilizza l'Alternativa 1 (Hotspot Personale) o l'Alternativa 3 (Router da Viaggio).*

---

## Alternativa 3: Utilizza un Router Portatile da Viaggio

Se gareggi spesso in club, negozi o eventi, un mini router da viaggio è un accessorio eccellente per il tuo kit da pista.

Un router portatile è un piccolo box Wi-Fi molto economico alimentato tramite presa a muro o power bank USB. Crea una rete Wi-Fi privata ed esclusiva per la tua pista:
- Non serve alcuna connessione a Internet—LapCounter richiede solo il Wi-Fi locale tra i dispositivi.
- Garantisce la massima velocità di risposta e zero interferenze causate da altre persone nel locale.

### Come configurarlo:
1. Collega il router portatile all'alimentazione.
2. Connetti lo smartphone della Fotocamera, il tablet dello Steward e lo schermo del Billboard alla rete Wi-Fi del router.
3. Apri LapCounter su tutti i dispositivi. Tutto si connetterà automaticamente con le migliori prestazioni!
