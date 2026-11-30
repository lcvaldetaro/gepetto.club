# Instructions de configuration de course sur plusieurs appareils

Suivez ces étapes pour organiser une course de voitures de circuit avec succès en utilisant le Compteur de Tours Gepetto Slot Car. Il y aura un appareil pour la Caméra, un autre pour le Commissaire. En option, chaque pilote peut utiliser son propre appareil pour faire fonctionner le module Pilote.

### 1. Enregistrer les Pilotes
Ceci n'est à faire qu'une seule fois et est facultatif.

#### 1.1 Utilisation d'un téléphone comme caméra
À l'aide du téléphone qui servira de caméra, appuyez sur l'icône **Pilotes** et ajoutez tous les pilotes susceptibles de participer à vos courses.

#### 1.2 Utilisation d'une webcam connectée à un ordinateur
À l'aide de l'ordinateur auquel la webcam est connectée, cliquez sur l'icône **Pilotes** et ajoutez tous les pilotes susceptibles de participer à vos courses.

#### 1.3 Utilisation d'un ordinateur pour saisir à distance les noms des pilotes sur l'appareil caméra
Il peut être difficile de saisir des noms sur un petit téléphone. Suivez donc ces étapes :
*   Sur le téléphone qui servira de Caméra, appuyez sur l'icône **Caméra** et ouvrez la caméra.
*   Sur l'ordinateur, cliquez sur l'icône **Pilotes**. Lorsque l'écran des pilotes s'affiche, attendez que le message en bas indique que l'ordinateur est connecté à la caméra.
*   Saisissez les noms, et ils seront stockés sur le téléphone utilisé comme caméra.

### 2. Configurer le Circuit
Sur le même appareil, appuyez sur l'icône **Circuit** pour :
*   Définir le type de manche (**Essais**, **Manche au Temps** ou **Manche aux Tours**).
*   Définir le **Nombre de Tours** ou la **Durée de la Manche**.
*   Choisir les **Couleurs** de chaque voie.
*   Configurer le **Temps au Tour Minimum** et le **Temps au Tour Maximum** pour garantir une détection précise et éviter les faux positifs.
*   Configurez l'**Avertissement de temps (secondes)** (secondes avant la fin de la manche) pour les manches au temps (ou 0 pour désactiver).
*   Activez **Tours Finaux Fractionnés** pour créditer le dernier tour partiel en fin de manche ; activez le **Calcul Automatique** pour le calculer via les temps au tour (désactivé : saisie manuelle), et, avec celui-ci activé, activez **Autoriser l'Arrivée** pour garder la piste alimentée jusqu'au prochain passage de chaque voiture ou jusqu'à la fin d'un délai de sécurité. Dans une **Manche aux Tours**, l'application n'attend pas le gagnant.

### 3. Configurer la Course
Sur le même appareil, appuyez sur l'icône **Course** :
*   Saisissez le **Nom de la Course** (ex: « North Texas Proxy Race ») et la **Date**.
*   Définissez le **Nombre de Manches**.
    *   *Note : Un message d'erreur peut s'afficher tant que les pilotes ne sont pas sélectionnés. Le nombre total de manches doit être un multiple du nombre de pilotes.*
*   Appuyez sur l'icône **Pilotes** dans cet écran pour sélectionner les coureurs de cet événement.
    *   Le nombre de coureurs peut être supérieur au nombre de voies ; l'application effectuera automatiquement un tirage au sort et générera une rotation équitable des manches.
    *   Vous pouvez également simplement choisir le nombre de pilotes pour une course avec des pilotes sans nom.
*   **Activer / Désactiver les voies**: Touchez n'importe quel cercle numéroté de voie pour activer ou désactiver des voies spécifiques.
    *   Si vous courez avec moins de pilotes que de voies physiques (ex. 3 pilotes sur une piste 4 voies) ou devez désactiver une voie défectueuse, désactivez simplement les voies inutilisées.
    *   Les pilotes effectueront une rotation équitable uniquement sur les voies actives.
    *   Les voies désactivées sont totalement ignorées pendant la course — la caméra ne comptera aucun tour ni n'émettra de son sur ces voies, et elles apparaissent grisées dans l'en-tête de course.

### 4. Positionner la Caméra
Sur l'appareil Caméra, accédez à l'écran **Caméra** :
*   Fixez l'appareil solidement au-dessus de la piste.
*   Positionnez la caméra de manière à ce que chaque voie soit alignée avec sa **Zone de Détection Jaune** correspondante.
*   La zone de détection doit être placée légèrement *avant* la ligne physique de départ/arrivée.

### 5. Démarrer et Gérer la Course depuis l'appareil Commissaire
Sur un **second appareil**, ouvrez l'écran **Commissaire** :
*   **Vérifier la Connexion** : Vous devriez voir un message vert indiquant que l'appareil est correctement connecté à la caméra via WebSockets.
*   **Capturer Référence (Photo)** : Assurez-vous qu'aucune voiture ne se trouve sur la piste et appuyez sur « Capturer » pour enregistrer l'image de référence. Vous devriez entendre un bruit d'obturateur provenant de l'appareil caméra.
*   **Démarrer Course** : Appuyez sur le bouton « Départ ». Vous entendrez un compte à rebours de 5 secondes suivi d'un signal sonore annonçant le départ de la course !
*   **Interruptions de Course / Track Calls (Pause/Reprise)** : Pendant la manche, utilisez l'icône du **Bouton d'Alimentation** pour les interruptions de course. En appuyant dessus, la course est mise en pause, le courant de piste est coupé (si le relais connecté est présent), la détection s'arrête et le temps se fige. En réappuyant, un compte à rebours de 5 secondes se lance pour rétablir le courant et reprendre la course sans perte de tour.
*   **Fin de Manche** : Dès que l'objectif est atteint, la manche se termine automatiquement et les résultats sont enregistrés et diffusés à tous les appareils connectés (Commissaire, Pilotes, Billboard).
    *   Le classement général additionne les tours de chaque pilote dans toutes les manches. Pour les règles, consultez **Affichage des Résultats et Classement** dans l'onglet **Tours Fractionnés**.

