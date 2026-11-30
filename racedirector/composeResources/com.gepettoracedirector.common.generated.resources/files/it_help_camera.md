# 📷 Utilizzo della Fotocamera Gepetto con Race Director

**Gepetto Race Director** funziona perfettamente come applicazione complementare di **Gepetto Slot Car Lap Counter**. L'app Lap Counter trasforma la fotocamera di un dispositivo (smartphone, tablet o PC con webcam USB) in un sensore ottico di cronometraggio, mentre Race Director gestisce i formati di gara, le rotazioni delle manche, i tabelloni e la telemetria in tempo reale.

---

## 🏗️ 1. Posizionamento Fisico della Fotocamera

1. **Posizionamento della Fotocamera**: Posiziona il dispositivo di ripresa (smartphone o PC con webcam USB sopraelevata) direttamente sopra la linea del traguardo, puntando verticalmente verso il basso sulle corsie.
2. **Illuminazione**: Assicurati che l'area di rilevamento sia illuminata in modo uniforme e senza ombre per garantire la massima precisione ottica.
3. **Avvio dell'App Fotocamera**: Apri l'app **Gepetto Slot Car Lap Counter** e attiva la modalità ponte fotocamera / cronometraggio ottico.

---

## 🌐 2. Connessione di Rete & Rilevamento

1. **Stessa Rete Locale**: Assicurati che entrambi i dispositivi (il computer con **Race Director** e il dispositivo con **Lap Counter**) siano connessi alla **stessa rete Wi-Fi** o sottorete locale. (Nota: se sia Lap Counter che Race Director vengono eseguiti su PC, possono essere eseguiti anche sullo stesso PC.)
2. **Rilevamento Automatico**: La fotocamera Lap Counter trasmette automaticamente la propria presenza sulla rete locale tramite mDNS e WebSockets ad alta velocità.

---

## 🛠️ 3. Configurazione della Fotocamera sul Tracciato

> **Suggerimento**: Il **tracciato predefinito** presente in Race Director è già preconfigurato per la **Fotocamera Gepetto** ed è pronto per l'uso (plug-and-play)! È sufficiente che entrambi i dispositivi siano connessi alla stessa rete locale.

Tuttavia, se desideri personalizzare le impostazioni, aggiungere ulteriori fotocamere o configurare un tracciato personalizzato:
1. Vai su **Setup -> Piste** in Race Director.
2. Seleziona il tracciato e fai clic su **Modifica Tracciato** (oppure creane uno nuovo con **`+ Aggiungi Tracciato`**).
3. Nella sezione **Interfaccia Cronometraggio Fotocamera**, fai clic su **`+ Fotocamera Gepetto`**.
4. Imposta il nome del servizio o lascia il valore predefinito per il rilevamento automatico.
5. Fai clic su **Salva Tracciato**.

---

## 🔍 4. Come Verificare la Connessione

Segui questi passaggi per verificare che Race Director e la Fotocamera Gepetto siano connessi:

1. **Inizializzare una Gara**:
   - Seleziona **Direzione Gara** (dal menu superiore su Desktop o dalla barra di navigazione su Mobile/Tablet).
   - Seleziona il tracciato configurato e aggiungi i piloti partecipanti.
   - Fai clic su **🏁 Inizializza Sessione di Gara**.
2. **Controlla la Barra degli Strumenti di Gara Attiva**:
   - All'apertura della schermata **Gara Attiva**, osserva il **Badge di Stato Fotocamera** nella barra superiore. L'icona verde o la dicitura `CONNECTED` indica che il collegamento WebSocket è attivo.
3. **Prova l'Acquisizione di Calibrazione (`📷 SNAP`)**:
   - Fai clic sul pulsante **`📷 SNAP`** nella barra degli strumenti.
   - Race Director invierà un comando al dispositivo fotocamera per acquisire una nuova immagine di calibrazione dello sfondo.
   - L'acquisizione riuscita conferma la corretta comunicazione bidirezionale.

---

## 🏎️ 5. Svolgimento Manche & Cronometraggio dal Vivo

* **Partenze Sincronizzate**: Fai clic su **▶️ Avvia** in Race Director (o avvia direttamente dall'app Lap Counter). Il conto alla rovescia e i cronometri si sincronizzeranno istantaneamente.
* **Rilevamento Giri Istantaneo**: Al passaggio delle vetture sotto la fotocamera, gli impulsi ottici vengono inviati a Race Director istantaneamente.
* **Telemetria in Tempo Reale**: Race Director calcola immediatamente tempi sul giro, giri record, distacchi dal leader e aggiorna i tabelloni per gli spettatori.

---

## ⏱️ 6. Sincronizzazione Giri Frazionati & Priorità

* **Sincronizzazione Automatica**: Race Director sincronizza automaticamente la modalità dei giri frazionati (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) con la fotocamera all'avvio della gara.
* **Mantenimento Impostazioni**: La fotocamera mantiene queste impostazioni anche dopo essersi disconnessa da Race Director.
* **Una Fotocamera per Pista**: La sincronizzazione dei giri frazionati supporta una fotocamera per pista.
* **Compatibilità Versioni**: Versioni precedenti della fotocamera prive del supporto ai giri frazionati inviano in sicurezza una frazione `0` a Race Director.
* **Regola di Priorità**: In modalità automatica, se la fotocamera e Race Director concordano sul numero di giri completi per una corsia, Race Director adotta la frazione della fotocamera. In caso di discordanza, Race Director ricorre al proprio calcolo.
