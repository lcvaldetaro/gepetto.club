# 🏁 Setup Gare (`Setup -> Gare`)

La schermata **Setup Gare** consente di definire modelli riutilizzabili di regolamenti, sistemi di punteggio, parametri di cronometraggio e rotazioni delle manche. Durante la creazione o la modifica di un formato (+ Aggiungi Formato), le opzioni sono organizzate in tre schede: **Generale**, **Tempo & Giri** e **Punteggio & Regole**.

---

## 1. Impostazioni Generali (`Scheda 1`)

* **Nome Formato**: Nome descrittivo del modello di gara (es.: *"Club GT3 20 Giri"*, *"Qualifiche a Tempo 3 Minuti"*).
* **Pista di Riferimento**: Seleziona la pista associata a questo formato, definendo il numero di corsie fisiche (da 1 a 8 corsie) e le proprietà del tracciato.
* **Sessione di Prove**: Se attivata, la gara si svolge come sessione di prove libere non valida per la classifica a punti del campionato.

### Stili di Rotazione delle Manche
Le rotazioni determinano la distribuzione dei piloti nelle manche e l'assegnazione alle corsie fisiche della pista. Race Director supporta **9 meccanismi di rotazione**:

1. **Round Robin (`RoundRobin`)**:
   * **Funzionamento**: Il formato standard ed equo. Ogni pilota gareggia in sequenza su tutte le corsie della pista (1 → 2 → 3 → ... fino a 8 corsie).
   * **Turni di riposo**: Quando i piloti superano le corsie, si alternano nei turni di sosta con una rotazione ciclica bilanciata.
   * **Ideale per**: Gare di club competitive e campionati ufficiali in cui tutti i partecipanti devono guidare su ogni corsia.

2. **Friendly Round Robin (`FriendlyRoundRobin`)**:
   * **Funzionamento**: Formato sociale per gare con più piloti che corsie. Inverte l'ordine dei piloti a riposo per evitare pause consecutive e diversificare gli avversari diretti.
   * **Ideale per**: Gare amatoriali, serate di club ed eventi con piloti di vario livello.

3. **European Round Robin (`EuropeanRoundRobin`)**:
   * **Funzionamento**: Rotazione alternata secondo le consuetudini dei club slot europei. I piloti alternano corsie dispari in ordine crescente e corsie pari in ordine decrescente (es.: 1 → 3 → 4 → 2 su 4 corsie; 1 → 3 → 5 → 6 → 4 → 2 su 6 corsie).
   * **Ideale per**: Transizioni più morbide tra corsie interne, esterne e centrali.

4. **Manche Singola (`SingleHeat`)**:
   * **Funzionamento**: Formato a eliminazione o sprint secco. I piloti sono divisi equamente tra le manche e ciascuno disputa **esattamente una** manche.
   * **Ideale per**: Sprint veloci, batterie eliminatorie e finali dirette.

5. **Manche Singola Solo (`SingleHeatSolo`)**:
   * **Funzionamento**: Prova a cronometro individuale o qualifica. Viene generata una manche per pilota su una corsia specifica (**Solo Lane Index**). Le altre corsie restano libere.
   * **Ideale per**: Qualifiche su corsia singola, prove di velocità massima e messa a punto delle vetture.

6. **Manche Singola Solo - Tutte le Corsie (`SingleHeatSoloAllLanes`)**:
   * **Funzionamento**: Prova individuale in cui il pilota è assegnato a **tutte le corsie contemporaneamente**. I giri vengono conteggiati su qualsiasi sensore oltrepassato.
   * **Ideale per**: Prove libere, calibrazione dei sensori e collaudo del tracciato.

7. **Manche Singola Solo - Tutte le Corsie Cumulativo (`SingleHeatSoloAllLanesAccumulate`)**:
   * **Funzionamento**: Come *Tutte le Corsie*, ma giri e tempi si accumulano progressivamente nel corso di sessioni successive.
   * **Ideale per**: Sfide di resistenza individuali a tappe e prove cronometrate cumulative.

8. **Sequenza Personalizzata (Round Robin) (`CustomRoundRobin`)**:
   * **Funzionamento**: Rotazione ciclica che segue un ordine fisico di corsie personalizzato (es.: 1 → 3 → 2 → 4) con supporto per turni di riposo pianificati (`0`) per i commissari.
   * **Editor**: Costruttore visuale interattivo per ordinare le corsie, con salvataggio e caricamento di schemi predefiniti.
   * **Ideale per**: Club con progressioni speciali o turni di commissari obbligatori.

9. **Matrice Personalizzata (Tabella Partecipanti) (`Custom`)**:
   * **Funzionamento**: Utilizza tabelle preconfigurate (regolamenti USRA, ISRA o tabelle di club) con assegnazioni esatte manche per manche in base al numero di partecipanti.
   * **Editor**: Selezione di tabelle corrispondenti al numero di corsie e accesso all'editor matriciale in Rotazioni Personalizzate.
   * **Ideale per**: Campionati ufficiali con griglie e normative vincolanti.

---

## 2. Tempo & Giri (`Scheda 2`)

Configura le condizioni di termine delle manche, la gestione dell'alimentazione elettrica e la classifica di ogni manche.

### Metodo di Conclusione della Manche
* 🏁 **A Giri (`Lap`)**: La manche termina quando un pilota completa il numero di giri prestabilito.
* ⏱ **A Tempo (`Timed`)**: La manche dura un conto alla rovescia prefissato in secondi.

### Valore di Conclusione (Giri / Durata)
* **Numero di Giri** (A Giri): Giri necessari per completare la manche (es.: `15` giri).
* **Durata Gara** (A Tempo): Tempo totale di gara in secondi (es.: `180` secondi = 3 minuti). L'editor mostra in tempo reale la durata formattata in minuti e secondi.

### Giri Frazionari Finali (Fractional Last Laps)
Determina come vengono conteggiati i giri incompleti e se le vetture inseguitrici possono completare il giro in corso. Utilizza il sistema unificato a 3 interruttori di Lap Counter:

* **Giri Frazionari Finali** (Interruttore):
  - **DISATTIVATO**: Giri parziali disattivati. Contano solo i giri completati prima del traguardo. La corrente viene staccata immediatamente su tutte le corsie.
  - **ATTIVATO**: I giri incompleti vengono accreditati come frazioni decimali (0..99 centesimi).
* **Calcolo Automatico** (Interruttore, visibile se Giri Frazionari Finali è ATTIVATO):
  - **DISATTIVATO (Inserimento Manuale)**: La corrente viene staccata immediatamente a fine manche. Si apre una finestra di dialogo con pulsanti `-10 / -1 / +1 / +10` (0..99) su tutti gli schermi di Race Director e Lap Counter per inserire le posizioni.
  - **ATTIVATO (Automatico)**: Il sistema calcola automaticamente le frazioni dai dati cronometrici.
* **Consenti di Finire (Allow Finish)** (Interruttore, visibile se Calcolo Automatico è ATTIVATO):
  - **DISATTIVATO (Arresto Immediato)**: Corrente staccata all'istante. Le frazioni vengono stimate in base al giro medio.
  - **ATTIVATO (Completa Giro in Corso)**: La corrente resta attiva sotto bandiera a scacchi finché ciascuna auto non taglia il traguardo un'ulteriore volta.

### Classifica di Manche & Spareggi
* **Metodo di Classifica di Manche**: Criterio per ordinare i piloti all'interno della manche:
  * `LAP_COUNT`: Per numero di giri completati (dal più alto al più basso).
  * `FASTEST_LAP`: Per il miglior giro veloce segnato nella manche (tempo più basso).
  * `TOTAL_TIME`: Per tempo totale di gara trascorso.
* **Spareggio di Manche**: Criterio adottato in caso di parità:
  * `FASTEST_LAP_TIME`: Prevale il giro singolo più veloce.
  * `MEDIAN_LAP_TIME`: Prevale il giro mediano (insensibile a uscite di pista isolate).
  * `AVERAGE_LAP_TIME`: Prevale la media sul giro dell'intera manche.

---

## 3. Punteggio & Regole (`Scheda 3`)

Configura il calcolo della classifica generale dell'evento, le manche scartate e le regole di cronometraggio hardware.

### Classifica Generale
* **Metodo di Classifica Generale**: Determina come vengono aggregati i risultati di tutte le manche per la classifica finale:
  * `LAP_COUNT`: Somma complessiva dei giri di tutte le manche.
  * `FASTEST_LAP`: Giro più veloce assoluto segnato nell'intera gara.
  * `TOTAL_TIME`: Tempo totale cumulativo di gara.
  * `AVERAGE_LAP`: Media generale dei tempi sul giro delle manche valide.
* **Spareggio Generale**: Criterio di spareggio per la classifica finale (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME` o `AVERAGE_LAP_TIME`).
* **Manche Scartate (Dropped Heats)**: Numero di manche con punteggio peggiore escluse per ciascun pilota nel calcolo complessivo (es.: `1` peggior manche scartata).

### Regole di Cronometraggio e Partenza (Secondi)
* **Giro Minimo (s)**: Filtro antirimbalzo per sensori (es.: `2,0` s). Qualsiasi rilevamento inferiore a questa soglia viene respinto (disturbo elettrico o riflesso ottico).
* **Tempo di Partenza (s)**: Durata del conto alla rovescia in secondi dall'avvio alla bandiera verde (es.: `5,0` s).
* **Casualità di Partenza (s)**: Variazione casuale massima aggiunta al conto alla rovescia (es.: `2,0` s) per prevenire false partenze.
* **Tempo di Ripartenza (s)**: Durata del conto alla rovescia alla ripresa dopo una pausa o interruzione (es.: `3,0` s).
* **Casualità di Ripartenza (s)**: Variazione casuale massima nella ripartenza.
* **Passaggio Automatico (Auto Advance) (s)**: Tempo di pausa tra le manche. Se maggiore di `0`, il sistema avanza automaticamente alla manche successiva e avvia la procedura di partenza allo scadere dell'intervallo.

### Simulazione carburante e pit stop
Simula il consumo di carburante e le soste ai pit stop per gare analogiche.
* **Abilita simulazione carburante**: Attiva o disattiva la simulazione di carburante per la gara.
* **Capacità serbatoio (unità)**: Quantità massima di carburante contenibile dal veicolo (predefinito: `100.0`).
* **Tempo giro di rif. (sec)**: Tempo sul giro di riferimento che consuma esattamente il tasso di consumo stabilito (predefinito: `6.0`).
* **Consumo giro di rif. (unità)**: Carburante consumato nel giro di riferimento (predefinito: `4.0`). Giri più veloci comportano un consumo maggiore.
* **Riserva minima ai pit (unità)**: Livello massimo di carburante che consente la sosta ai pit (predefinito: `25.0`). Nessun pit stop è consentito al di sopra di questo livello.
* **Tempo min. sosta ai pit (sec)**: Tempo minimo sul giro per registrare una sosta ai pit (predefinito: `10.0`).
* **Tempo max. sosta ai pit (sec)**: Tempo sul giro che garantisce il pieno completo al 100% (predefinito: `16.0`). Giri più lenti sono considerati uscite di pista e non riforniscono carburante.
* **Rilevamento telecamera**: Sulle piste con telecamera Lap Counter, i pit stop vengono rilevati automaticamente quando il tempo sul giro rientra nell'intervallo stabilito. Durante la sosta ai pit, gli indicatori di carburante mostrano il rifornimento in tempo reale. Consultare la guida **Carburante e Pit Stop**.

