# Giri Finali Frazionati: Punteggio Preciso per Tutti i Piloti

Nelle gare tradizionali di slot car, quando il vincitore taglia il traguardo o scade il tempo della manche, la manche termina immediatamente. In quel momento, gli altri piloti si trovano solitamente a metà del loro giro. Alla fine di una manche a tempo, anche il leader si trova solitamente a metà del suo giro. Senza i giri frazionati, non ricevono alcun riconoscimento per quel giro incompleto.

La funzione **Giri Finali Frazionati** risolve questo problema calcolando o registrando la porzione incompleta dell'ultimo giro di ogni auto idonea come percentuale (da 0% a 99% a scaglioni dell'1% in centesimi di giro), assegnando totali di giri effettivi come **9.58 giri** o **9.5 giri**.

Le auto idonee sono le auto delle corsie attive:
* **Manche a giri**: Tutte le auto, tranne il vincitore. Il vincitore ha completato tutti i giri della manche.
* **Manche a tempo**: Tutte le auto, compreso il leader.

---

## ⚙️ Opzioni di Configurazione Pista

È possibile configurare i giri frazionati nella **Configurazione Pista**. Tre opzioni operano insieme secondo una gerarchia dipendente:

1. **Giri Finali Frazionati** (Predefinito: **DISATTIVATO**)
   * L'interruttore principale della funzionalità.
   * Quando è **DISATTIVATO**, viene utilizzato il tradizionale conteggio dei giri interi, esattamente come prima. Entrambe le opzioni subordinate sottostanti rimangono disabilitate e inattive.
   * Quando è **ATTIVATO**, i giri frazionati sono attivi per tutte le auto idonee.

2. **Calcolo Automatico** (Predefinito: **DISATTIVATO**)
   * *Abilitato solo quando Giri Finali Frazionati è ATTIVATO.*
   * Quando è **ATTIVATO**, Lap Counter calcola automaticamente la percentuale del giro frazionario per ciascuna auto idonea in base alla selezione di **Consenti Arrivo**.
   * Quando è **DISATTIVATO**, l'opzione «Consenti Arrivo» è disabilitata. Alla fine di ogni manche, viene visualizzata una **finestra di dialogo manuale** che consente ai commissari di gara di assegnare le percentuali mediante pulsanti passo-passo `-10 / -1 / +1 / +10` (da 0% a 99%) in base alla posizione fisica delle auto sulla pista.

3. **Consenti Arrivo** (Predefinito: **DISATTIVATO**)
   * *Abilitato solo quando sia Giri Finali Frazionati sia Calcolo Automatico sono ATTIVATI.*
   * Determina la modalità del calcolo automatico:
   * Quando è **DISATTIVATO**, l'alimentazione della pista viene interrotta istantaneamente al termine della manche. La frazione viene calcolata dividendo il tempo di gara trascorso dal pilota in quel giro per il suo tempo medio sul giro.
   * Quando è **ATTIVATO**, la bandiera a scacchi segnala la fine della manche, ma l'alimentazione della pista rimane **ACCESA**. A ogni auto idonea è consentito completare l'ultimo giro (un solo passaggio al traguardo). In una manche a tempo, questo include il leader. La frazione viene calcolata dividendo il tempo trascorso prima della fine della manche per il tempo effettivo dell'ultimo giro. Quest'ultimo passaggio non aggiunge un giro completo.

---

## 🧮 Formule di Calcolo Automatico

Quando il Calcolo Automatico è **ATTIVATO**, la frazione viene calcolata in base alla selezione di **Consenti Arrivo**:
* **`racingTime`**: Il tempo in cui l'auto è stata attivamente in movimento sulla pista durante il suo giro incompleto prima della fine della manche. Eventuali interruzioni della pista (bandiera gialla / pausa) sono rigorosamente escluse da `racingTime`.
* **`avgLapTime`**: Il tempo medio sul giro calcolato su tutti i giri completati da quel pilota nella manche corrente.
* **`lapTime`**: Il tempo totale dell'ultimo giro una volta che l'auto taglia la linea del traguardo durante il periodo di arrivo.

La percentuale (**`pct`**) viene calcolata nel modo seguente (arrotondata per difetto al centesimo di giro più vicino, 1% o 0..99):

### 1. Consenti Arrivo è DISATTIVATO (Calcolo su Giro Medio)
```
Percentuale = (racingTime / avgLapTime) × 100%
```

* **Esempio**: Se il tempo medio di un pilota è di 10,0 secondi e aveva gareggiato per 5,8 secondi nel suo ultimo giro al termine della manche:
  * Proporzione = 5,8 s / 10,0 s = 0,58
  * Percentuale = **58%** (0,58 giri)
* Se il pilota aveva 9 giri completati, il suo punteggio effettivo finale sarà di **9.58 giri**.

### 2. Consenti Arrivo è ATTIVATO (Calcolo su Giro Finale Effettivo)
```
Percentuale = (racingTime / lapTime) × 100%
```

* **Esempio**: La manche termina e la corrente alla pista rimane attiva. Un'auto era in corsa da 5,8 secondi nel suo ultimo giro al termine della manche. Prosegue e taglia il traguardo con un tempo totale di 10,0 secondi:
  * Proporzione = 5,8 s / 10,0 s = 0,58
  * Percentuale = **58%** (0,58 giri)
* Ogni vettura viene conteggiata una sola volta durante il periodo di arrivo. Questo passaggio dà solo la frazione. Non aggiunge un giro completo, e l'app non aggiunge il suo tempo al **Tempo Totale** del pilota.
* Quando tutte le auto idonee hanno tagliato il traguardo (o dopo un timeout di sicurezza), la pista viene disattivata e i risultati vengono consolidati.
* Il timeout di sicurezza inizia alla fine della manche. È uguale al tempo massimo sul giro della pista, con un minimo di 20 secondi.
* Per terminare il periodo di arrivo prima del timeout, tocca l'icona del **Pulsante di Accensione**. Le auto che non hanno tagliato il traguardo ricevono **0%**.

### Misure di Sicurezza
Quando **Consenti Arrivo** è **DISATTIVATO**:
* **Auto Ferma o Uscita di Pista**: Se `racingTime` raggiunge o supera il Tempo Massimo sul Giro impostato per la pista, o se la proporzione è maggiore o uguale a 1,0, il giro frazionato viene riportato in sicurezza a **0%**.
* **Nessun Giro Completato**: Se un pilota non ha completato alcun giro intero, la frazione predefinita è **0%**.

Quando **Consenti Arrivo** è **ATTIVATO**:
* **Ultimo Giro Lento**: Se `lapTime` supera il Tempo Massimo sul Giro impostato per la pista, il giro frazionato è **0%**.
* **Nessun Passaggio Dopo la Manche**: Se l'auto non taglia il traguardo prima della fine del timeout di sicurezza, il giro frazionato è **0%**.
* **Nessun Passaggio Durante la Manche**: Se l'auto non ha mai tagliato il traguardo durante la manche, il giro frazionato è **0%** e l'app non attende questa auto. Un giro completo non è necessario. Basta un passaggio durante la manche.

---

## 📝 Modalità di Inserimento Manuale (Calcolo Automatico DISATTIVATO)

Quando il Calcolo Automatico è **DISATTIVATO**, i commissari di gara registrano manualmente le posizioni delle auto:

1. **Interruzione Immediata Pista**: L'alimentazione alla pista viene interrotta all'istante al termine della manche.
2. **Dialogo dei Giri Frazionati**: Si apre un popup sulle schermate Fotocamera e Commissario con l'elenco delle corsie delle auto idonee, nomi dei piloti, colori corsia e giri completati. In una manche a tempo, mostra tutte le corsie attive.
3. **Regolazione Passo-Passo**: Gli addetti regolano la percentuale (**da 0% a 99%**) usando i tasti passo-passo `-10 / -1 / +1 / +10`.
4. **Conferma di Sicurezza**: Toccando «Ignora» o chiudendo la finestra compare una richiesta di conferma:
   > *«Sei sicuro di non voler aggiungere giri frazionati alle corsie che non hanno vinto?»*

   In una manche a tempo, il messaggio è:
   > *«Sei sicuro di non voler aggiungere giri frazionati?»*

   Questo garantisce che i risultati di gara non vadano persi per errore.

---

## 🏆 Visualizzazione Risultati e Classifica

* **Giri Effettivi**: I giri frazionati sono mostrati con notazione decimale: es. **9.58** (per 9 giri + 58%), **9.5** (per 9 giri + 50%) o **9** (se il giro frazionato è 0%).
* **Risultato della Manche**: L'app ordina i piloti in base ai giri effettivi nella manche, fino al centesimo di giro (0.01 giri). Se due piloti hanno lo stesso totale, è davanti il pilota che ha completato per primo quel numero di giri completi.
* **Classifica Generale**: Per ogni pilota, l'app somma i giri effettivi di tutte le manche. Il pilota con il totale più alto è primo. Le posizioni nelle manche non danno punti. Contano solo i giri. La schermata **Risultati Gara** e il **Tabellone** mostrano la classifica generale.
* **Parità nella Classifica Generale**: Se due piloti hanno lo stesso totale, fino al centesimo di giro, è davanti il pilota con il **Tempo Totale** più basso.
* **Tempo Totale**: La somma dei tempi di tutti i giri completi che l'app ha contato per il pilota, in tutte le manche. In ogni manche, il tempo inizia quando l'auto taglia la linea per la prima volta, non al segnale di partenza. Non include l'ultimo giro parziale.
* **Giri Finali Frazionati DISATTIVATO**: Queste regole valgono comunque. I totali contengono allora solo giri completi.

---

## 🔗 Integrazione con Race Director

Quando **Race Director** è connesso:
* Race Director sincronizza automaticamente le opzioni frazionate della pista all'avvio della gara.
* La fotocamera mantiene queste impostazioni anche dopo la disconnessione.
* Quando Race Director controlla la gara, Race Director invia i risultati delle manche al Lap Counter. La schermata **Risultati Gara** e il **Tabellone** calcolano la classifica da questi risultati, secondo le regole di questa guida.
* Il tabellone **Race Director** mostra la classifica calcolata da Race Director. Se Race Director usa regole di classifica diverse, le due classifiche possono essere diverse.
