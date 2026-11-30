# ⛽ Simulation de Carburant et Arrêts aux Stands

Race Director simule la consommation de carburant et le ravitaillement aux stands pour les courses de slot car.

---

## 1. Vue d'Ensemble

Le système de simulation de carburant comprend :
* **Consommation par Temps au Tour** : Les tours rapides consomment plus de carburant ; les tours lents en consomment moins.
* **Arrêts aux Stands par Caméra** : Les arrêts aux stands sont automatiquement détectés lors du passage sur la ligne d'arrivée via la caméra du Lap Counter.
* **Règle de Panne Sèche** : Les véhicules sans carburant reçoivent un drapeau noir et leurs tours ne sont plus comptabilisés.
* **Report de Carburant entre Séries** : Option permettant de reporter le carburant restant sur la série suivante ou de réinitialiser avec un réservoir plein à chaque manche.

---

## 2. Paramètres de Configuration

La simulation de carburant se configure dans **Setup -> Courses** :
1. Sélectionnez un format de course et cliquez sur **Modifier** (ou sur **Créer un Format de Course**).
2. Ouvrez l'onglet **"Score et Règles"**.
3. Faites défiler jusqu'à la section **"Simulation de Carburant et Arrêts aux Stands"** et activez l'option **Activer la Simulation de Carburant**.

### Paramètres

* **Capacité du Réservoir (unités)** : Capacité totale du réservoir de carburant. Valeur par défaut : `100.0`.
* **Temps au Tour Réf. (sec)** : Durée de référence du tour. Réaliser un tour à ce rythme consomme exactement le taux de référence. Valeur par défaut : `6.0` secondes.
* **Conso Tour Réf. (unités)** : Unités de carburant consommées lors d'un tour au temps de référence. Valeur par défaut : `4.0` unités.
* **Réserve Mini aux Stands (unités)** : Niveau maximal de carburant autorisant un arrêt aux stands. Au-dessus de cette valeur, le véhicule ne peut pas ravitailler. Valeur par défaut : `25.0` unités.
* **Temps Mini Arrêt Stands (sec)** : Temps au tour minimal requis pour enregistrer un arrêt aux stands. Les temps inférieurs sont considérés comme des tours normaux de course. Valeur par défaut : `10.0` secondes.
* **Temps Maxi Arrêt Stands (sec)** : Temps au tour garantissant un plein à 100%. Les temps plus longs sont considérés comme des sorties de piste (sans ravitaillement). Valeur par défaut : `16.0` secondes.

---

## 3. Consommation de Carburant par Tour

Le carburant consommé à chaque tour valide dépend du temps au tour :
* Les tours rapides demandent plus d'accélération et consomment plus de carburant.
* Les tours lents consomment moins de carburant.
* Le système applique un plancher de consommation minimale égal à 10% du taux de référence (0.1 × Conso Tour Réf.) pour que chaque tour lent consomme du carburant.
* Le niveau de carburant ne peut jamais descendre en dessous de zéro.

---

## 4. Arrêts aux Stands et Ravitaillement (Caméra Lap Counter)

Sur les circuits équipés de la caméra du Lap Counter, les arrêts aux stands sont détectés au passage sur la ligne :

1. **Vérification de Réserve** : Le carburant actuel du véhicule doit être inférieur ou égal à la **Réserve Mini aux Stands**.
2. **Fenêtre de Stand** : Le temps au tour doit être compris entre le **Temps Mini Arrêt Stands** et le **Temps Maxi Arrêt Stands**.
3. **Consommation de Course** : Le carburant standard pour le tour effectué est déduit.
4. **Ravitaillement** : Le réservoir est rempli proportionnellement au temps passé dans la fenêtre de stand :
   * Au **Temps Mini Arrêt Stands**, aucun carburant supplémentaire n'est ajouté.
   * Au **Temps Maxi Arrêt Stands**, le réservoir est entièrement rempli à 100% de la **Capacité du Réservoir**.
   * Entre le temps mini et le temps maxi, le ravitaillement est linéaire :
     `Carburant Ajouté = (Capacité Réservoir - Carburant Actuel) * (Temps au Tour - Temps Mini Stands) / (Temps Maxi Stands - Temps Mini Stands)`
5. **Protection contre Sorties de Piste** : Les tours dépassant le **Temps Maxi Arrêt Stands** sont traités comme des sorties de piste ou des retards. Aucun carburant n'est ajouté.

### Affichage du Carburant en Temps Réel Pendant un Arrêt aux Stands

La caméra du Lap Counter ne voit pas la voie des stands. Le système calcule le ravitaillement lorsque le véhicule franchit la ligne. Pendant l'arrêt aux stands, les jauges de carburant affichent le carburant que le véhicule reçoit s'il franchit la ligne à cet instant :

* L'affichage démarre lorsque le temps écoulé depuis le dernier passage sur la ligne atteint le **Temps Mini Arrêt Stands** et que le carburant est inférieur ou égal à la **Réserve Mini aux Stands**. L'indicateur de carburant passe au cyan et affiche **PIT**.
* Au **Temps Mini Arrêt Stands**, la valeur diminue d'abord du carburant consommé pour un tour de conduite. Ensuite, la valeur augmente jusqu'au **Temps Maxi Arrêt Stands**. À ce moment, le réservoir est plein.
* Lorsque le véhicule franchit la ligne, il conserve la valeur affichée à l'écran.
* Si le véhicule ne franchit pas la ligne avant le **Temps Maxi Arrêt Stands**, le système n'ajoute aucun carburant. L'affichage revient au niveau de carburant d'avant l'arrêt aux stands.
* Le temps au tour comprend le temps nécessaire pour rouler du stand jusqu'à la ligne. Quittez donc le stand avant que l'affichage n'indique 100%.
* Un véhicule arrêté sur la piste (par exemple, après une sortie de voie) affiche aussi **PIT** si son carburant est inférieur ou égal à la **Réserve Mini aux Stands**. Si ce véhicule franchit la ligne dans la fenêtre de stand, il reçoit du carburant.
* Si vous mettez la course en pause pendant un arrêt aux stands, l'affichage s'arrête. La caméra continue de chronométrer le tour. Le carburant à la ligne peut donc différer de l'affichage.

---

## 5. Comportement en Panne Sèche

Lorsque le niveau de carburant atteint zéro :
* La voie reçoit un statut **DRAPEAU NOIR** (BLACK).
* Selon la règle par défaut `DO_NOT_COUNT_LAPS`, les passages suivants sur la ligne sont rejetés et ne comptent pas dans le classement tant que le véhicule n'a pas ravitaillé.

---

## 6. Affichages Télémétrie et Interface Utilisateur

* **Course Active (`ActiveRaceView`)** :
  - Chaque ligne de voie occupée affiche une colonne ou un badge de carburant avec barre de progression et pourcentage.
  - Lors d'un arrêt aux stands, l'indicateur passe au cyan et affiche **PIT** pendant que le niveau de carburant augmente. Cela fonctionne pour les arrêts par capteurs, les arrêts en mode Démo et les arrêts avec la caméra du Lap Counter (voir la Section 4).
  - Le classement vertical affiche un badge ⛽ avec le pourcentage de carburant de chaque pilote.
* **Vue de Voie Individuelle (`ActiveLaneView`)** :
  - Affiche une carte dédiée au carburant avec jauge visuelle.
  - Affiche le niveau actuel et le pourcentage par rapport au réservoir.
  - Indicateurs de couleur : **Vert** (> 40%), **Jaune** (15%–40%), **Rouge** (≤ 15%) et **Cyan** pendant un arrêt aux stands.
  - Pendant un arrêt aux stands, la carte de carburant affiche **PIT**, et le niveau de carburant augmente en temps réel.
  - Affiche une estimation des tours restants basée sur la consommation récente.
* **Classement Général (`ActiveLeaderboardView`)** :
  - Les cartes complètes de pilote affichent un encadré avec le pourcentage de carburant.
  - Les cartes compactes affichent l'icône ⛽ avec le pourcentage de carburant.
