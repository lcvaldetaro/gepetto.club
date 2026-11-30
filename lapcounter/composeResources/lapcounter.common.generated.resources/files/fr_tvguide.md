# Guide de Contrôle de Course avec la Télécommande Android TV et Fire TV

Transformez votre téléviseur grand écran en un panneau d'affichage dynamique pour les spectateurs et en console de direction de course. Lorsque vous utilisez Gepetto Slot Car Lap Counter sur **Android TV** ou **Amazon Fire TV**, suivez la télémétrie en temps réel et contrôlez les manches directement à l'aide de la télécommande.

---

## 📺 Présentation et Connexion au Circuit

* **Panneau d'Affichage en Direct**: L'écran Panneau offre un affichage plein écran des classements, des tours du meneur, de la télémétrie des pilotes et des drapeaux animés.
* **Connexion Wi-Fi Automatique**: Lorsque le téléviseur est sur le même réseau Wi-Fi local que l'appareil Caméra, l'application se connecte automatiquement via WebSockets (mDNS / Bonjour) sans configuration manuelle.
* **Gestion Automatique de l'Alimentation**: Jumelé à un interrupteur connecté Shelly Smart Switch, les commandes de la télécommande activent et coupent automatiquement l'alimentation de la piste lors des départs, interruptions et arrivées.

---

## 🎮 Contrôler les Courses avec la Télécommande

Sur l'écran Panneau, vous pouvez piloter la course à l'aide des touches multimédias habituelles sans toucher à un smartphone ou une souris :

| Touche Télécommande | Action | Comportement et Description |
|---|---|---|
| **Lecture / Play (▶)** | **Démarrer / Reprendre la Manche** | Lance le compte à rebours sonore de 5 secondes (5... 4... 3... 2... 1...). À 0 seconde, le courant est rétabli et la course commence. En cas d'interruption de course, Play lance le compte à rebours de reprise de 5 secondes. |
| **Pause (⏸) / Stop (⏹)** | **Interruption de Course (Drapeau Jaune)** | Interrompt immédiatement la course, coupe l'alimentation électrique de la piste, hisse le drapeau jaune et déclenche l'annonce vocale (*"Drapeau jaune, interruption de course !"*). Durant un compte à rebours, annule le départ. |
| **Lecture / Pause (⏯)** | **Bouton Polyvalent Intelligent** | Les télécommandes dotées d'une touche unique Lecture/Pause s'adaptent selon la situation : lance la manche si arrêté ; interrompt si en course ; reprend si en pause ; annule le compte à rebours en cours. |
| **Retour Rapide (⏮ / <<)** | **Effacer les Tours de la Manche** | Réinitialise les tours et chronos de la manche en cours (`CLEAN`). Strictement désactivé pendant la course, en pause ou lors d'un compte à rebours. |
| **Avance Rapide (⏭ / >>)** | **Prendre la Photo de Référence** | Capture une nouvelle image de référence sur la Caméra (`TAKE_PICTURE`). Strictement désactivé pendant la course, en pause ou lors d'un compte à rebours. |

---

## 🎯 Chromecast et Télécommandes Minimalistes (Barre D-Pad Universelle)

Les télécommandes minimalistes (comme celle du **Chromecast avec Google TV**) ne comportent pas de boutons Lecture, Pause ou Avance/Retour.

Pour garantir un contrôle optimal sur tous les appareils :
1. Appuyez sur le **bouton Bas du pavé directionnel (D-Pad Bas)** pour amener la sélection sur la barre de contrôle au bas de l'écran.
2. Naviguez avec **Gauche / Droite** entre :
   * **Départ / Interruption**: Bouton vert Lecture pour démarrer/reprendre ; bouton jaune Pause pour interrompre ; bouton rouge pour annuler le compte à rebours.
   * **Effacer les tours**: Efface les données de la manche quand la course est arrêtée.
   * **Prendre la photo**: Enregistre la référence des capteurs quand la course est arrêtée.
3. Appuyez sur **Sélection / Centre** pour activer le bouton en surbrillance. Les boutons sélectionnés sont mis en valeur par une bordure cyan contrastée et un léger agrandissement.

---

## 🔒 Sécurité et Protection de la Course

Afin d'éviter toute manipulation involontaire :
* **Verrouillage en Course**: Les fonctions Effacer et Prendre photo sont rigoureusement désactivées pendant le déroulement d'une manche (`started == true`).
* **Verrouillage lors d'une Interruption**: Durant une interruption (drapeau jaune), Effacer et Prendre photo restent totalement verrouillés pour empêcher toute perte de tours pendant le replacement des voitures sur le circuit.
* **Verrouillage en Compte à Rebours**: Effacer et Prendre photo sont bloqués durant les comptes à rebours de 5 secondes.
