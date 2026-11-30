# 🛡️ Setup Utenti (`Setup -> Utenti`)

La schermata **Setup Utenti** consente di gestire gli account utente, le credenziali di accesso e i ruoli memorizzati nel database attivo.

## Ruoli / Tipi di Utente
* **Admin**: Accesso completo al sistema, controlli amministrativi e gestione utenti.
* **Direttore (Director)**: Gestione delle gare, eventi, manche e telemetria.
* **Nessuno (None)**: Accesso di sola visualizzazione per spettatori.

## Campi Account e Regole
* **ID Utente**: Identificatore univoco di accesso (da 3 a 32 caratteri, alfanumerico con `.`, `_`, `-`, senza spazi).
* **Password**: Password dell'account (minimo 4 caratteri, fino a 64 caratteri).
* **Nome**: Nome visualizzato dell'utente (da 1 a 64 caratteri).
* **Descrizione**: Note opzionali sul ruolo o sull'utente.
* **Telefono**: Numero di telefono opzionale.
* **E-mail**: Indirizzo e-mail di contatto opzionale.
* **Timeout di sessione**: Durata in ore prima della scadenza delle credenziali sui client remoti (predefinito: 24 ore). Supporta opzioni predefinite (24 ore, 7 giorni, 30 giorni, 1 anno e Molto lungo / 100 anni).

## Funzionalità
* **+ Aggiungi Utente**: Registra un nuovo account utente con selezione del ruolo, timeout di sessione e convalida dei dati.
* **Modifica Utente**: Modifica nome, password, telefono, e-mail, descrizione, ruolo o timeout di sessione di un utente esistente.
* **Elimina Utente**: Rimuove definitivamente un account utente dal database.

---

## 🔒 Regole di Connessione e Sicurezza
* **Server Locale (Stesso Dispositivo)**:
  - Quando l'applicazione viene eseguita sullo stesso dispositivo del server (Desktop o Android con server locale attivo), all'utente viene assegnato automaticamente il ruolo **Admin**.
  - L'opzione di accesso è nascosta poiché i privilegi di amministratore sono già attivi.
* **Client Remoti (Web, Android Remoto, Desktop Remoto)**:
  - Quando ci si connette a un server remoto, il client inizia con il ruolo **Nessuno** (ospite) a meno che non siano presenti credenziali salvate valide.
  - Viene mostrato il pulsante **Accedi** nella barra superiore o nella barra di navigazione.
  - L'accesso con credenziali valide attiva il ruolo **Admin** o **Direttore** e memorizza la sessione localmente per la durata configurata per quell'utente nel database (predefinito: 24 ore).
  - Una volta scaduto il timeout, le credenziali vengono automaticamente cancellate e il client torna all'accesso **Nessuno** (ospite).
  - Una volta connessi, l'opzione cambia dinamicamente in **Esci**, permettendo di terminare la sessione ed eliminare le credenziali in qualsiasi momento.
* **Cambio di Server**:
  - Il passaggio a un server diverso reimposta automaticamente la sessione precedente.

---

## 📋 Accesso ai Menu per Ruolo
* **Admin**: Accesso completo a tutti i menu, configurazioni, Setup Utenti, Carica Gara e Cerca.
* **Direttore (Director)**: Accesso a tutte le funzionalità, configurazioni, Carica Gara e Cerca (il Setup Utenti è nascosto).
* **Nessuno (None / Ospite)**: Accesso a Direzione Gara, Telemetria e Cronologia Gare. Tutti i menu di configurazione, Carica Gara, Cerca e Setup Utenti sono nascosti.

---

## 🖥️ Controllo di Accesso per Schermata
* **Schermata Direzione Gara (Nessuna gara attiva)**:
  - **Admin**: Opzioni complete di configurazione più il selettore del Database attivo.
  - **Direttore (Director)**: Opzioni complete di configurazione (il selettore del Database è nascosto).
  - **Nessuno (None / Ospite)**: Mostra solo l'avviso passivo "Nessuna gara attiva".
* **Schermata Direzione Gara (Gara in corso)**:
  - **Admin e Direttore**: Controlli interattivi completi (Pausa, Riprendi, Manche successiva, Termina gara, menu a 3 punti per salvare/esportare).
  - **Nessuno (None / Ospite)**: Modalità di visualizzazione passiva di telemetria e classifica (tutti i pulsanti di azione e il menu a 3 punti sono nascosti).
* **Schermata Impostazioni**:
  - **Admin**: Zona di Pericolo (Esporta, Importa e Ripristina Database) visibile.
  - **Direttore e Nessuno**: Zona di Pericolo nascosta.
