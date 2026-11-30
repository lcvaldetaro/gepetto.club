# ⛽ Simulazione Carburante e Pit Stop

Race Director simula il consumo di carburante e il rifornimento ai box durante le soste ai pit stop per slot car.

---

## 1. Panoramica

Il sistema di simulazione carburante offre:
* **Consumo in Base al Tempo Giro**: I giri veloci bruciano più carburante; i giri lenti consumano meno.
* **Soste ai Pit Rilevate da Telecamera**: I pit stop sono registrati automaticamente al passaggio sul traguardo con la telecamera del Lap Counter.
* **Regola Esaurimento Carburante**: I veicoli a secco ricevono la bandiera nera e i relativi giri non vengono conteggiati.
* **Carburante Residuo tra le Batterie**: Opzione per mantenere il carburante residuo nella manche successiva o ripartire con il pieno a ogni manche.

---

## 2. Parametri di Configurazione

La simulazione si configura in **Setup -> Gare**:
1. Selezionare un formato di gara e premere **Modifica** (oppure **Crea Formato di Gara**).
2. Aprire la scheda **"Punteggio e Regole"**.
3. Scorrere fino al riquadro **"Simulazione Carburante e Pit Stop"** e attivare **Abilita Simulazione Carburante**.

### Parametri

* **Capacità serbatoio (unità)**: Capacità totale del serbatoio di carburante. Valore predefinito: `100.0`.
* **Tempo giro di rif. (sec)**: Durata sul giro di riferimento. A questa andatura si consuma esattamente la quota di riferimento. Valore predefinito: `6.0` secondi.
* **Consumo giro di rif. (unità)**: Carburante consumato durante un giro percorso al tempo di riferimento. Valore predefinito: `4.0` unità.
* **Riserva minima ai pit (unità)**: Livello massimo di carburante che autorizza la sosta ai pit. Se il livello è superiore, il veicolo non può rifornire. Valore predefinito: `25.0` unità.
* **Tempo min. sosta ai pit (sec)**: Tempo minimo sul giro per registrare una sosta ai pit. Tempi inferiori sono trattati come normali giri di gara. Valore predefinito: `10.0` secondi.
* **Tempo max. sosta ai pit (sec)**: Tempo sul giro che garantisce il pieno completo al 100%. Tempi superiori sono trattati come uscite di pista (senza rifornimento). Valore predefinito: `16.0` secondi.

---

## 3. Consumo di Carburante a Giro

Il carburante consumato a ogni giro valido dipende dal tempo sul giro:
* Giri più veloci richiedono più acceleratore e consumano più carburante.
* Giri più lenti consumano meno carburante.
* Il sistema applica una soglia minima di consumo pari al 10% del valore di riferimento (0.1 × Consumo giro rif.), garantendo che anche i giri lenti consumino carburante.
* Il livello di carburante non può scendere sotto zero.

---

## 4. Soste ai Pit e Rifornimento (Telecamera Lap Counter)

Sulle piste che impiegano la telecamera del Lap Counter, le soste sono rilevate al passaggio sul traguardo:

1. **Controllo Riserva**: Il livello attuale deve essere minore o uguale alla **Riserva minima ai pit**.
2. **Finestra di Pit**: Il tempo sul giro deve rientrare tra il **Tempo min. sosta ai pit** e il **Tempo max. sosta ai pit**.
3. **Consumo di Gara**: Viene sottratto il normale consumo del giro completato.
4. **Rifornimento**: Il serbatoio viene riempito proporzionalmente al tempo trascorso nella finestra di pit:
   * Al **Tempo min. sosta ai pit**, non viene aggiunto carburante.
   * Al **Tempo max. sosta ai pit**, il serbatoio viene riempito al 100% della **Capacità serbatoio**.
   * Tra il tempo minimo e il tempo massimo, il rifornimento è lineare:
     `Carburante Aggiunto = (Capacità Serbatoio - Carburante Attuale) * (Tempo Giro - Tempo Min. Sosta) / (Tempo Max. Sosta - Tempo Min. Sosta)`
5. **Protezione Uscita di Pista**: Giri superiori al **Tempo max. sosta ai pit** sono considerati uscite di pista o rallentamenti. Nessun carburante viene aggiunto.

### Visualizzazione del Carburante in Tempo Reale Durante una Sosta ai Pit

La telecamera del Lap Counter non vede la corsia dei box. Il sistema calcola il rifornimento quando il veicolo taglia il traguardo. Durante la sosta ai pit, gli indicatori mostrano il carburante che il veicolo riceve se taglia il traguardo in quel momento:

* La visualizzazione inizia quando il tempo dall'ultimo passaggio sul traguardo raggiunge il **Tempo min. sosta ai pit** e il carburante è minore o uguale alla **Riserva minima ai pit**. L'indicatore del carburante diventa ciano e mostra **PIT**.
* Al **Tempo min. sosta ai pit**, il valore diminuisce prima del carburante necessario per un giro di guida. Poi il valore aumenta fino al **Tempo max. sosta ai pit**. A quel punto il serbatoio è pieno.
* Quando il veicolo taglia il traguardo, mantiene il valore mostrato sul display.
* Se il veicolo non taglia il traguardo prima del **Tempo max. sosta ai pit**, il sistema non aggiunge carburante. Il display mostra di nuovo il livello di carburante precedente alla sosta.
* Il tempo sul giro include il tempo necessario per guidare dal box fino al traguardo. Pertanto, uscire dal box prima che il display mostri 100%.
* Anche un veicolo che si ferma in pista (ad esempio dopo un'uscita di corsia) mostra **PIT** se il carburante è minore o uguale alla **Riserva minima ai pit**. Se questo veicolo taglia il traguardo nella finestra di pit, riceve carburante.
* Se si mette in pausa la gara durante una sosta ai pit, il display si ferma. La telecamera continua a cronometrare il giro. Pertanto, il carburante al traguardo può essere diverso dal valore mostrato sul display.

---

## 5. Comportamento a Carburante Esaurito

Quando il livello di carburante scende a zero:
* La corsia riceve lo stato **BANDIERA NERA** (BLACK).
* In base alla regola predefinita `DO_NOT_COUNT_LAPS`, i passaggi successivi sul traguardo vengono scartati e non contano per la classifica finché l'auto non effettua un pit stop.

---

## 6. Schermate di Telemetria e Interfaccia Utente

* **Gara Attiva (`ActiveRaceView`)**:
  - Ogni riga di corsia attiva mostra una colonna o un badge carburante con barra di avanzamento e percentuale.
  - Durante una sosta ai pit, l'indicatore diventa ciano e mostra **PIT** mentre il livello di carburante sale. Questo avviene per le soste rilevate da sensori, le soste in modalità Demo e le soste con la telecamera del Lap Counter (vedere la Sezione 4).
  - La classifica verticale mostra un badge ⛽ con la percentuale carburante di ogni pilota.
* **Vista Corsia Singola (`ActiveLaneView`)**:
  - Mostra un riquadro dedicato al carburante con barra di avanzamento.
  - Visualizza il livello attuale e la percentuale rispetto alla capacità totale.
  - Indicatori cromatici: **Verde** (> 40%), **Giallo** (15%–40%), **Rosso** (≤ 15%) e **Ciano** durante una sosta ai pit.
  - Durante una sosta ai pit, il riquadro carburante mostra **PIT** e il livello di carburante aumenta in tempo reale.
  - Mostra la stima dei giri rimanenti in base al consumo recente.
* **Classifica Leaderboard (`ActiveLeaderboardView`)**:
  - Le schede pilota complete mostrano un indicatore dedicato con la percentuale di carburante.
  - Le schede compatte mostrano l'icona ⛽ con la percentuale di carburante.
