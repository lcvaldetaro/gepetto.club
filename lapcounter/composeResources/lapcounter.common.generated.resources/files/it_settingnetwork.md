# Configurazione della rete

## I tre ruoli
Puoi usare più di un dispositivo sulla tua rete locale. Ogni dispositivo ha uno di questi tre ruoli:

* **Telecamera**: Questo dispositivo è fissato sopra la linea di partenza/arrivo della pista. Rileva le auto nelle zone di rilevamento. Invia i dati della gara agli altri dispositivi.
* **Commissario**: Un secondo telefono, tablet o computer sulla stessa rete. L'ufficiale di gara usa il Commissario per controllare la gara. Per esempio, avvia e ferma le manche e chiama i Track Call.
* **Tabellone**: Una visualizzazione per grandi schermi e Smart TV. Il Tabellone riceve i dati in tempo reale dalla Telecamera. Mostra ai piloti le classifiche, i tempi sul giro, i giri migliori e la rotazione delle manche.

### Configurare più dispositivi

1. Collega tutti i dispositivi (Telecamera, Commissario e Tabellone) allo stesso router Wi-Fi.
2. Sul dispositivo Telecamera, apri l'app. Poi apri la schermata **Telecamera**.
3. Sul dispositivo Commissario o Tabellone, apri l'app. Poi apri la schermata **Commissario** o **Tabellone**. Il dispositivo trova la Telecamera e si collega automaticamente.
4. Un browser web non può trovare la Telecamera automaticamente. Nel browser, digita l'indirizzo IP e la porta della Telecamera. La schermata della Telecamera mostra questi valori (per esempio `192.168.1.50:8080`). Per una connessione manuale, la porta della Telecamera non deve essere 0. Vedi "Connessione su Reti Wi-Fi Pubbliche".
5. Quando gli altri schermi mostrano i dati della gara, fissa il telefono Telecamera sopra la pista. Dopo questo passo, non devi più toccare il telefono Telecamera per mettere in pausa, azzerare o configurare la gara.

### Raccomandazioni

* **Velocità**: Per il ritardo più breve tra la Telecamera e la TV, usa una banda Wi-Fi a 5 GHz. Puoi anche usare un router locale senza connessione a Internet, solo per la sala slot.
* **Audio**: L'app pronuncia annunci e dati dei giri. Se usi più dispositivi, collega il dispositivo Commissario o la TV all'impianto audio della sala. Così tutti i piloti sentono gli annunci.

### Più piste sulla stessa rete Wi-Fi

Se ci sono più piste sulla stessa rete Wi-Fi, ogni pista ha la propria Telecamera, il proprio Commissario e la propria TV.

Dai a ogni pista il proprio nome di servizio. Impostalo nel campo **Nome** delle **Impostazioni**. Così gli schermi della Pista 1 non si collegano alla Telecamera della Pista 2.

1. Su tutti i dispositivi della Pista 1 (Telecamera 1, Commissario 1, TV 1), apri **Impostazioni**. Imposta il campo **Nome** su `_track1._tcp` (o `_pistarossa._tcp`).
2. Su tutti i dispositivi della Pista 2 (Telecamera 2, Commissario 2, TV 2), apri **Impostazioni**. Imposta il campo **Nome** su `_track2._tcp` (o `_pistablu._tcp`).
3. Nelle **Impostazioni**, imposta un **Nome Pista** per ogni pista (per esempio "Ovale Principale" o "Pista Collina"). Tutti i tabelloni mostrano questo nome. Così ognuno vede a quale pista è collegato il proprio dispositivo.
4. Se usi un browser web, digita l'indirizzo IP e la porta della Telecamera di quella pista. Per esempio, `192.168.1.50:8080` per la Pista 1 e `192.168.1.51:8081` per la Pista 2.
