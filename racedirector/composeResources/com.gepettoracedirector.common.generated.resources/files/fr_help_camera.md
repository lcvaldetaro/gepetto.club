# 📷 Utilisation de la Caméra Gepetto avec Race Director

**Gepetto Race Director** fonctionne en parfaite synergie comme application compagnon de **Gepetto Slot Car Lap Counter**. L'application Lap Counter transforme la caméra d'un appareil (smartphone, tablette ou PC avec webcam USB) en passerelle de capteurs optiques, tandis que Race Director gère les règlements de course, les rotations de manches, les tableaux d'affichage et la télémétrie.

---

## 🏗️ 1. Installation Physique de la Caméra

1. **Positionnement de la Caméra** : Placez votre appareil de prise de vue (smartphone ou PC avec webcam USB surélevée) directement au-dessus de la ligne d'arrivée, orienté verticalement vers les voies du circuit.
2. **Éclairage** : Assurez un éclairage régulier et homogène sur la zone de détection afin de maximiser la précision optique.
3. **Lancement de l'Application Caméra** : Ouvrez l'application **Gepetto Slot Car Lap Counter** et activez le mode de chronométrage optique / passerelle caméra.

---

## 🌐 2. Connexion Réseau & Découverte

1. **Même Réseau Local** : Vérifiez que les deux appareils (l'ordinateur exécutant **Race Director** et l'appareil exécutant **Lap Counter**) sont connectés au **même réseau Wi-Fi** ou sous-réseau local. (Remarque : si Lap Counter et Race Director fonctionnent tous deux sur PC, ils peuvent également être exécutés sur le même PC.)
2. **Découverte Automatique** : La caméra Lap Counter diffuse automatiquement sa présence sur le réseau local via mDNS et WebSockets haute vitesse.

---

## 🛠️ 3. Configuration de la Caméra sur Votre Circuit

> **Conseil** : Le **circuit par défaut** défini dans Race Director est déjà préconfiguré pour la **Caméra Gepetto** dès le départ — c'est entièrement plug-and-play ! Connectez simplement les deux appareils au même réseau local.

Cependant, si vous souhaitez ajuster les réglages, ajouter des caméras supplémentaires ou configurer un circuit personnalisé :
1. Rendez-vous dans **Setup -> Circuits** dans Race Director.
2. Sélectionnez votre circuit et cliquez sur **Modifier le Circuit** (ou créez-en un avec **`+ Ajouter un Circuit`**).
3. Dans la section **Interface de Chronométrage par Caméra**, cliquez sur **`+ Caméra Gepetto`**.
4. Définissez le nom de service ou laissez la valeur par défaut pour une détection automatique.
5. Cliquez sur **Enregistrer le Circuit**.

---

## 🔍 4. Vérification de la Connexion

Suivez ces étapes pour vous assurer que Race Director et la Caméra Gepetto communiquent correctement :

1. **Initialiser une Course** :
   - Sélectionnez **Direction de Course** (depuis le menu supérieur sur Bureau ou la barre de navigation sur Mobile/Tablette).
   - Sélectionnez votre circuit configuré et ajoutez les pilotes participants.
   - Cliquez sur **🏁 Initialiser la Session de Course**.
2. **Vérifier la Barre d'Outils de Course Active** :
   - Lorsque l'écran **Course Active** s'affiche, observez le **Badge d'État de la Caméra** dans la barre supérieure. Une icône verte ou la mention `CONNECTED` confirme la liaison WebSocket active.
3. **Tester l'Instantané de Calibrage (`📷 SNAP`)** :
   - Cliquez sur le bouton **`📷 SNAP`** dans la barre d'outils.
   - Race Director envoie une commande à l'appareil photo pour capturer une image de référence d'arrière-plan.
   - La prise de vue réussie valide la communication bidirectionnelle.

---

## 🏎️ 5. Déroulement des Manches & Chronométrage en Direct

* **Départs Synchronisés** : Cliquez sur **▶️ Démarrer** dans Race Director (ou déclenchez le départ depuis l'application Lap Counter). Le compte à rebours et les chronomètres se synchronisent automatiquement.
* **Détection Instantanée des Tours** : Dès qu'une voiture franchit la ligne sous la caméra, les impulsions optiques sont transmises en temps réel à Race Director.
* **Télémétrie en Temps Réel** : Race Director calcule instantanément les temps au tour, meilleurs tours, écarts par rapport au leader et met à jour les écrans spectateurs.

---

## ⏱️ 6. Synchronisation des Tours Fractionnés & Priorité

* **Synchronisation Automatique** : Race Director synchronise automatiquement le mode de tours fractionnés (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) avec la caméra au lancement de la course.
* **Maintien des Réglages** : La caméra conserve ces paramètres même après s'être déconnectée de Race Director.
* **Une Caméra par Piste** : La synchronisation des tours fractionnés prend en charge une caméra par piste.
* **Compatibilité des Versions** : Les anciennes versions de caméra sans gestion des fractions renvoient de façon sécurisée une fraction `0` à Race Director.
* **Règle de Priorité** : En mode automatique, si la caméra et Race Director s'accordent sur le nombre de tours complets d'une voie, Race Director adopte la fraction rapportée par la caméra. En cas de divergence, Race Director utilise son propre calcul.
