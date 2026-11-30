# Guide de l'Utilisateur de Gepetto Race Director

Bienvenue dans **Gepetto Race Director**, un système complet de gestion de courses de slot car. L'application s'intègre parfaitement avec le système de chronométrage par caméra optique de **Gepetto Slot Car Lap Counter** et les moteurs de serveur pour offrir une télémétrie en direct, la planification des manches, la gestion des effectifs, les classements de championnats et l'historique des courses.

---

## 📷 Utilisation de la Caméra Gepetto avec Race Director

**Gepetto Race Director** orchestre les courses en liaison avec l'application de chronométrage optique **Gepetto Slot Car Lap Counter** :
* **Installation de la Caméra** : Placez l'appareil avec l'application Lap Counter (smartphone ou PC avec webcam USB) sur une passerelle surplombant la ligne d'arrivée.
* **Réseau** : Assurez-vous que les deux appareils sont connectés au **même réseau Wi-Fi local** (sur PC, les deux peuvent également tourner sur la même machine).
* **Configuration du Circuit** : Le circuit par défaut dans Race Director est déjà préconfiguré (plug-and-play). Pour des circuits personnalisés, rendez-vous dans **Setup -> Circuits** et ajoutez **`+ Caméra Gepetto`** sous Interface de Chronométrage par Caméra.
* **Vérifier la Connexion** :
  1. Depuis l'écran d'**Accueil**, sélectionnez **Direction de Course**, choisissez votre circuit et cliquez sur **🏁 Initialiser la Session de Course**.
  2. Sur l'écran **Course Active**, observez le **Badge d'État de la Caméra** vert dans la barre supérieure.
  3. Cliquez sur **`📷 SNAP`** pour capturer une image de calibrage et valider la communication bidirectionnelle.
* **Synchronisation** : Le lancement d'une manche synchronise le compte à rebours et la détection optique en temps réel.

---

## 🚀 Démarrage Rapide : Lancer votre Première Course

1. **Vérifier l'État du Serveur** : Vérifiez que le badge en haut à droite indique `SERVER ONLINE`.
2. **Ajouter des Données de Configuration** : Enregistrez des pilotes dans **Setup -> Pilotes**, créez un circuit dans **Setup -> Circuits** et définissez un format dans **Setup -> Courses**.
3. **Configurer la Direction de Course** : Depuis l'écran d'**Accueil**, sélectionnez **Direction de Course** et configurez vos pilotes, le circuit et le format de course.
4. **Connecter la Caméra Gepetto (Pour les Courses Réelles)** : La **Caméra Gepetto** sur le **Lap Counter** doit être sur le même réseau que le **Race Director**, et l'écran de la caméra doit être ouvert avant de lancer une vraie course. (Bien sûr, s'il s'agit simplement d'une démo, ce n'est pas nécessaire).
5. **Initialiser et Démarrer la Course** : Cliquez sur **🏁 Initialiser la Session de Course** et appuyez sur **▶️ Démarrer** dans l'écran **Course Active**.

---

## 🏁 Écran de Direction de Course

L'écran de **Direction de Course** est accessible en sélectionnant **Direction de Course** depuis l'écran d'**Accueil**.

### 📱 Dispositions Adaptatives
* **Bureau et Paysage Large (≥ 720dp)** : Disposition à 2 colonnes (**Pilotes de Course** à gauche, **Configurateur de Session** à droite).
* **Mobile en Portrait et Compact (< 720dp)** : Disposition avec onglets (**🏁 Contrôle de Course** et **👥 Pilotes de Course (N)** avec bouton d'accès rapide `"Terminé, aller à la Configuration 🏁"`).

### 1. Pilotes de Course (Bassin de Pilotes)
* **`+` / `−`** : Déplace les pilotes entre la liste des participants et la réserve.
* **Tout Ajouter / Tout Supprimer** : Gestion rapide de l'effectif.
* **Aléatoire** : Mélange la liste pour assurer des rotations équilibrées.
* **Barre de Recherche** : Filtrage instantané des pilotes.

### 2. Configurateur de Session de Course
* **Sélecteur de Base de Données Active** *(Admin Uniquement)*.
* **Sélection du Championnat** : Scores liés à une ligue ou **Aucun (Indépendant)**.
* **Mode Course ou Événement** : Bascule entre courses individuelles (`Course`) et tournois (`Événement`).
* **Sélection du Circuit** : Avec badge d'indicateur de caméras optiques (📷).
* **Activer le Mode Démo** : Simulation de télémétrie par logiciel.
* **🏁 Initialiser la Session de Course** : Initialise la course et redirige vers le tableau de bord en direct.

---

## ⏱️ Course Active : Chronométrage de Manche en Direct & Classement (`Course Active`)

### 📱 Dispositions Adaptatives du Tableau de Bord
* **Bureau et Paysage Large (≥ 720dp)** : Tableau de télémétrie complet à gauche, colonne réduite à droite (drapeau, compteur de manches, classement, records et manche suivante).
* **Mobile en Portrait et Compact (< 720dp)** : Barre supérieure avec menu d'export, état drapeau/manche, barre d'outils d'action et cartes de voies défilables.

### 🕹️ Barre d'Outils d'Action
* **`📷 SNAP`** / **`🛑 STOP`** : Capture ou arrêt de la caméra optique.
* **`▶️ Démarrer` / `⏸️ Pause` / `▶️ Reprendre`** : Lance le compte à rebours, met en pause ou reprend la course.
* **`⏩ Manche Suivante`** : Passe à la manche suivante.
* **`🔄 Redémarrer Manche`** : Réinitialise le chronomètre et les tours à zéro.
* **`⏭️ Sauter Manche`** : Termine la manche immédiatement.
* **`⏳ Reporter Manche`** : Déplace la manche à la fin du planning.
* **`🏁 Terminer Course`** : Conclut la course et enregistre les résultats finaux.

### Menu à 3 Points (Exporter)
* **Enregistrer la Course**, **Exporter en CSV**, **Exporter en Excel**, **Exporter en PDF**.

---

## 🏆 Classement en Direct (`ActiveLeaderboardView`)
* **Portrait** : 1 pilote par ligne avec télémétrie complète.
* **Paysage** : 2 pilotes par ligne dans une grille de cartes.
* **Vue Compacte** vs **Vue Grand Écran**.
* Médailles de podium, couleurs de voies, tours, écarts, moyennes, médianes et jauges de carburant.

---

## 🏎️ Chronométrage de Voie Individuelle (`ActiveLaneView`)
* **Bannière Principale** : Nom, rang en direct, tours et écarts.
* **Cartes de Temps (1 ligne avec 4 valeurs)** : **DERNIER TOUR**, **MEILLEUR TOUR**, **MOYENNE**, **RÉGULARITÉ**.
* **État du Carburant**, **Tableau des Tours avec Graphique Sparkline**, **Comparaison des Records** et **Sélecteur de Voies (`[L1]`, `[L2]`, ...)**.
* Pendant un arrêt aux stands, la jauge de carburant passe au cyan, affiche **PIT** et le niveau de carburant augmente en temps réel.

---

## 👤 Setup des Pilotes (`Setup -> Pilotes`)
Création et gestion des profils de pilotes.

---

## 🏎️ Setup et Éditeur de Circuits (`Setup -> Circuits`)
Configuration des tracés de 1 à 8 voies, couleurs, longueurs et chronométrage optique par caméra Gepetto.

---

## 🏁 Setup des Courses (`Setup -> Courses`)
Styles de rotation : Round Robin, Friendly Round Robin, European Round Robin, Single Heat, Single Heat Solo, Single Heat Solo All Lanes, Single Heat Solo All Lanes Accumulate.

---

## 👥 Setup des Équipes, Événements et Championnats (`Setup`)
Gestion des écuries, événements multi-épreuves et championnats avec règles de jokers de points.

---

## 🔍 Recherche dans la Base de Données (`Historique -> Recherche`)
Recherche en temps réel de pilotes, circuits, courses, événements, championnats et équipes.

---

## 🏁 Historique des Courses (`Historique -> Historique des Courses`)
Archive chronologique de toutes les courses terminées avec télémétrie détaillée et export CSV.

---

## 🛡️ Setup des Utilisateurs (`Setup -> Utilisateurs`)
Gestion des comptes et des rôles d'accès (**Admin**, **Director**, **None**).

---

## ⚙️ Paramètres Système (`Paramètres`)
Thèmes visuels (Clair/Sombre/Système), choix de la langue, serveur intégré (station principale vs. écran secondaire, port 8077, service racedirector pour les écrans de stand et les téléviseurs Billboard de Lap Counter) et zone dangereuse (Admin uniquement) pour la gestion des bases de données (export/import .zip et réinitialisation).
