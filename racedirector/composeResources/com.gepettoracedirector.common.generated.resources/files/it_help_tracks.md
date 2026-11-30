# 🏎️ Setup ed Editor Tracciati (`Setup -> Tracciati`)

Gestisci configurazioni di piste slot car, colori delle corsie e interfacce hardware.

---

## 📱 Layout Adattivo
* **Desktop e Orizzontale Panoramico (≥ 720dp)**: Vista master-detail con elenco piste a sinistra e dettagli corsie/hardware a destra.
* **Mobile in Verticale e Compatto (< 720dp)**: Schede pista scorrevoli. Tocca per visualizzare i dettagli o aprire l'editor.

---

## 🛠️ Controlli Setup Tracciati
* **`+ Aggiungi Tracciato`**: Crea una nuova configurazione di pista.
* **`Modifica Tracciato`**: Apri la pista selezionata nell'Editor Tracciati.
* **`Elimina Tracciato`**: Rimuovi definitivamente la pista dal database.

---

## 🎨 Funzionalità Editor Tracciati
* **Proprietà**: Nome tracciato, risoluzione sezioni di pista (default: 100).
* **Designer Corsie**: `+ Aggiungi Corsia` e `Rimuovi` (configura da 1 a 8 corsie fisiche), Riordina (`▲` / `▼`), colori personalizzati sfondo/testo, lunghezze corsia.
* **Impostazioni Predefinite Giri Frazionari**:
  - Configura le impostazioni predefinite della pista (**Giri Frazionari Finali**, **Calcolo Automatico**, **Consenti di Finire**).
  - Al salvataggio, queste impostazioni vengono caricate automaticamente sulle telecamere **Gepetto Lap Counter** collegate tramite `UPDATE_TRACK`.
* **Interfaccia Cronometraggio Fotocamera**:
  - **`+ Fotocamera Gepetto`**: Configura telecamere ottiche ad alta velocità via WebSocket per la fotocamera connessa di **Gepetto Slot Car Lap Counter**.
* **Barra Azioni**: `Salva Tracciato`, `Salva come Nuovo (Copia)`, `Annulla`, `Ripeti`, `Chiudi`.
