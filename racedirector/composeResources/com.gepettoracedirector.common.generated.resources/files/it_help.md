# Guida Utente di Gepetto Race Director

Benvenuto in **Gepetto Race Director**, un sistema completo di gestione gare per appassionati di slot car. L'applicazione si integra perfettamente con il sistema di cronometraggio ottico a telecamera di **Gepetto Slot Car Lap Counter** e i motori server per offrire telemetria live, gestione manche, formazioni piloti, classifiche campionati e cronologia gare.

---

## 📷 Utilizzo della Fotocamera Gepetto con Race Director

**Gepetto Race Director** gestisce le sessioni di gara in abbinamento all'app di cronometraggio ottico **Gepetto Slot Car Lap Counter**:
* **Posizionamento Fotocamera**: Posiziona il dispositivo con l'app Lap Counter (smartphone o PC con webcam USB) su un ponte direttamente sopra il traguardo.
* **Rete**: Assicurati che entrambi i dispositivi siano connessi alla **stessa rete Wi-Fi locale** (se eseguiti su PC, possono girare anche sullo stesso computer).
* **Configurazione Tracciato**: Il tracciato predefinito in Race Director è già preconfigurato (plug-and-play). Per tracciati personalizzati, vai su **Setup -> Tracciati** e aggiungi **`+ Fotocamera Gepetto`** sotto Interfaccia Cronometraggio Fotocamera.
* **Verificare la Connessione**:
  1. Dalla schermata **Home**, seleziona **Direzione Gara**, scegli la pista e fai clic su **🏁 Inizializza Sessione di Gara**.
  2. Nella schermata **Gara Attiva**, controlla il **Badge di Stato Fotocamera** verde nella barra superiore.
  3. Fai clic su **`📷 SNAP`** per acquisire un fotogramma di calibrazione e verificare la comunicazione bidirezionale.
* **Sincronizzazione**: L'avvio di una manche sincronizza istantaneamente il conto alla rovescia e il cronometraggio dei giri.

---

## 🚀 Guida Rapida: Avviare la Tua Prima Gara

1. **Verificare lo Stato del Server**: Assicurati che il badge in alto a destra mostri `SERVER ONLINE`.
2. **Aggiungere Dati di Configurazione**: Registra piloti in **Setup -> Piloti**, crea un tracciato in **Setup -> Tracciati** e definisci un formato in **Setup -> Gare**.
3. **Configurare la Direzione Gara**: Dalla schermata **Home**, seleziona **Direzione Gara** e definisci i piloti partecipanti, la pista e il formato gara.
4. **Collegare la Fotocamera Gepetto (Per Gare Reali)**: La **Fotocamera Gepetto** sul **Lap Counter** deve trovarsi sulla stessa rete del **Race Director**, e la schermata della fotocamera deve essere aperta prima di avviare una gara reale. (Naturalmente, se si tratta solo di una demo, questo non è necessario).
5. **Inizializzare e Avviare la Gara**: Fai clic su **🏁 Inizializza Sessione di Gara** e premi **▶️ Avvia** nella schermata **Gara Attiva**.

---

## 🏁 Schermata di Direzione Gara

La schermata di **Direzione Gara** è accessibile selezionando **Direzione Gara** dalla schermata **Home**.

### 📱 Layout Adattivi
* **Desktop e Orizzontale Panoramico (≥ 720dp)**: Layout a 2 colonne (**Piloti da Corsa** a sinistra, **Configuratore Sessione** a destra).
* **Mobile in Verticale e Compatto (< 720dp)**: Layout a schede (**🏁 Controllo Gara** e **👥 Piloti da Corsa (N)** con tasto rapido `"Fatto, vai a Configurazione Gara 🏁"`).

### 1. Piloti da Corsa (Pool Piloti)
* **`+` / `−`**: Sposta piloti tra partecipanti e panchina.
* **Aggiungi Tutti / Rimuovi Tutti**: Gestione rapida della formazione.
* **Casuale**: Rimescola per rotazioni eque.
* **Barra di Ricerca**: Filtro rapido piloti.

### 2. Configuratore Sessione di Gara
* **Selettore Database Attivo** *(Solo Admin)*.
* **Selezione Campionato**: Punti collegati a una lega o **Nessuno (Autonomo)**.
* **Modalità Gara o Evento**: Alterna tra singole gare (`Gara`) o tornei (`Evento`).
* **Selezione Pista**: Con badge fotocamera ottica (📷).
* **Abilita Modalità Demo**: Simulazione telemetrica software.
* **🏁 Inizializza Sessione di Gara**: Inizializza la gara e apre la dashboard live.

---

## ⏱️ Gara Attiva: Cronometraggio Manche dal Vivo & Classifica (`Gara Attiva`)

### 📱 Layout Adattivi della Dashboard
* **Desktop e Orizzontale Panoramico (≥ 720dp)**: Tabella telemetria a sinistra, colonna scalata a destra (bandiera, contatore manche, classifica, record e prossima manche).
* **Mobile in Verticale e Compatto (< 720dp)**: Barra superiore con menu esportazione, stato bandiera/manche, barra azioni e schede corsia scorrevoli.

### 🕹️ Barra Strumenti Azioni
* **`📷 SNAP`** / **`🛑 STOP`**: Acquisizione o arresto telecamera ottica.
* **`▶️ Avvia` / `⏸️ Pausa` / `▶️ Riprendi`**: Avvia conto alla rovescia, pausa o ripresa gara.
* **`⏩ Prossima Manche`**: Passa alla manche successiva.
* **`🔄 Riavvia Manche`**: Azzera tempi e giri della manche.
* **`⏭️ Salta Manche`**: Conclude la manche immediatamente.
* **`⏳ Posticipa Manche`**: Sposta la manche in fondo al programma.
* **`🏁 Termina Gara`**: Conclude la gara e salva i risultati finali.

### Menu a 3 Punti (Esportazione)
* **Salva Gara**, **Esporta in CSV**, **Esporta in Excel**, **Esporta in PDF**.

---

## 🏆 Classifica Live (`ActiveLeaderboardView`)
* **Verticale**: 1 pilota per riga con telemetria completa.
* **Orizzontale**: 2 piloti per riga in griglia.
* **Vista Compatta** vs. **Vista Schermo Grande**.
* Medaglie podio, colori corsia, giri, distacchi, medie, mediane e indicatori carburante.

---

## 🏎️ Cronometraggio Singola Corsia (`ActiveLaneView`)
* **Banner Principale**: Nome, posizione live, giri e distacchi.
* **Schede Cronometriche (1 riga con 4 valori)**: **ULTIMO GIRO**, **MIGLIOR GIRO**, **MEDIA**, **COSTANZA**.
* **Stato Carburante**, **Tabella Giri con Grafico Sparkline**, **Confronto Record** e **Paginatore Corsie (`[L1]`, `[L2]`, ...)**.
* Durante una sosta ai pit, l'indicatore del carburante diventa ciano, mostra **PIT** e il livello di carburante aumenta in tempo reale.

---

## 👤 Setup Piloti (`Setup -> Piloti`)
Creazione e gestione dei profili pilota.

---

## 🏎️ Setup ed Editor Tracciati (`Setup -> Tracciati`)
Configurazione piste da 1 a 8 corsie, colori, lunghezze e cronometraggio ottico a telecamera Gepetto.

---

## 🏁 Setup Gare (`Setup -> Gare`)
Stili di rotazione: Round Robin, Friendly Round Robin, European Round Robin, Single Heat, Single Heat Solo, Single Heat Solo All Lanes, Single Heat Solo All Lanes Accumulate.

---

## 👥 Setup Squadre, Eventi e Campionati (`Setup`)
Gestione scuderie, eventi multi-gara e campionati con regole di scarto punteggi.

---

## 🔍 Ricerca Database (`Cronologia -> Cerca`)
Ricerca in tempo reale di piloti, tracciati, gare, eventi, campionati e squadre.

---

## 🏁 Cronologia Gare (`Cronologia -> Cronologia Gare`)
Archivio cronologico di tutte le gare completate con telemetria dettagliata ed esportazione CSV.

---

## 🛡️ Setup Utenti (`Setup -> Utenti`)
Gestione account e ruoli di accesso (**Admin**, **Director**, **None**).

---

## ⚙️ Impostazioni di Sistema (`Impostazioni`)
Temi visivi (Chiaro/Scuro/Sistema), selezione lingua, server integrato (postazione principale vs. schermo secondario, porta 8077, servizio racedirector per schermi del pubblico e TV Billboard di Lap Counter) e gestione database in zona pericolosa (solo Admin) (esportazione/importazione .zip e ripristino valori di fabbrica).
