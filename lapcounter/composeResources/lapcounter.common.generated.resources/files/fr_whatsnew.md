# Nouveautés dans Gepetto Slot Car Lap Counter

Bienvenue dans la toute dernière mise à jour ! Nous vous présentons l'application compagnon Race Director Race Management System (RMS), ainsi que des améliorations pour le contrôle à la télécommande sur TV, les tours fractionnés, les alertes de temps, les drapeaux personnalisables, les prises connectées et les réglages caméra. Voici ce qui a changé :

---

## 🏁 Race Director : Application Compagnon de Gestion de Course (RMS)
* **Gestion Complète de Course** : Gepetto Race Director est le système officiel de gestion de course (RMS) compagnon de la caméra Lap Counter.
* **Synchronisation Automatique avec la Caméra** : Race Director se connecte directement à votre caméra Lap Counter via votre réseau Wi-Fi local. La caméra assure le chronométrage et la détection optique, tandis que Race Director gère les formats de course, l'attribution des pistes et les classements.
* **Rotations Avancées des Pilotes** : Organisez des compétitions multi-pilotes avec rotation automatique sur toutes les pistes, incluant Round Robin, Round Robin Européen, Round Robin Amical et schémas personnalisés.
* **Championnats et Bases de Données** : Gérez les pilotes, équipes, saisons, championnats aux points et l'historique complet des courses avec export vers Excel et CSV.
* **Télémétrie en Direct & Panneaux Spectateurs** : Diffusez les classements et la télémétrie en temps réel sur téléviseurs, tablettes, ordinateurs et navigateurs web sur le réseau local.
* **Disponible Maintenant** : Installez l'application sur Android depuis Google Play, ou utilisez-la sur ordinateur (macOS et Windows). Consultez la bannière Race Director sur l'écran d'accueil pour en savoir plus !

---

## 📺 Contrôle de Course à la Télécommande sur Android TV & Panneau Interactif
* **Contrôle Intégral à la Télécommande** : Démarrez les manches et déclenchez des interruptions directement depuis la télécommande de votre Android TV ou Fire TV sur l'écran Panneau.
* **Touches Lecture et Pause** : Appuyez sur Lecture pour lancer le compte à rebours de 5 secondes jusqu'au départ ; appuyez sur Pause ou Stop pour interrompre la course avec coupure de courant.
* **Touche Polyvalente Intelligente** : Les télécommandes avec touche unique Lecture/Pause démarrent à l'arrêt, interrompent en course, reprennent en pause et annulent les comptes à rebours.
* **Raccourcis Directs Effacer & Photo** : Le retour rapide (<<) réinitialise la manche et l'avance rapide (>>) prend une nouvelle photo de référence à l'arrêt.
* **Barre D-Pad Universelle** : Les télécommandes sans touches multimédias (comme Chromecast avec Google TV) accèdent aux boutons Départ/Interruption, Effacer et Photo avec le D-Pad Bas.
* **Bannière d'Interruption Visible** : Une bannière jaune haute visibilité "INTERRUPTION DE COURSE" s'affiche sur le Panneau lors de chaque neutralisation.
* **Annonces Vocales Localisées** : Écoutez les avertissements parlés en français, anglais, portugais, espagnol, allemand ou italien.
* **Nouvel Onglet "TV" dans le Guide** : Consultez le nouvel onglet "TV" du Guide utilisateur pour toutes les instructions relatives à la télécommande.

---

## 📷 Principales Innovations Caméra & Contrôle de Course

### 1. Tours Finaux Fractionnés : Décompte Précis pour Tous les Pilotes
* **Résolution au centième** : Les pilotes reçoivent des points pour la partie incomplète de leur dernier tour. Dans une manche aux tours, cela s'applique à tous les pilotes sauf le gagnant. Dans une manche au temps, cela s'applique à tous les pilotes, y compris le meneur. Les fractions sont calculées et affichées au centième de tour près (résolution 1/100 de tour, 0% à 99%), produisant des totaux précis comme **9.58 tours**.
* **Calcul automatique ou saisie manuelle** : Activez **Tours Finaux Fractionnés** dans **Configuration du Circuit** pour calculer les fractions automatiquement (avec ou sans l'option **Autoriser l'Arrivée**) ou les renseigner via les boutons pas-à-pas `-10 / -1 / +1 / +10` (0 à 99) du dialogue de fin de manche.
* **Classement** : Les classements et panneaux d'affichage trient les pilotes selon le total de leurs tours dans toutes les manches, au centième près. Si deux pilotes ont le même total, le pilote avec le temps total le plus bas est devant. Lorsque Race Director contrôle la course, le panneau **Race Director** affiche le classement de Race Director, qui peut utiliser d'autres règles de classement.
* **Guide dédié** : Consultez l'onglet **Tours Fractionnés** dans le Guide de l'utilisateur pour tous les détails, formules et règles de classement.

---

### 2. Annonce Vocale Personnalisée du Temps Restant pour Manches au Temps
* **Avertissement de Temps Configurable** : Les courses par temps (`HeatType.TIME`) prennent désormais en charge une annonce vocale personnalisable du temps restant avant la fin de la manche (par exemple « 30 secondes restantes » ou « 1 minute restante »).
* **Granularité à la Seconde & Raccourcis Rapides** : Configurez n'importe quelle valeur de 0 à 600 secondes directement dans **Configuration de Piste**, avec des raccourcis rapides en un clic (`[ Désactivé ] [ 15s ] [ 30s ] [ 45s ] [ 60s ] [ 90s ] [ 120s ]`). Définir à 0 seconde désactive l'annonce.
* **Option d'Activation Globale** : Activez ou désactivez facilement l'avertissement sonore dans **Paramètres (⚙️) -> Alertes Vocales -> Annonce d'avertissement de fin de manche** sans modifier les réglages de la piste.
* **Synchronisation Réseau** : Le compte à rebours d'avertissement est diffusé de manière autoritaire par la caméra serveur vers tous les écrans Commissaire, Tabellone et Direction de Course connectés.

---

### 3. Drapeaux de Course Personnalisables & Gestion de 5 États
Vous pouvez désormais personnaliser les couleurs des drapeaux pour les cinq états de manche (Avant le Départ, En Course, En Pause, Dernier Tour et Terminé) directement dans **Configuration de Piste -> Drapeaux de Course**. Cette mise à jour introduit la détection automatique du « Dernier Tour » avec affichage du drapeau blanc et annonces vocales pour les manches au nombre de tours et au temps, des visuels de drapeaux flottants à fort contraste avec contour noir, ainsi qu'une synchronisation en direct sur les écrans Caméra, Contrôle de Course, Commissaire et Panneau d'Affichage.

---

### 4. Automatisation de l'Alimentation Piste avec Prise Connectée
* **Compatibilité Matérielle Shelly** : Compatible avec les relais et prises connectées Shelly de 1ère et 4ème Génération (ex. Shelly 1, Shelly Plus 1, Shelly Plug).
* **Installation Wi-Fi Facile** : Installez le module sur votre réseau local via l'application officielle Shelly et découvrez son adresse IP locale directement dans l'application.
* **Configuration dans l'App** : Renseignez l'IP dans **Paramètres (⚙️) -> Interrupteur Intelligent**, touchez **Tester le commutateur** et vérifiez l'état en ligne en temps réel.
* **Gestion Automatisée de la Course** : Le courant de piste s'active à 0 seconde du compte à rebours de départ, se coupe instantanément lors d'une interruption (pause) et s'éteint automatiquement dès la fin de manche.
* **Onglet Dédié dans le Guide** : Consultez le nouvel onglet **Interrupteur Intelligent** dans le Guide de l'Utilisateur pour toutes les explications pas à pas.

---

### 5. Direction de Course Intégrée à la Caméra & Télémétrie en Direct
* **Télémétrie sur l'Écran Caméra** : Appuyez sur **Direction de Course** directement dans l'écran de la caméra pour afficher le tableau des classements en direct.
* **Suivi en Temps Réel** : Visualisez les tours, les meilleurs chronos et les écarts sans avoir besoin d'un second appareil Commissaire.

---

### 6. Réglage Fin des Zones de Détection & Sensibilité
* **Ajustement Uniforme de Hauteur** : Modifiez la hauteur de toutes les zones de détection en même temps grâce au sélecteur à l'écran (`📐 Hauteur: [ − ] 20% [ + ]`).
* **Réglage Précis de la Sensibilité** : Ajustez la sensibilité par paliers précis de 1% (`⚡ Sensibilité: [ − ] 10% [ + ]`) pour éliminer les faux tours ou capter les voitures foncées.
* **Positionnement Libre** : Déplacez librement les zones de détection sur l'écran pour suivre les lignes d'arrivée décalées ou en courbe.
* **Réinitialiser la Détection avec Dialogue de Confirmation** : La barre inférieure propose le bouton **Réinitialiser la détection** (↺) avec boîte de dialogue de confirmation (*« Voulez-vous vraiment réinitialiser la détection ? »*), rétablissant en toute sécurité les zones, hauteur, sensibilité et ligne de base.
