# 🏁 Schermata di Direzione Gara

La schermata di **Direzione Gara** è accessibile selezionando **Direzione Gara** dalla schermata **Home** (tramite il menu superiore su Desktop o la barra di navigazione su Mobile/Tablet). È la cabina di pilotaggio dove definisci i piloti partecipanti, configuri le regole, selezioni la pista e avvii le sessioni.

---

## 📱 Layout Adattivi su Diversi Dispositivi

Race Director adatta dinamicamente il layout in base alle dimensioni e all'orientamento dello schermo:

* **Desktop e Modalità Orizzontale Panoramica (≥ 720dp)**:
  - Mostra un layout **a 2 colonne affiancate**:
    - **Colonna Sinistra**: **Piloti da Corsa** (Elenco piloti e controlli formazione).
    - **Colonna Destra**: **Configuratore Sessione di Gara** (Campionato, formato Gara/Evento, Pista, Modalità Demo e Inizializzazione).
* **Mobile in Verticale e Schermi Compatti (< 720dp)**:
  - Mostra un intuitivo **Layout a Schede (Tabs)**:
    - Scheda **🏁 Controllo Gara**: Configurazione database, campionato, formato gara, pista e modalità demo.
    - Scheda **👥 Piloti da Corsa (N)**: Ricerca, aggiunta, panchina e rimescolamento dei piloti. Include il pulsante di scelta rapida: **"Fatto, vai a Configurazione Gara 🏁"**.

---

## 👥 1. Piloti da Corsa (Pool Piloti)

Gestisce la formazione dei piloti per la sessione:
* **Partecipanti Selezionati**: Piloti programmati per gareggiare.
* **Piloti Disponibili**: Piloti registrati nel database attualmente in panchina.

### Controlli:
* **Pulsante `+`**: Aggiunge un pilota disponibile ai **Partecipanti Selezionati**.
* **Pulsante `−`**: Rimuove un partecipante e lo rimette nei **Piloti Disponibili**.
* **Aggiungi Tutti**: Sposta immediatamente tutti i piloti nella lista partecipanti.
* **Rimuovi Tutti**: Rimette tutti i partecipanti in panchina.
* **Casuale**: Rimescola casualmente l'ordine dei partecipanti. **Importante**: I turni di manche vengono generati esattamente nell'ordine di questa lista. Il rimescolamento impedisce che gli stessi piloti si affrontino sempre in manche consecutive.
* **Barra di Ricerca**: Filtro rapido per nome.

---

## ⚙️ 2. Configuratore Sessione di Gara

1. **Selettore Database Attivo** *(Solo Admin)*: Cambia istanza di database direttamente dal pannello.
2. **Selezione Campionato**: Collega i punteggi a una lega o scegli **Nessuno (Autonomo)**.
3. **Modalità Gara o Evento**: Alterna tra gare individuali (**`Gara`**) o tornei a più gare (**`Evento`**).
4. **Selezione Pista**: Scegli il tracciato. Mostra un badge fotocamera (📷) quando sono assegnate telecamere ottiche.
5. **Casella Abilita Modalità Demo**: Simula i tempi sul giro via software per prove offline.
6. **Pulsante 🏁 Inizializza Sessione di Gara**: Inizializza la sessione sul server e reindirizza alla dashboard live.
