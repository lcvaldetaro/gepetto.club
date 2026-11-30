# ⚙️ Impostazioni di Sistema (`Impostazioni`)

La schermata **Impostazioni** consente di personalizzare l'aspetto grafico, la lingua, i collegamenti di rete e i backup del database:

---

## 🎨 1. Tema dell'Applicazione

Personalizza l'aspetto grafico dell'interfaccia:
* **🖥️ Tema di Sistema**: Si adatta automaticamente alla modalità chiara o scura del sistema operativo.
* **☀️ Modalità Chiara**: Sfondo chiaro ad alto contrasto per gare diurne e ambienti molto illuminati.
* **🌙 Modalità Scura**: Tema scuro riposante per i box, la direzione gara e gli schermi per il pubblico.

---

## 🌐 2. Lingua & Localizzazione

* **Selezione Lingua**: Cambia la lingua dell'interfaccia in qualsiasi momento.
* **Lingue Supportate**: Italiano, Inglese, Tedesco (*Deutsch*), Spagnolo (*Español*), Francese (*Français*) e Portoghese (*Português*).
* **Predefinita di Sistema**: Seleziona *Sistema* per seguire la lingua impostata sul dispositivo.

---

## 🖥️ 3. Configurazione Server & Rete

Questi parametri gestiscono la comunicazione sulla rete Wi-Fi locale. Race Director può funzionare come server o client sia su Desktop che su Android:
* **Su Desktop**: Il server locale è attivo per impostazione predefinita.
* **Su Android**: Il server locale è **disattivato per impostazione predefinita** per risparmiare batteria e risorse. Quando disattivato, l'app Android funziona come client leggero. Per ospitare gare direttamente sul tuo dispositivo Android, attiva **Avvia server locale**.

Il significato dei campi cambia a seconda che il server sia **ATTIVO** o **DISATTIVATO**:

### Quando il Server è ATTIVO (Questo Dispositivo è il Server Principale di Gara)
Usa questa modalità quando questo computer o dispositivo Android gestisce la corsa, il database e la fotocamera:
* **Avvia server locale**: Lasciare **ATTIVO**.
* **Porta del Server** (Predefinita: `8077`): Il canale di comunicazione su **questo dispositivo** a cui si collegano gli altri dispositivi.
* **Nome Servizio WebSocket** (Predefinito: `racedirector`): Il nome di rete di **questo dispositivo**. Quando **Gepetto Lap Counter** è in esecuzione su una TV, la sua modalità **Billboard** può connettersi automaticamente a questo nome senza dover digitare indirizzi IP. Anche altri schermi per gli spettatori usano questo nome.
* **Indirizzo IP Locale**: Mostra l'indirizzo IP di **questo dispositivo** sulla rete locale per consultazione (in grigio chiaro).

### Quando il Server è DISATTIVATO (Questo Dispositivo è un Client / Schermo per il Pubblico)
Usa questa modalità se questo computer o dispositivo Android funge solo da monitor aggiuntivo collegato a un altro computer principale che sta già ospitando la gara:
* **Avvia server locale**: Impostare su **DISATTIVATO**.
* **Porta del Server**: La porta del **server di gara remoto** (predefinita: `8077`).
* **Nome Servizio WebSocket**: Il nome di servizio del **server di gara remoto** per la ricerca automatica (predefinito: `racedirector`).
* **Indirizzo IP del Server**: L'indirizzo IP del **server di gara remoto**. L'inserimento manuale dell'IP è necessario solo se il rilevamento automatico per nome non funziona sulla propria rete.

---

## ⚠️ 4. Zona Pericolosa & Gestione Database

*(Solo Amministratori / Admin Only)*

Gestione dei dati di gara, backup e ripristino del sistema:
* **Esporta Database (Export DB)**: Salva il database attivo in un unico file compresso `.zip` per eseguire un backup sicuro o trasferirlo su un altro computer.
* **Importa Database (Import DB)**: Ripristina un archivio di backup `.zip` salvato in precedenza assegnandogli un nome.
* **Ripristina Valori di Fabbrica (Reset DB)**: Riporta il database alle impostazioni iniziali pulite di fabbrica (tracciati, piloti, squadre e formati di gara dimostrativi).

> **📱 Android — File e Cartelle:**
> Tutti i file vengono salvati e letti dalla cartella **Download** del dispositivo. Vengono utilizzati nomi file fissi, quindi non compare alcuna finestra di selezione file:
> - **Export DB** salva come: `racedirector_backup.zip` *(ogni esportazione sovrascrive il file precedente)*
> - **Import DB** cerca: `racedirector_backup.zip` nella cartella Download
> - **Esporta Impostazioni** salva come: `gepettoracedirector_settings.json` *(ogni esportazione sovrascrive il file precedente)*
> - **Importa Impostazioni** cerca: `gepettoracedirector_settings.json` nella cartella Download
>
> Per ripristinare un backup da un altro dispositivo, copia il file `.zip` nella cartella Download e rinominalo in `racedirector_backup.zip` prima di toccare Importa.

