# Gepetto Race Director

**Gepetto Race Director** è l'applicazione complementare dedicata a **Gepetto Slot Car Lap Counter**, studiata per gli appassionati e i club di slot car che necessitano di un Race Management System (RMS) professionale e completo.

Mentre il Gepetto Slot Car Lap Counter si occupa del conteggio ottico dei giri e dei tempi tramite la fotocamera di un dispositivo o un PC con webcam USB, **Race Director** gestisce la gara a 360 gradi: pianificazione delle manche, gestione dei piloti, campionati a punti, telemetria in tempo reale e monitor per il pubblico su più dispositivi.

---

## 🏎️ Caratteristiche Principali

* **Compagno Dedicato di Gepetto Lap Counter**:
  Connessione diretta con il sistema di cronometraggio ottico **Gepetto Slot Car Lap Counter** tramite WebSockets ad alta velocità per la ricezione istantanea dei passaggi sul traguardo.
* **Integrazione con Billboard su TV**:
  Quando **Gepetto Lap Counter** è in esecuzione su una TV, la sua modalità **Billboard** può connettersi a Race Director per mostrare in tempo reale la **Classifica (Leaderboard)** e i tempi dal vivo della manche (**Heat Live Timing**).
* **Formati di Gara & Rotazioni delle Manche**:
  Supporto per un'ampia gamma di formule di gara: **Round Robin**, **Friendly Round Robin** (turni di riposo bilanciati), **European Round Robin** (alternanza corsie pari/dispari), **Manche Singole** e **Prove a Tempo Solo**.
* **Telemetria in Tempo Reale & Dashboard**:
  Tempi sul giro per corsia in tempo reale, conteggio giri, distacchi dal leader, giri veloci evidenziati e grafici del ritmo.
* **Schermi per Classifica & Heat Live Timing**:
  Tabelloni ad alto contrasto ottimizzati per monitor da box, maxischermi e TV del pubblico.
* **Configurazione Tracciati**:
  Gestione di circuiti multicorsia (da 1 a 8 corsie) con colori personalizzati, lunghezze delle piste e settori di rilevamento.
* **Gestione Piloti, Team e Campionati**:
  Profili pilota, squadre per gare endurance a staffetta e campionati con regole di scarto punteggio.
* **Storico Gare, Analisi & Esportazione**:
  Archivio cronologico delle gare completate con analisi giro per giro ed esportazione in **CSV**, **Excel (.xlsx)** e report **PDF**.
* **Multilingue & Multipiattaforma**:
  Disponibile su macOS, Windows, Linux e Android, interamente tradotto in 6 lingue.

---

## 🌐 Architettura & Ecosistema

Gepetto Race Director è basato su una **Architettura Client-Server**:
* **Motore Server**: Gestisce lo stato della gara, il cronometraggio, le rotazioni e il database.
* **Interfaccia Client**: Interfaccia reattiva in Compose Multiplatform in locale o su più dispositivi tramite Wi-Fi.
* **Integrazione Lap Counter & Billboard TV**: Si collega alla fotocamera **Gepetto Slot Car Lap Counter** (su smartphone, tablet o PC con webcam USB). Quando è in esecuzione su una TV, il **Billboard** del Lap Counter si connette a Race Director per proiettare la **Classifica (Leaderboard)** e l'**Heat Live Timing** in tempo reale.

---

## 📖 Guida & Documentazione

Per tutorial di avvio rapido e istruzioni dettagliate, consulta il manuale integrato tramite **Aiuto -> Guida Utente** nel menu principale.
