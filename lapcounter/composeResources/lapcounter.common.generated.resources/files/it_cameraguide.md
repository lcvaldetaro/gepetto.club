# Guida alla Configurazione della Fotocamera & Rilevamento Ottico

Il **Gepetto Slot Car Lap Counter** trasforma i passaggi rilevati dalla fotocamera del tuo dispositivo in un cronometraggio e conteggio giri di massima precisione. Segui questa guida per una configurazione ottimale.

---

## 1. Posizionamento e Orientamento della Fotocamera

* **Montaggio**: Posiziona lo smartphone (o webcam USB del PC) sopra la linea di partenza/arrivo (ad esempio su un ponte), puntando dritto verso il basso sulle corsie.
* **Orientamento**: Posiziona il dispositivo in modalità **orizzontale (landscape)** per inquadrare tutte le corsie in modo uniforme.
* **Illuminazione**: Assicura un'illuminazione brillante, costante e priva di sfarfallii sulla zona del traguardo. Evita luci angolate che proiettano ombre lunghe sulle corsie adiacenti.

---

## 2. Posizionamento delle Zone di Rilevamento (Movimento Libero)

Nella schermata Fotocamera, vedrai dei rettangoli gialli numerati per ciascuna corsia attiva: sono le **Zone di Rilevamento**.

* **Movimento Libero**: Le zone possono essere trascinate **liberamente su tutto lo schermo** -- sia orizzontalmente tra le corsie che verticalmente lungo la pista. Non sono vincolate a corsie rigide.
* **Allineamento**: Tocca e trascina ogni zona posizionandola esattamente sopra la rispettiva fessura della corsia.
* **Traguardi Sfalsati**: Se la pista presenta traguardi in curva o sfalsati, fai scorrere ogni zona lungo la corsia per allinearla con precisione.

---

## 3. Regolazione dell'Altezza della Zona (Controllo Uniforme a Passi)

* **Chip di Regolazione Altezza**: Posizionato direttamente sulla schermata della fotocamera (`📐 Altezza: [ − ] 20% [ + ]`).
* **Regolazione Uniforme**: Toccando `+` o `−` si modifica l'altezza di **tutte le zone di rilevamento contemporaneamente** a passi del 2% (dal 10% al 60%). Tutte le corsie mantengono sempre esattamente la stessa altezza uniforme.
* **Ancoraggio Centrale**: Durante il ridimensionamento, il riquadro di ciascuna corsia si espande o si contrae attorno al proprio centro, preservando qualsiasi sfalsamento verticale o inclinazione prospettica lungo la pista.
* **Consiglio**: Mantieni la zona abbastanza estesa da intercettare le auto veloci senza invadere elementi estranei della pista. L'altezza predefinita del 20% è ideale per la grande maggioranza delle piste.

---

## 4. Controllo della Sensibilità di Rilevamento (Regolazione a Passi)

Puoi regolare la sensibilità di rilevamento direttamente sulla schermata della fotocamera usando il **Chip della Sensibilità** (`⚡ Sensibilità: [ − ] 10% [ + ]`), con valori compresi tra il **3% e il 40%** (predefinito è **10%**).

* **Regolazione Graduale sulla Fotocamera**: Tocca `+` o `−` per regolare la sensibilità con precisione a passi dell'**1%**. I pulsanti presentano ampie aree di tocco per facilitare la pressione sia su dispositivi mobili che su desktop.
* **Salvataggio Automatico**: Qualsiasi modifica alla sensibilità viene salvata immediatamente e mantenuta nelle sessioni successive.
* **Numero Minore = Più Sensibile**:
  * Percentuali basse (es.: **3% - 8%**) rilevano minime variazioni di contrasto nei pixel.
  * Percentuali alte (es.: **15% - 30%**) richiedono variazioni visive più evidenti.
* **Consigli di Calibrazione**:
  * **Aumentare la Sensibilità (% più bassa)**: Se le auto attraversano il traguardo senza conteggio (auto molto veloci o con livree simili al fondo pista).
  * **Ridurre la Sensibilità (% più alta)**: In caso di giri fantasma causati da ombre in movimento, vibrazioni o cambi di luce ambientale.
* Inizia con il valore predefinito **10%**, fai alcuni giri di prova e regola di conseguenza.

---

## 5. Ripristino delle Impostazioni di Rilevamento

Se desideri ripristinare la configurazione di rilevamento della fotocamera ai valori predefiniti:
* **Pulsante Ripristina Rilevamento e Conferma**: Tocca il pulsante **Ripristina Rilevamento** (↺) nella barra delle azioni mobile inferiore. Apparirà una finestra di dialogo di conferma (*«Sei sicuro di voler ripristinare il rilevamento? Tutte le zone di rilevamento, l'altezza e la sensibilità torneranno alle impostazioni predefinite.»*).
* **Cosa Viene Ripristinato**:
  * Tutte le zone di rilevamento tornano alle rispettive posizioni centrali predefinite.
  * L'altezza delle zone viene reimpostata al valore predefinito del **20%**.
  * La sensibilità di rilevamento torna al valore predefinito del **10%**.
  * L'immagine di riferimento iniziale (sfondo base) viene cancellata per consentire una calibrazione pulita.
* Solo confermando con **Ripristina Rilevamento** le impostazioni verranno ripristinate, evitando azzeramenti accidentali durante un evento di gara.

---

## 6. Acquisizione dell'Immagine di Riferimento ("Scatta") & Inizio Gara

La fotocamera rileva le auto confrontando i fotogrammi live con una foto di riferimento della pista libera (il **Riferimento Base**).

1. **Pista Libera**: Rimuovi tutte le auto, controller e mani dall'inquadratura.
2. **Premi Scatta**: Tocca l'icona della fotocamera (**Scatta**) nella barra inferiore.
3. **Conferma**: Sentirai il suono dell'otturatore e l'icona mostrerà la bandiera **Prima della partenza** (rossa per impostazione predefinita), indicando che il sistema è calibrato e pronto alla partenza.
4. **Partenza Gara**: Tocca la bandiera (o premi Avvia da un dispositivo Steward collegato) per avviare il conto alla rovescia di 5 secondi. Al termine, la gara inizia e l'icona mostra la bandiera **In gara** (verde per impostazione predefinita).
5. **Conclusione della Manche**: Al completamento dei giri o del tempo stabilito, la manche termina automaticamente e la bandiera mostra la **Bandiera a Scacchi**.

---

## 7. Direzione Gara nella Fotocamera & Interruzioni (Pausa / Ripresa)

Puoi gestire la gara direttamente sul dispositivo con la fotocamera senza necessità di un secondo dispositivo Steward:

* **Pannello Direzione Gara**: Tocca il pulsante **Direzione Gara** per visualizzare il pannello di telemetria live con posizioni dei piloti, giri completati e tempi sul giro in tempo reale.
* **Interruzione Gara / Track Call (Pausa)**: Se un'auto esce di pista o si verifica un problema, tocca l'icona del **Pulsante di Accensione** (Power).
  * Il rilevamento ottico dei giri si interrompe all'istante.
  * Se è configurato un relè presa smart (es. Shelly), la corrente della pista viene staccata immediatamente.
  * Il tempo di gara trascorso viene congelato e tutti i giri e posizioni dei piloti vengono preservati.
  * La manche **non** viene terminata prematuramente.
* **Ripresa della Gara**: Tocca nuovamente il pulsante di accensione per riprendere. Inizierà un conto alla rovescia di 5 secondi con segnali acustici. A 0 secondi, la corrente alla pista viene riattivata, il rilevamento ottico riparte e la gara prosegue fluidamente dall'esatto istante in cui era stata sospesa.

---

## 8. Pulsante "Azzera Giri" & Conferma di Sicurezza

* **Pulsante Azzera Giri**: Situato nella barra delle azioni mobile inferiore, il pulsante **Azzera Giri** consente di cancellare tutti i dati della gara e ricominciare da capo.
* **Protezione da Tocchi Accidentali**: Toccando "Azzera Giri", viene visualizzata una finestra di dialogo di conferma che richiede: *«Sei sicuro di voler cancellare i giri correnti? Tutti i giri e i dati della gara verranno reimpostati.»*
* Solo confermando con **Azzera Giri** i giri, le manche e le classifiche verranno azzerati, evitando la perdita accidentale di dati durante un evento.

---

## 9. Zoom della Fotocamera, Rilevamento Movimento & Ricalibrazione

* **Inquadratura**: Puoi usare il pinch-to-zoom per regolare l'inquadratura sulle corsie.
* **Rilevamento Automatico del Movimento**: L'applicazione monitora costantemente la stabilità della fotocamera. Se il supporto viene urtato, spostato o subisce forti vibrazioni, appare un banner di avviso a schermo e il riferimento base ottico viene azzerato automaticamente.
* **Ricalibrazione**: Ogniqualvolta il riferimento base viene cancellato (per movimento o regolazione zoom), assicurati che la pista sia libera e tocca **Scatta** per catturare un nuovo riferimento prima di correre.

---

## 10. Attivazione e Disattivazione Corsie (Isolamento delle Corsie)

Puoi configurare le gare utilizzando solo una parte delle corsie fisiche della tua pista (ad esempio, disputare una gara a 3 auto su una pista a 4 corsie o disattivare una corsia con problemi):

* **Attiva/Disattiva Corsie**: Nella schermata di **Impostazione Gara** (🏁), tocca qualsiasi cerchio numerato di corsia per attivarla (pieno) o disattivarla (oscurato).
* **Rotazione Equa e Automatica**: I piloti ruotano esclusivamente tra le corsie attive. Alle corsie disattivate non viene mai assegnato alcun pilota in nessuna manche.
* **Isolamento del Rilevamento Ottico**: Il rilevatore ottico della fotocamera ignora automaticamente qualsiasi movimento o variazione sulle corsie disattivate. Le auto che transitano sulle corsie spente **non** accumuleranno giri, non emetteranno suoni e non concluderanno prematuramente la manche.
* **Indicazione Visiva**: Nella schermata della Fotocamera, le corsie inattive appaiono oscurate nell'intestazione in alto con `"-"` per nome pilota e giri. Vengono inoltre escluse dal foglio di telemetria live.
* **Persistenza Immediata**: La configurazione delle corsie viene salvata all'istante e si conserva durante la selezione dei piloti con nome o anonimi e nel passaggio tra le schermate.
