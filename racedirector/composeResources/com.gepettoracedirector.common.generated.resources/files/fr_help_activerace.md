# ⏱️ Course Active : Chronométrage de Manche en Direct & Classement (Leaderboard)

L'écran **Course Active** constitue le centre névralgique de la session avec le **Chronométrage de Manche en Direct (Heat Live Timing)** et le **Classement (Leaderboard)** :

---

## 📱 Tableau de Bord du Chronométrage de Manche

* **Bureau & Paysage Large (≥ 720dp)** :
  - **Zone Gauche (Étendue)** : **Tableau de Chronométrage de Manche en Direct** affichant les voies (numéro, couleur, pilote, tours, meilleur tour, dernier tour, temps total ainsi que la jauge et le pourcentage de carburant en direct lorsque la simulation de carburant est activée). Toucher une ligne ouvre le **Chronométrage de Voie Individuelle** (`ActiveLaneView`).
  - **Zone Droite (Colonne)** :
    1. **Drapeau de Course** : Indicateur animé (`GREEN`, `YELLOW`, `RED`, `WHITE`, `FINISH`).
    2. **Compteur de Manches** : Progression (`HEAT X OF Y`).
    3. **Classement Vertical** : Aperçu en direct incluant le pourcentage de carburant de chaque pilote lorsque la simulation est activée. Toucher ouvre le **Classement Général** (`ActiveLeaderboardView`).
    4. **Panneau des Records** : Meilleurs tours absolus, de la course et de la manche.
    5. **Aperçu Manche Suivante** : Pilotes et voies programmés.
* **Mobile Portrait & Compact (< 720dp)** :
  - **En-tête** : Nom de la course, statut, menu 3 points et bouton **"Toucher pour Classement Complet ↗"**.
  - **Barre d'État** : Drapeau et compteur de manches côte à côte.
  - **Barre d'Actions** : Commandes de course.
  - **Cartes de Chronométrage de Manche Défilantes** : Voies avec métriques en temps réel, jauge et pourcentage de carburant lorsque la simulation est activée.

---

## 🕹️ Commandes de la Barre d'Actions

* **`📷 SNAP`** *(avec Caméra Gepetto connectée)* : Capture une photo de référence de calibrage.
* **`🛑 STOP`** *(avec Caméra Gepetto connectée)* : Durant la période d'autorisation de fin de tour, le bouton **Arrêter (Caméra)** termine la manche immédiatement et attribue une fraction de `0` aux voitures n'ayant pas franchi la ligne. Dans les autres états, il arrête le traitement optique.
* **`▶️ Démarrer` / `⏸️ Pause` / `▶️ Reprendre`** :
  - `Démarrer` : Démarre le compte à rebours pour la manche actuelle.
  - `Pause` : Met en pause le chronomètre et active le drapeau jaune sans envoyer d'ordre d'arrêt à la caméra (laissant ainsi se poursuivre les fins de manche sur la caméra).
  - `Reprendre` : Relance une manche en pause.
* **`⏩ Manche Suivante`** : Valide la manche et passe à la suivante.
* **`🔄 Recommencer Manche`** : Réinitialise le chrono et les tours à zéro.
* **`⏭️ Ignorer Manche`** : Termine la manche sans enregistrer d'autres tours.
* **`⏳ Différer Manche`** : Reporte la manche à la fin du calendrier.
* **`🏁 Terminer Course`** : Clôture définitivement la course et affiche les résultats.

### Dialogue Manuel des Tours Fractionnés
Lorsque `NoneManualSegments` est actif, une boîte de dialogue s'ouvre automatiquement en fin de manche sur tous les écrans Race Director et sur la caméra. Les commissaires ajustent les pourcentages (0..99) avec les touches pas-à-pas `-10 / -1 / +1 / +10`. La première soumission depuis n'importe quel client ou caméra valide la manche.

---

## 🏆 Classement / Leaderboard (`ActiveLeaderboardView`)

* **Affichage** :
  - **Portrait** : 1 pilote par ligne avec toutes les métriques.
  - **Paysage** : 2 pilotes par ligne sous forme de cartes.
* **Modes** :
  - **Vue Compacte** : Densité maximale de pilotes affichés.
  - **Vue Cartes** : Grandes cartes contrastées pour écrans de stands.

---

## 🏎️ Chronométrage de Voie Individuelle (`ActiveLaneView`)

Toucher une **carte ou ligne de voie** ouvre la vue détaillée **Chronométrage de Voie Individuelle** :
* **Tableau de Bord Pilote** : Nom, écurie, couleur de voie, rang et écarts.
* **Statistiques** : Dernier tour, record personnel, moyenne et régularité.
* **Carburant** : Jauge en direct et consommation moyenne. Pendant un arrêt aux stands, la carte de carburant passe au cyan, affiche **PIT** et le niveau de carburant augmente en temps réel.
* **Tableau de Tours & Graphique** : Tableau chronologique avec graphique de tendance de rythme.

> **📱 Android — Fichiers Exportés :**
> Tous les fichiers exportés sont enregistrés directement dans le dossier **Téléchargements** de votre appareil :
> - CSV : `{NomCourse}_export.csv`
> - Excel : `{NomCourse}_export.xlsx`
> - Rapport : `{NomCourse}_report.html`
