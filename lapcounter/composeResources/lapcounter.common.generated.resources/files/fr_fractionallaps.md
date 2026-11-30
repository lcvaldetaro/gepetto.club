# Tours Finaux Fractionnés : Décompte Précis pour Tous les Pilotes

Dans les courses de slot car traditionnelles, lorsqu'un vainqueur franchit la ligne d'arrivée ou que le chronomètre expire, la manche prend fin immédiatement. À cet instant, les autres pilotes sont souvent au milieu de leur tour. À la fin d'une manche au temps, le meneur est souvent lui aussi au milieu de son tour. Sans les tours fractionnés, ils ne reçoivent aucun crédit pour ce tour incomplet.

La fonctionnalité **Tours Finaux Fractionnés** résout cela en calculant ou en enregistrant la portion incomplète du dernier tour de chaque voiture éligible sous forme de pourcentage (de 0% à 99% par paliers de 1% en centièmes de tour), attribuant ainsi des totaux de tours effectifs comme **9.58 tours** ou **9.5 tours**.

Les voitures éligibles sont les voitures des voies actives :
* **Manche aux Tours** : Toutes les voitures, sauf le gagnant. Le gagnant a terminé tous les tours de la manche.
* **Manche au Temps** : Toutes les voitures, y compris le meneur.

---

## ⚙️ Options de Configuration du Circuit

Vous pouvez configurer les tours fractionnés dans la **Configuration du Circuit**. Trois options fonctionnent ensemble selon une hiérarchie dépendante :

1. **Tours Finaux Fractionnés** (Par défaut : **DÉSACTIVÉ**)
   * L'interrupteur principal de la fonctionnalité.
   * Lorsque cette option est **DÉSACTIVÉE**, le comptage habituel par tours entiers s'applique, exactement comme auparavant. Les deux options subordonnées ci-dessous sont désactivées et grisées.
   * Lorsque cette option est **ACTIVÉE**, les tours fractionnés sont appliqués à toutes les voitures éligibles.

2. **Calcul Automatique** (Par défaut : **DÉSACTIVÉ**)
   * *Disponible uniquement si Tours Finaux Fractionnés est ACTIVÉ.*
   * Lorsque cette option est **ACTIVÉE**, Lap Counter calcule automatiquement le pourcentage du tour fractionné pour chaque voiture éligible en fonction du choix de l'option **Autoriser l'Arrivée**.
   * Lorsque cette option est **DÉSACTIVÉE**, l'option « Autoriser l'Arrivée » est désactivée. À la fin de chaque manche, une **boîte de dialogue manuelle** s'affiche pour permettre aux commissaires d'attribuer les pourcentages à l'aide de boutons pas-à-pas `-10 / -1 / +1 / +10` (0% à 99%) en fonction de la position physique des voitures sur le circuit.

3. **Autoriser l'Arrivée** (Par défaut : **DÉSACTIVÉ**)
   * *Disponible uniquement si Tours Finaux Fractionnés et Calcul Automatique sont tous deux ACTIVÉS.*
   * Détermine la méthode de calcul automatique :
   * Lorsque cette option est **DÉSACTIVÉE**, le courant de la piste est immédiatement coupé à la fin de la manche. La fraction est calculée à partir du temps de course écoulé lors de ce tour divisé par le temps au tour moyen du pilote.
   * Lorsque cette option est **ACTIVÉE**, le drapeau à damier signale la fin de la manche, mais l'alimentation de la piste reste **ALLUMÉE**. Chaque voiture éligible est autorisée à terminer son dernier tour (un seul passage comptabilisé). Dans une manche au temps, cela inclut le meneur. La fraction est calculée à partir du temps écoulé avant la fin de manche divisé par le temps réel de ce tour final. Ce dernier passage n'ajoute pas un tour complet.

---

## 🧮 Formules de Calcul Automatique

Lorsque le Calcul Automatique est **ACTIVÉ**, la fraction est calculée selon le choix de l'option **Autoriser l'Arrivée** :
* **`racingTime`** : Le temps pendant lequel la voiture a roulé activement sur la piste durant son tour incomplet avant la fin de la manche. Toute neutralisation de piste (drapeau jaune / pause) est strictement exclue de `racingTime`.
* **`avgLapTime`** : Le temps au tour moyen calculé sur l'ensemble des tours terminés par ce pilote dans la manche en cours.
* **`lapTime`** : Le temps total du dernier tour une fois que la voiture franchit la ligne d'arrivée pendant la période d'arrivée.

Le pourcentage (**`pct`**) est calculé ainsi (arrondi à l'inférieur au centième de tour près, 1% ou 0..99) :

### 1. Autoriser l'Arrivée est DÉSACTIVÉ (Calcul par Tour Moyen)
```
Pourcentage = (racingTime / avgLapTime) × 100%
```

* **Exemple** : Si le temps moyen d'un pilote est de 10,0 secondes et qu'il avait roulé pendant 5,8 secondes sur son dernier tour au moment où la manche se termine :
  * Ratio = 5,8 s / 10,0 s = 0,58
  * Pourcentage = **58%** (0,58 tour)
* Si le pilote comptait 9 tours terminés, son résultat effectif final est de **9.58 tours**.

### 2. Autoriser l'Arrivée est ACTIVÉ (Calcul par Tour Final Réel)
```
Pourcentage = (racingTime / lapTime) × 100%
```

* **Exemple** : La manche se termine et la piste reste alimentée. Une voiture roulait depuis 5,8 secondes sur son dernier tour au moment de la fin de manche. Elle continue et franchit la ligne d'arrivée avec un temps au tour de 10,0 secondes :
  * Ratio = 5,8 s / 10,0 s = 0,58
  * Pourcentage = **58%** (0,58 tour)
* Chaque voiture n'est comptabilisée qu'une seule fois durant la période d'arrivée. Ce passage donne seulement la fraction. Il n'ajoute pas un tour complet, et l'application n'ajoute pas son temps au **Temps Total** du pilote.
* Dès que toutes les voitures éligibles ont franchi la ligne (ou après un délai de sécurité), le courant se coupe et les résultats sont validés.
* Le délai de sécurité commence à la fin de la manche. Il est égal au temps au tour maximal de la piste, avec un minimum de 20 secondes.
* Pour arrêter la période d'arrivée avant la fin du délai, appuyez sur l'icône du **Bouton d'Alimentation**. Les voitures qui n'ont pas franchi la ligne reçoivent **0%**.

### Mesures de Sécurité
Lorsque **Autoriser l'Arrivée** est **DÉSACTIVÉ** :
* **Voitures à l'arrêt ou sorties de piste** : Si `racingTime` atteint ou dépasse le Temps de Tour Maximal configuré pour la piste, ou si le ratio est supérieur ou égal à 1,0, le tour fractionné est remis en toute sécurité à **0%**.
* **Aucun tour terminé** : Si un pilote n'a complété aucun tour complet, la fraction est par défaut de **0%**.

Lorsque **Autoriser l'Arrivée** est **ACTIVÉ** :
* **Dernier tour trop lent** : Si `lapTime` dépasse le Temps de Tour Maximal configuré pour la piste, le tour fractionné est de **0%**.
* **Aucun passage après la manche** : Si la voiture ne franchit pas la ligne avant la fin du délai de sécurité, le tour fractionné est de **0%**.
* **Aucun passage pendant la manche** : Si la voiture n'a pas franchi la ligne pendant la manche, le tour fractionné est de **0%** et l'application n'attend pas cette voiture. Un tour complet n'est pas nécessaire. Un seul passage pendant la manche suffit.

---

## 📝 Mode de Saisie Manuelle (Calcul Automatique DÉSACTIVÉ)

Lorsque le Calcul Automatique est **DÉSACTIVÉ**, les commissaires de course enregistrent manuellement les positions des voitures :

1. **Coupure Immédiate de Piste** : Le courant de la piste est instantanément coupé à la fin de la manche.
2. **Dialogue des Tours Fractionnés** : Une boîte de dialogue s'ouvre sur les écrans Caméra et Commissaire, affichant les voies des voitures éligibles, les noms des pilotes, les couleurs des voies et les tours terminés. Dans une manche au temps, elle affiche toutes les voies actives.
3. **Réglage Pas-à-Pas** : Les officiels ajustent le pourcentage (**0% à 99%**) avec les boutons pas-à-pas `-10 / -1 / +1 / +10`.
4. **Confirmation de Sécurité** : Toucher « Passer » ou fermer la boîte affiche une invite de confirmation :
   > *« Voulez-vous vraiment ne pas ajouter de tours fractionnés aux couloirs qui n'ont pas gagné ? »*

   Dans une manche au temps, le message est :
   > *« Voulez-vous vraiment ne pas ajouter de tours fractionnés ? »*

   Cela évite d'abandonner accidentellement les résultats de course.

---

## 🏆 Affichage des Résultats et Classement

* **Tours Effectifs** : Les tours fractionnés sont affichés en notation décimale : ex. **9.58** (pour 9 tours + 58%), **9.5** (pour 9 tours + 50%) ou **9** (si le tour fractionné est à 0%).
* **Résultat de la Manche** : L'application trie les pilotes selon leurs tours effectifs dans la manche, au centième de tour près (0.01 tour). Si deux pilotes ont le même total, le pilote qui a terminé le premier ce nombre de tours complets est devant.
* **Classement Général** : Pour chaque pilote, l'application additionne les tours effectifs de toutes les manches. Le pilote avec le total le plus élevé est premier. Les places dans les manches ne donnent pas de points. Seuls les tours comptent. L'écran **Résultats de la Course** et le **Panneau** affichent le classement général.
* **Égalités au Classement Général** : Si deux pilotes ont le même total, au centième de tour près, le pilote avec le **Temps Total** le plus bas est devant.
* **Temps Total** : La somme des temps de tous les tours complets que l'application a comptés pour le pilote, dans toutes les manches. Dans chaque manche, le temps commence quand la voiture franchit la ligne pour la première fois, et non au signal de départ. Il n'inclut pas le dernier tour partiel.
* **Tours Finaux Fractionnés DÉSACTIVÉ** : Ces règles s'appliquent aussi. Les totaux ne contiennent alors que des tours complets.

---

## 🔗 Intégration avec Race Director

Lorsque **Race Director** est connecté :
* Race Director synchronise automatiquement les options fractionnées de la piste lors du démarrage de la course.
* La caméra conserve ces réglages après la déconnexion.
* Lorsque Race Director contrôle la course, Race Director envoie les résultats des manches au Lap Counter. L'écran **Résultats de la Course** et le **Panneau** calculent le classement à partir de ces résultats, selon les règles de ce guide.
* Le panneau **Race Director** affiche le classement calculé par Race Director. Si Race Director utilise d'autres règles de classement, les deux classements peuvent être différents.
