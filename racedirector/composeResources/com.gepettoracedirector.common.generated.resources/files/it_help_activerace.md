# ⏱️ Gara Attiva: Cronometraggio Manche dal Vivo & Classifica (Leaderboard)

La schermata **Gara Attiva** è il centro di controllo primario con il **Cronometraggio Manche dal Vivo (Heat Live Timing)** e la **Classifica (Leaderboard)**:

---

## 📱 Dashboard Cronometraggio Manche dal Vivo

* **Desktop & Schermo Orizzontale (≥ 720dp)**:
  - **Area Sinistra (Estesa)**: **Tabella Cronometraggio Manche dal Vivo** con le corsie (numero, colore, pilota, giri, miglior giro, ultimo giro, tempo totale e indicatore con percentuale carburante dal vivo quando la simulazione carburante è attiva). Toccando una riga si apre il **Cronometraggio Singola Corsia** (`ActiveLaneView`).
  - **Area Destra (Colonna)**:
    1. **Pannello Bandiera**: Bandiera animata (`GREEN`, `YELLOW`, `RED`, `WHITE`, `FINISH`).
    2. **Contatore Manche**: Avanzamento manche (`HEAT X OF Y`).
    3. **Classifica Verticale**: Sintesi in tempo reale con la percentuale carburante di ogni pilota quando la simulazione è attiva. Toccandola si apre la **Classifica Completa** (`ActiveLeaderboardView`).
    4. **Pannello Record**: Giri record assoluti, della gara e della manche.
    5. **Anteprima Prossima Manche**: Piloti e corsie assegnati.
* **Mobile Verticale & Compatto (< 720dp)**:
  - **Intestazione**: Nome gara, stato, menu 3 punti e pulsante **"Tocca per la Classifica Completa ↗"**.
  - **Riga di Stato**: Bandiera e contatore affiancati.
  - **Barra Azioni**: Pulsanti di direzione gara.
  - **Schede Cronometraggio Manche Scorrevoli**: Corsie con metriche in tempo reale e indicatore con percentuale carburante quando la simulazione è attiva.

---

## 🕹️ Controlli della Barra degli Strumenti

* **`📷 SNAP`** *(con Fotocamera Gepetto connessa)*: Acquisisce un'immagine di calibrazione.
* **`🛑 STOP`** *(con Fotocamera Gepetto connessa)*: Durante il periodo di completamento giro, il pulsante **Ferma (Fotocamera)** conclude la manche immediatamente e assegna una frazione di `0` alle auto che non hanno ancora tagliato il traguardo. Negli altri stati, arresta il tracciamento ottico.
* **`▶️ Avvia` / `⏸️ Pausa` / `▶️ Riprendi`**:
  - `Avvia`: Avvia il conto alla rovescia per la manche attuale.
  - `Pausa`: Mette in pausa il cronometro e attiva la bandiera gialla senza inviare l'ordine di arresto alla fotocamera (consentendo la conclusione delle manche sulla fotocamera).
  - `Riprendi`: Riavvia una manche in pausa.
* **`⏩ Prossima Manche`**: Conclude la manche e passa alla successiva.
* **`🔄 Riavvia Manche`**: Azzera tempo e giri per ripetere la manche.
* **`⏭️ Salta Manche`**: Conclude la manche senza ulteriori registrazioni.
* **`⏳ Posticipa Manche`**: Sposta la manche alla fine del programma.
* **`🏁 Termina Gara`**: Conclude la gara e mostra i risultati finali.

### Dialogo Manuale Giri Frazionati
Quando `NoneManualSegments` è attivo, si apre automaticamente una finestra a fine manche su tutti gli schermi di Race Director e sulla fotocamera. I commissari regolano le percentuali (0..99) tramite tasti passo-passo `-10 / -1 / +1 / +10`. Il primo invio da qualsiasi client o fotocamera conclude la manche.

---

## 🏆 Classifica / Leaderboard (`ActiveLeaderboardView`)

* **Layout**:
  - **Verticale**: 1 pilota per riga con statistiche complete.
  - **Orizzontale**: 2 piloti per riga in griglia a schede.
* **Modalità di Visualizzazione**:
  - **Vista Compatta**: Massima densità di piloti su schermo.
  - **Vista Schede**: Schede ampie ad alto contrasto per monitor dei box.

---

## 🏎️ Cronometraggio Singola Corsia (`ActiveLaneView`)

Toccando una riga o scheda corsia si apre la schermata **Cronometraggio Singola Corsia**:
* **Dashboard Prestazioni**: Nome pilota, team, colore corsia, posizione e distacchi.
* **Metriche**: Ultimo giro, giro record personale, media e costanza.
* **Carburante**: Livello serbatoio e consumo in tempo reale. Durante una sosta ai pit, il riquadro carburante diventa ciano, mostra **PIT** e il livello di carburante aumenta in tempo reale.
* **Tabella Giri & Sparkline**: Tabella cronologica dei giri con grafico di tendenza.

> **📱 Android — File Esportati:**
> Tutti i file esportati vengono salvati direttamente nella cartella **Download** del dispositivo:
> - CSV: `{NomeGara}_export.csv`
> - Excel: `{NomeGara}_export.xlsx`
> - Report: `{NomeGara}_report.html`
