# 📖 Glossario e Termini

Spiegazione dei concetti chiave e della gerarchia in **Gepetto Race Director**:

---

## ⏱️ Manche (Heat)
Una **Manche** è un singolo segmento a tempo o a giri di una gara.
* **Svolgimento**: Un gruppo di piloti (uno per corsia) gareggia simultaneamente sulla pista.
* **Rotazione**: Al termine della manche, i piloti ruotano corsia prima della manche successiva.

---

## 🏁 Gara (Race)
Una **Gara** è la competizione completa gestita da un insieme specifico di regole.
* **Composizione**: Una Gara è composta da una serie di **Manche**.
* **Classifica**: L'app somma giri e tempi di tutte le manche per decretare il vincitore.

---

## 🏆 Evento (Event)
Un **Evento** è un pacchetto che raggruppa **più Gare** consecutive nella stessa giornata (es. *Qualifiche* ➔ *Gara Sprint* ➔ *Gara Principale*).

---

## 📅 Campionato
Una **Campionato** è un campionato di lega a lungo termine che traccia i punti su più giornate.

---

## 🏎️ Corsia e Pista
* **Corsia (Lane)**: Una singola scanalatura della pista (1–8) identificata da un colore.
* **Pista (Track)**: Il layout fisico del tracciato.

---

## 👥 Pilota e Squadra
* **Pilota**: Profilo individuale del concorrente.
* **Squadra**: Raggruppamento di piloti per gare a squadre.

---

## 🔄 Stile di Rotazione
Regola che definisce come i piloti ruotano sulle corsie (es. *Round Robin*).

---

## 🎮 Modalità Demo
Modalità simulata in cui il server genera automaticamente giri fittizi.

---

## 🏁 Giri Frazionari Finali e Consenti di Finire
* **Giri Frazionari Finali**: Regole per assegnare il punteggio ai giri incompleti a fine manche, misurando il progresso in centesimi di giro (0..99).
* **Calcolo Automatico**: Stima automaticamente le frazioni dai tempi (ATTIVATO) o apre un dialogo manuale per registrare le posizioni fisiche (DISATTIVATO).
* **Consenti di Finire**: Mantiene la corrente attiva sotto bandiera a scacchi affinché le auto completino l'ultimo giro (ATTIVATO) o stacca la corrente all'istante (DISATTIVATO).
