# 🏁 Écran de Direction de Course

L'écran de **Direction de Course** est accessible en sélectionnant **Direction de Course** depuis l'écran d'**Accueil** (via le menu supérieur sur Bureau ou la barre de navigation sur Mobile/Tablette). C'est le centre de commande où vous définissez les pilotes participants, configurez les règles de course, sélectionnez le circuit et lancez les sessions.

---

## 📱 Dispositions Adaptatives selon les Appareils

Race Director adapte dynamiquement sa disposition selon la taille et l'orientation de l'écran :

* **Bureau et Mode Paysage Large (≥ 720dp)** :
  - Affiche une disposition **côte à côte à 2 colonnes** :
    - **Colonne Gauche** : **Pilotes de Course** (Bassin de pilotes et commandes d'effectif).
    - **Colonne Droite** : **Configurateur de Session de Course** (Championnat, format Course/Événement, Circuit, Mode Démo et Initialisation).
* **Mobile en Mode Portrait et Écrans Compacts (< 720dp)** :
  - Affiche une disposition intuitive **avec Onglets (Tabs)** :
    - Onglet **🏁 Contrôle de Course** : Configuration de la base de données, championnat, format de course, circuit et mode démo.
    - Onglet **👥 Pilotes de Course (N)** : Recherche, ajout, mise en réserve et mélange des pilotes. Comprend le bouton d'accès rapide : **"Terminé, aller à la Configuration 🏁"**.

---

## 👥 1. Pilotes de Course (Bassin de Pilotes)

Gère l'effectif des pilotes pour la session :
* **Participants Sélectionnés** : Pilotes programmés pour participer à la course.
* **Pilotes Disponibles** : Pilotes enregistrés dans la base de données actuellement en réserve.

### Commandes :
* **Bouton `+`** : Ajoute un pilote disponible aux **Participants Sélectionnés**.
* **Bouton `−`** : Retire un pilote participant et le renvoie aux **Pilotes Disponibles**.
* **Tout Ajouter** : Déplace immédiatement tous les pilotes enregistrés vers la liste des participants.
* **Tout Supprimer** : Renvoie immédiatement tous les participants en réserve.
* **Aléatoire** : Mélange aléatoirement l'ordre des participants. **Important** : Les plannings de manches sont générés dans l'ordre exact de cette liste. Le mélange évite que les mêmes pilotes s'affrontent constamment lors de manches consécutives.
* **Barre de Recherche** : Filtrage rapide par nom.

---

## ⚙️ 2. Configurateur de Session de Course

1. **Sélecteur de Base de Données Active** *(Admin Uniquement)* : Changez directement d'instance de base de données.
2. **Sélection du Championnat** : Associez les scores à une ligue ou sélectionnez **Aucun (Indépendant)**.
3. **Mode Course ou Événement** : Basculez entre formats individuels de **`Course`** ou tournois multi-épreuves d'**`Événement`**.
4. **Sélection du Circuit** : Choisissez le circuit. Affiche un badge caméra (📷) lorsque des caméras optiques sont configurées.
5. **Case Activer le Mode Démo** : Simule les temps au tour de manière logicielle pour les tests hors ligne.
6. **Bouton 🏁 Initialiser la Session de Course** : Initialise la session sur le serveur et redirige vers le tableau de bord en direct.
