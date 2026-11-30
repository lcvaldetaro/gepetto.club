# Guide de l'Interrupteur Intelligent (Smart Switch) : Contrôle Automatisé de la Piste

Lap Counter peut se connecter directement à un relais ou interrupteur intelligent sur votre réseau Wi-Fi local pour automatiser l'alimentation électrique de votre circuit de slot car.

---

## ⚡ Exigences Matérielles

> **IMPORTANT :** L'interrupteur intelligent **doit être un commutateur Shelly (1ère Génération ou 4ème Génération / Gen 1 ou Gen 4)**.

### Appareils Pris en Charge :
* **Shelly 1ère Génération (Gen 1)** : Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (micrologiciel Gen 1).
* **Shelly 4ème Génération (Gen 4 / séries Plus / Pro)** : Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1 et relais compatibles Gen 4.
* Les prises connectées tierces ou les générations non prises en charge qui n'implémentent pas l'API REST HTTP locale standard Shelly Gen 1 / Gen 4 ne sont pas compatibles.

---

## 🏎️ Fonctionnement de l'Automatisation de Piste

Une fois configuré, Lap Counter gère l'alimentation de la piste de manière 100 % automatique pendant les courses :

1. **Départ de Manche (Compte à Rebours)** :
   * Lorsque vous appuyez sur le drapeau pour lancer une manche, un compte à rebours de 5 secondes démarre avec des bips d'avertissement (5... 4... 3... 2... 1...).
   * L'alimentation de la piste reste **ÉTEINTE** pendant le compte à rebours afin d'éviter les faux départs.
   * À 0 seconde (feu Vert / bip aigu), l'alimentation de la piste est instantanément **ACTIVÉE** et le chronométrage optique commence.

2. **Track Call (Pause / Drapeau Jaune)** :
   * Appuyer sur **l'icône Marche/Arrêt (Power)** sur l'écran Caméra déclenche un Track Call d'urgence (par exemple lorsqu'une voiture déraille ou doit être replacée).
   * L'alimentation de la piste est instantanément coupée (**ÉTEINTE**) pour stopper immédiatement toutes les voitures.
   * La détection des tours s'arrête et le chronomètre est gelé, sans perdre de tours enregistrés ni passer à la manche suivante.

3. **Reprise après Track Call** :
   * Appuyer de nouveau sur l'icône Power lance un compte à rebours de reprise de 5 secondes.
   * À 0 seconde, l'alimentation de la piste est **RÉACTIVÉE** et la course reprend normalement.

4. **Fin de Manche (Drapeau à Damiers)** :
   * Quand une manche se termine (tours complétés ou temps écoulé), l'alimentation de la piste est immédiatement **COUPÉE**.
   * Cela stoppe les voitures net, évitant les sorties de piste après la ligne d'arrivée.

5. **Réinitialisation / Nettoyage de Course** :
   * Réinitialiser ou effacer la course maintient l'alimentation de la piste éteinte en toute sécurité.

---

## 🔌 Installation & Configuration (via l'Application de l'Interrupteur)

### Étape 1 : Câblage Physique

> **AVERTISSEMENT :** COUPEZ L'ALIMENTATION ÉLECTRIQUE AVANT DE BRANCHER LES FILS. CERTAINS RELAIS SHELLY FONCTIONNENT SUR LA TENSION DU SECTEUR. LA TENSION DU SECTEUR PEUT TUER. SI VOUS N'ÊTES PAS SÛR DE SAVOIR BRANCHER LE RELAIS, FAITES APPEL À UN ÉLECTRICIEN QUALIFIÉ.

* Pour les relais à contacts secs (comme le Shelly 1 ou Shelly Plus 1), connectez les bornes **`I` (Entrée)** et **`O` (Sortie)** en série avec la ligne CC positive entre votre alimentation et les rails ou poignées de commande.
* Si vous utilisez une prise connectée Shelly Plug, branchez simplement l'alimentation de votre circuit sur la prise intelligente.

### Étape 2 : Installer l'Interrupteur via son Application
* Téléchargez et ouvrez l'application officielle du commutateur (ex. : l'application **Shelly Smart Control** pour iOS/Android).
* Suivez les instructions à l'écran dans l'application pour ajouter le nouvel appareil et le connecter à votre réseau Wi-Fi local 2,4 GHz.

### Étape 3 : Découvrir l'Adresse IP dans l'Application de l'Interrupteur
* Une fois l'installation terminée, utilisez l'application du commutateur pour découvrir l'adresse IP qui lui a été attribuée :
  1. Ouvrez l'appareil dans l'application Shelly.
  2. Rendez-vous dans **Paramètres (Settings)** -> **Informations sur l'appareil (Device Information)** / **Réseau (Network)** (ou paramètres Wi-Fi).
  3. Repérez **l'adresse IP** (par exemple : `192.168.1.120`).
* **Conseil :** Nous vous recommandons d'attribuer une adresse IP statique ou une réservation DHCP dans votre routeur ou dans l'application afin que l'adresse IP ne change jamais.

---

## 📱 Configuration dans Lap Counter

1. Ouvrez Lap Counter et accédez à **l'Écran d'Accueil**.
2. Appuyez sur l'icône **Paramètres** (⚙️) dans la barre supérieure.
3. Dans les Paramètres, allez à la section **Interrupteur Intelligent** et appuyez sur **Configurer le commutateur**. Utilisez le champ **Adresse IP du commutateur**.
4. Saisissez l'adresse IP de l'interrupteur découverte dans son application (par exemple : `192.168.1.120`).
5. Appuyez sur le bouton **Tester le commutateur**.
6. L'application communique directement avec le commutateur (`http://<ip>/shelly`) :
   * **En ligne (Vert)** : La connexion a réussi. Lap Counter affiche l'identifiant détecté (ex. : `shellyplus1-a0a3b3`) et enregistre automatiquement l'adresse IP.
   * **Inaccessible (Rouge)** : Impossible de joindre l'interrupteur. Vérifiez que l'adresse IP correspond à celle indiquée par l'application de l'interrupteur et que les deux appareils sont sur le même réseau Wi-Fi.

---

## 🛠️ Dépannage et Conseils

* **L'interrupteur apparaît comme « Inaccessible »** :
  * Vérifiez que vous pouvez ouvrir `http://<ip>/shelly` dans un navigateur sur le même appareil qui exécute Lap Counter.
  * Assurez-vous que l'isolation client (AP Isolation) est désactivée sur votre routeur Wi-Fi.
  * Vérifiez si le routeur n'a pas attribué une nouvelle IP par DHCP.
* **Vérification de la Génération du Modèle** :
  * Confirmez que votre appareil est bien un modèle Shelly de **1ère Génération (Gen 1)** ou **4ème Génération (Gen 4)**.
* **Qualité du Signal Wi-Fi** :
  * Veillez à ce que le commutateur bénéficie d'une bonne réception Wi-Fi près de votre circuit pour une réactivité instantanée du relais.
