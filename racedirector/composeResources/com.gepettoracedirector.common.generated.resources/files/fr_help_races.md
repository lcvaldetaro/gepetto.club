# 🏁 Setup des Courses (`Setup -> Courses`)

L'écran **Setup des Courses** permet de définir des modèles réutilisables de règlements, de barèmes de points, de paramètres de chronométrage et de rotations de manches. Lors de la création ou de la modification d'un format (+ Ajouter un Format), les options sont réparties en trois onglets : **Général**, **Temps & Tours** et **Score & Règles**.

---

## 1. Paramètres Généraux (`Onglet 1`)

* **Nom du Format** : Nom descriptif du modèle de course (ex. : *"Club GT3 20 Tours"*, *"Qualifications 3 Minutes Chrono"*).
* **Circuit Associé** : Sélectionne le circuit relié à ce format, fixant le nombre de pistes physiques (1 à 8 voies) et leurs caractéristiques.
* **Session d'Essais** : Si activé, la course se déroule sous forme d'entraînement libre non classé et n'accorde aucun point aux championnats.

### Styles de Rotation des Manches
Les rotations de manches déterminent comment les pilotes participants sont répartis et assignés aux différentes voies du circuit. Race Director prend en charge **9 mécanismes de rotation** :

1. **Round Robin (`RoundRobin`)** :
   * **Fonctionnement** : Format de rotation standard et équitable. Chaque pilote passe successivement sur chaque voie de la piste (1 → 2 → 3 → ... jusqu'à 8 voies).
   * **Manches de repos** : Quand il y a plus de pilotes que de pistes, les pilotes se relaient pour observer des temps de pause selon un cycle équilibré.
   * **Idéal pour** : Les compétitions officielles de club où chaque pilote doit courir sur toutes les voies.

2. **Friendly Round Robin (`FriendlyRoundRobin`)** :
   * **Fonctionnement** : Format convivial pour les courses avec plus de pilotes que de pistes. L'ordre des pilotes en pause est inversé afin d'éviter les temps morts consécutifs et de diversifier les adversaires.
   * **Idéal pour** : Les courses de loisir, soirées club et courses réunissant différents niveaux de pilotage.

3. **European Round Robin (`EuropeanRoundRobin`)** :
   * **Fonctionnement** : Rotation alternée selon les standards des clubs européens de slot car. Les pilotes alternent entre voies impaires croissantes puis paires décroissantes (ex. : 1 → 3 → 4 → 2 sur 4 voies ; 1 → 3 → 5 → 6 → 4 → 2 sur 6 voies).
   * **Idéal pour** : Des transitions plus fluides entre voies intérieures, extérieures et médianes.

4. **Manche Unique (`SingleHeat`)** :
   * **Fonctionnement** : Format en manche unique (sprint/élimination directe). Les pilotes sont répartis équitablement et chaque pilote ne dispute **qu'une seule** manche.
   * **Idéal pour** : Les sprints rapides, séries préliminaires et finales à élimination directe.

5. **Manche Unique Solo (`SingleHeatSolo`)** :
   * **Fonctionnement** : Contre-la-montre individuel ou séance de qualifications. Une manche est générée par pilote sur une voie dédiée (**Solo Lane Index**). Les autres voies restent inoccupées.
   * **Idéal pour** : Les qualifications sur voie unique, les tests de vitesse de pointe et le réglage des voitures.

6. **Manche Unique Solo - Toutes Voies (`SingleHeatSoloAllLanes`)** :
   * **Fonctionnement** : Essai solo où le pilote est assigné à **toutes les voies simultanément**. Les tours sont enregistrés sur n'importe quel capteur franchi par la voiture.
   * **Idéal pour** : Les essais libres, l'étalonnage des capteurs et les tests de piste.

7. **Manche Unique Solo - Toutes Voies Cumulées (`SingleHeatSoloAllLanesAccumulate`)** :
   * **Fonctionnement** : Similaire à *Toutes Voies*, mais les tours et chronos se cumulent au fil de plusieurs sessions successives.
   * **Idéal pour** : Les épreuves d'endurance solo par étapes et contre-la-montre cumulatifs.

8. **Séquence Personnalisée (Round Robin) (`CustomRoundRobin`)** :
   * **Fonctionnement** : Rotation cyclique suivant un ordre physique de pistes personnalisé (ex. : 1 → 3 → 2 → 4) avec intégration de pauses planifiées (`0`) pour le ramassage.
   * **Éditeur** : Constructeur visuel interactif pour réorganiser les voies, sauvegarder et charger des préréglages.
   * **Idéal pour** : Les clubs appliquant des progressions spécifiques ou des tours de commissaires obligatoires.

9. **Matrice Personnalisée (Table de Grille) (`Custom`)** :
   * **Fonctionnement** : Utilise des grilles préétablies (telles que USRA, ISRA ou grilles de club) assignant précisément les voies manche par manche selon le nombre de participants.
   * **Éditeur** : Sélection de grilles correspondant au nombre de voies et raccourci vers le concepteur de matrices dans Rotations Personnalisées.
   * **Idéal pour** : Les championnats officiels régis par des tableaux d'affectation stricts.

---

## 2. Temps & Tours (`Onglet 2`)

Configure les conditions de fin de manche, le comportement de coupure du courant et le calcul du classement par manche.

### Méthode de Fin de Manche
* 🏁 **Au Nombre de Tours (`Lap`)** : La manche s'achève lorsqu'un pilote franchit le quota de tours fixé.
* ⏱ **Au Temps (`Timed`)** : La manche dure un compte à rebours prédéfini en secondes.

### Valeur de Fin (Tours / Durée)
* **Nombre de Tours** (Au Nombre de Tours) : Tours requis pour terminer la manche (ex. : `15` tours).
* **Durée de Course** (Au Temps) : Durée totale en secondes (ex. : `180` secondes = 3 minutes). L'éditeur affiche en temps réel la durée formatée en minutes et secondes.

### Derniers tours fractionnaires (Fractional Last Laps)
Définit la manière dont les tours incomplets sont comptabilisés et si les voitures retardataires peuvent boucler leur tour en cours. Utilise le système unifié à 3 commutateurs de Lap Counter :

* **Derniers tours fractionnaires** (Commutateur) :
  - **DÉSACTIVÉ** : Fractions désactivées. Seuls les tours complets terminés avant la coupure comptent. Le courant est coupé instantanément sur toutes les voies.
  - **ACTIVÉ** : Les tours incomplets sont crédités sous forme de fractions décimales (0..99 centièmes).
* **Calcul automatique** (Commutateur, visible si Derniers tours fractionnaires est ACTIVÉ) :
  - **DÉSACTIVÉ (Saisie manuelle)** : Le courant est immédiatement coupé à la fin de la manche. Une boîte de dialogue avec boutons `-10 / -1 / +1 / +10` (0..99) s'ouvre sur tous les écrans Race Director et Lap Counter pour saisir manuellement les positions.
  - **ACTIVÉ (Automatique)** : Le système calcule automatiquement les fractions à partir des temps enregistrés.
* **Autoriser à terminer (Allow Finish)** (Commutateur, visible si Calcul automatique est ACTIVÉ) :
  - **DÉSACTIVÉ (Coupure immédiate)** : Coupure instantanée du courant. Les fractions sont estimées selon le tour moyen.
  - **ACTIVÉ (Boucler le tour en cours)** : Le courant reste actif sous drapeau à damier jusqu'à ce que chaque voiture franchisse la ligne une dernière fois.

### Classement de Manche & Critères de Départage
* **Méthode de Classement de Manche** : Détermine l'ordre des pilotes au sein de la manche :
  * `LAP_COUNT` : Par nombre de tours complétés (décroissant).
  * `FASTEST_LAP` : Par le meilleur tour en course de la manche (temps croissant).
  * `TOTAL_TIME` : Par temps de course total écoulé.
* **Départage de Manche** : Appliqué en cas d'égalité :
  * `FASTEST_LAP_TIME` : Le meilleur tour individuel départage.
  * `MEDIAN_LAP_TIME` : Le tour médian départage (insensible aux sorties de piste accidentelles).
  * `AVERAGE_LAP_TIME` : Le tour moyen sur l'ensemble de la manche départage.

---

## 3. Score & Règles (`Onglet 3`)

Configure le calcul du classement général de l'épreuve, les manches décomptées et les règles de compte à rebours.

### Classement Général
* **Méthode de Classement Général** : Détermine comment les résultats de toutes les manches sont combinés pour le classement final de la course :
  * `LAP_COUNT` : Nombre cumulé de tours sur toutes les manches.
  * `FASTEST_LAP` : Meilleur tour absolu sur l'ensemble de l'épreuve.
  * `TOTAL_TIME` : Temps total cumulé de course.
  * `AVERAGE_LAP` : Moyenne générale des temps au tour sur les manches retenues.
* **Départage Général** : Critère de départage pour le classement final (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME` ou `AVERAGE_LAP_TIME`).
* **Manches Décomptées (Dropped Heats)** : Nombre de moins bonnes manches retirées pour chaque pilote dans le calcul final (ex. : `1` pire manche décomptée).

### Règles de Chronométrage et Départs (Secondes)
* **Tour Minimum (s)** : Filtre anti-rebond des capteurs (ex. : `2,0` s). Tout passage détecté plus rapidement que ce seuil est rejeté (parasite électrique ou reflet optique).
* **Temps de Départ (s)** : Durée du compte à rebours en secondes entre le clic sur Départ et le drapeau vert (ex. : `5,0` s).
* **Aléatoire de Départ (s)** : Variation aléatoire maximale ajoutée au départ (ex. : `2,0` s) pour éviter les départs anticipés.
* **Temps de Reprise (s)** : Durée du compte à rebours lors de la reprise après une interruption ou pause (ex. : `3,0` s).
* **Aléatoire de Reprise (s)** : Variation aléatoire maximale ajoutée à la reprise.
* **Passage Automatique (Auto Advance) (s)** : Temps de pause entre les manches. Si supérieur à `0`, le système passe automatiquement à la manche suivante et lance le départ dès la fin de l'intermède.

### Simulation de carburant et arrêts aux stands
Simule la consommation de carburant et les arrêts aux stands pour les courses analogiques.
* **Activer la simulation de carburant**: Active ou désactive la simulation de carburant pour la course.
* **Capacité du réservoir (unités)**: Unités maximales de carburant que le véhicule peut contenir (par défaut: `100.0`).
* **Temps au tour réf. (sec)**: Temps au tour de référence consommant exactement la valeur de référence (par défaut: `6.0`).
* **Conso. tour réf. (unités)**: Unités de carburant consommées lors d'un tour de référence (par défaut: `4.0`). Les tours plus rapides consomment davantage.
* **Réserve mini aux stands (unités)**: Niveau maximal de carburant autorisant un arrêt aux stands (par défaut: `25.0`). Un arrêt est refusé si le niveau est supérieur.
* **Temps mini arrêt aux stands (sec)**: Durée minimale du tour pour valider un arrêt aux stands (par défaut: `10.0`).
* **Temps maxi arrêt aux stands (sec)**: Durée du tour accordant un plein complet à 100 % (par défaut: `16.0`). Les tours plus lents sont considérés comme des sorties de piste sans ravitaillement.
* **Détection par caméra**: Avec la caméra Lap Counter, les arrêts aux stands sont détectés automatiquement lorsque le temps se situe dans la fenêtre des stands. Pendant l'arrêt aux stands, les jauges de carburant affichent le ravitaillement en temps réel. Consultez le guide **Carburant et Stands**.

