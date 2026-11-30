# Novità in Gepetto Slot Car Lap Counter

Benvenuto all'aggiornamento più recente! Presentiamo l'app complementare Race Director Race Management System (RMS), insieme a miglioramenti al controllo da telecomando su TV, giri frazionati, avvisi di tempo, bandiere personalizzabili, interruttori smart e controlli della fotocamera. Ecco tutte le novità:

---

## 🏁 Race Director: App Complementare per la Gestione delle Gare (RMS)
* **Gestione Completa delle Gare**: Gepetto Race Director è il sistema ufficiale di gestione gare (RMS) complementare per la fotocamera del Lap Counter.
* **Sincronizzazione Automatica con la Fotocamera**: Race Director si collega direttamente alla fotocamera del Lap Counter tramite la rete Wi-Fi locale. La fotocamera garantisce il rilevamento ottico e il cronometraggio dei giri, mentre Race Director gestisce regole di gara, assegnazione delle corsie e classifiche.
* **Rotazioni Avanzate dei Piloti**: Organizza gare multi-pilota con rotazione automatica su tutte le corsie, inclusi Round Robin, Round Robin Europeo, Round Robin Amichevole e schemi personalizzati.
* **Campionati e Database**: Gestisci piloti, squadre, classifiche stagionali, campionati a punti e storico dettagliato delle gare con esportazione in Excel e CSV.
* **Telemetria in Tempo Reale e Tabelloni per Spettatori**: Trasmetti classifiche in tempo reale e telemetria su TV, tablet, computer e browser web nella rete locale.
* **Disponibile Ora**: Installa sui dispositivi Android da Google Play, oppure eseguilo su Computer (macOS e Windows). Consulta il banner di Race Director nella schermata iniziale per saperne di più!

---

## 📺 Controllo Gara con Telecomando su Android TV e Tabellone Interattivo
* **Controllo Completo da Telecomando**: Avvia manche e dichiara interruzioni direttamente dal telecomando della tua Android TV o Fire TV nella schermata Tabellone.
* **Tasti Play e Pausa**: Premi Play per avviare il conto alla rovescia di 5 secondi; premi Pausa o Stop per interrompere la gara con distacco dell'alimentazione pista.
* **Tasto Multifunzione Intelligente**: I telecomandi con tasto unico Play/Pausa avviano da fermi, interrompono in corsa, riprendono in pausa e annullano conti alla rovescia.
* **Scorciatoie Rapide per Azzera e Foto**: Riavvolgi (<<) per azzerare la manche e Avanzamento Rapido (>>) per scattare una nuova foto di riferimento a gara ferma.
* **Barra D-Pad Universale**: I telecomandi compatti senza tasti multimediali (come Chromecast con Google TV) possono selezionare Avvia/Interrompi, Azzera e Foto tramite D-Pad Giù.
* **Banner di Interruzione Visibile**: Un banner giallo ad alta visibilità "INTERRUZIONE GARA" compare sul Tabellone per segnalare ogni neutralizzazione.
* **Annunci Vocali Localizzati**: Ascolta avvisi parlati in italiano, inglese, portoghese, spagnolo, tedesco o francese.
* **Nuova Scheda "TV" nella Guida**: Consulta la nuova scheda "TV" nella Guida Utente per le istruzioni complete sul telecomando.

---

## 📷 Principali Innovazioni Fotocamera e Direzione Gara

### 1. Giri Finali Frazionati: Punteggio Preciso per Tutti i Piloti
* **Risoluzione al centesimo di giro**: I piloti ricevono ora il riconoscimento per la porzione incompleta del loro ultimo giro, calcolata e mostrata con la precisione del centesimo di giro (risoluzione a 1/100 di giro, dallo 0% al 99%), producendo risultati esatti come **9.58 giri**. In una manche a giri, questo vale per tutti i piloti tranne il vincitore. In una manche a tempo, vale per tutti i piloti, compreso il leader.
* **Calcolo automatico o inserimento manuale**: Abilita **Giri Finali Frazionati** in **Configurazione Pista** per calcolare le frazioni automaticamente (con o senza l'opzione **Consenti Arrivo**) o assegnarle tramite i pulsanti passo-passo `-10 / -1 / +1 / +10` (da 0 a 99) nella finestra di dialogo a fine manche.
* **Classifica**: La classifica generale e i tabelloni ordinano i piloti in base al totale dei giri di tutte le manche, al centesimo di giro. Se due piloti hanno lo stesso totale, è davanti il pilota con il tempo totale più basso. Quando Race Director controlla la gara, il tabellone **Race Director** mostra la classifica di Race Director, che può usare regole di classifica diverse.
* **Guida dedicata**: Consulta la scheda **Giri Frazionati** nella Guida Utente per tutti i dettagli, le formule di calcolo e le regole di classifica.

---

### 2. Annuncio Vocale Personalizzato del Tempo Rimanente per Manche a Tempo
* **Avviso Sonoro Anticipato**: Quando si disputano manche a tempo (`HeatType.TIME`), l'app ora annuncia a voce il tempo rimanente (es. *"Mancano 30 secondi!"* oppure *"Manca 1 minuto!"*) prima che la manche finisca.
* **Granularità al Secondo e Ampio Intervallo**: In **Configurazione Pista**, imposta qualsiasi valore in secondi (precisione al secondo fino a 10 minuti) o tocca uno dei chip di scelta rapida (`15s`, `30s`, `45s`, `60s`, `90s`, `120s` o `Disattivato` per disabilitarlo).
* **Attivazione nelle Impostazioni**: Un'opzione indipendente in **Impostazioni (⚙️) -> Notifiche Vocali -> Annuncio avviso fine manche** permette di silenziare l'avviso mantenendo attivi gli altri annunci vocali.
* **Sincronizzazione di Rete**: L'annuncio del tempo rimanente viene sincronizzato dal server della Fotocamera verso tutti gli schermi Commissario, Tabellone e Direzione Gara collegati.

---

### 3. Bandiere di Gara Personalizzabili e Gestione a 5 Stati
Ora puoi personalizzare i colori delle bandiere per tutti e cinque gli stati della manche (Prima della Partenza, In Gara, In Pausa, Ultimo Giro e Terminata) direttamente in **Configurazione Pista -> Bandiere di Gara**. Questo aggiornamento introduce il rilevamento automatico dell'«Ultimo Giro» con esposizione della bandiera bianca e annunci vocali per manche a giri e a tempo, grafica delle bandiere ad alto contrasto con contorno nero e sincronizzazione in tempo reale su Fotocamera, Direzione Gara, Commissario e Tabellone.

---

### 4. Integrazione con Presa Smart (Automazione Corrente Pista)
* **Supporto Dispositivi Shelly**: Compatibile con interruttori e prese smart Shelly di 1ª e 4ª Generazione (es. Shelly 1, Shelly Plus 1, Shelly Plug).
* **Configurazione Wi-Fi Semplice**: Installa la presa sulla rete Wi-Fi tramite l'app officiale Shelly e trova il relativo indirizzo IP locale direttamente nell'app.
* **Configurazione nell'App**: Inserisci l'indirizzo IP in **Impostazioni (⚙️) -> Interruttore Intelligente**, tocca **Testa Interruttore** e controlla lo stato online in tempo reale.
* **Automazione Completa di Gara**: La corrente alla pista si accende a 0 secondi del conto alla rovescia di partenza, si disattiva istantaneamente in pausa (Track Call) e viene tolta automaticamente al termine della manche.
* **Guida Dedicata nel Manuale**: Consulta la nuova scheda **Interruttore Intelligente** nella Guida Utente per istruzioni dettagliate.

---

### 5. Direzione Gara Integrata nella Fotocamera & Telemetria Live
* **Telemetria Diretta nella Fotocamera**: Tocca **Direzione Gara** direttamente nella schermata della fotocamera per aprire la classifica in tempo reale.
* **Classifica in Tempo Reale**: Monitora giri, tempi migliori e distacchi senza dover allestire un secondo dispositivo Commissario/Steward.

---

### 6. Regolazione Fine delle Zone di Rilevamento & Sensibilità
* **Altezza Uniforme a Passi**: Modifica l'altezza di tutte le zone contemporaneamente tramite il comando su schermo (`📐 Altezza: [ − ] 20% [ + ]`).
* **Regolazione della Sensibilità all'1%**: Imposta la sensibilità a passi precisi dell'1% (`⚡ Sensibilità: [ − ] 10% [ + ]`) per escludere giri fantasma o rilevare auto scure.
* **Posizionamento Libero**: Trascina liberamente le zone sullo schermo per allinearle con traguardi curvi o sfalsati.
* **Ripristina Rilevamento con Conferma di Sicurezza**: La barra inferiore offre il pulsante **Ripristina Rilevamento** (↺) protetto da una finestra di dialogo di conferma (*«Sei sicuro di voler ripristinare il rilevamento?»*), ripristinando in modo sicuro zone, altezza, sensibilità e sfondo di base senza rischio di tocchi involontari.

