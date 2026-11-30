# Configuration du réseau

## Les trois rôles
Vous pouvez utiliser plusieurs appareils sur votre réseau local. Chaque appareil a l'un de ces trois rôles :

* **Caméra** : Cet appareil est fixé au-dessus de la ligne de départ/d'arrivée de la piste. Il détecte les voitures dans les zones de détection. Il envoie les données de course aux autres appareils.
* **Commissaire** : Un deuxième téléphone, une tablette ou un ordinateur sur le même réseau. L'officiel de course utilise le Commissaire pour contrôler la course. Par exemple, il démarre et arrête les manches et déclenche les Track Calls.
* **Panneau** : Un affichage pour grands écrans et Smart TV. Le Panneau reçoit les données en direct de la Caméra. Il montre aux pilotes les classements, les temps au tour, les meilleurs tours et la rotation des manches.

### Configurer plusieurs appareils

1. Connectez tous les appareils (Caméra, Commissaire et Panneau) au même routeur Wi-Fi.
2. Sur l'appareil Caméra, ouvrez l'application. Ouvrez ensuite l'écran **Caméra**.
3. Sur l'appareil Commissaire ou Panneau, ouvrez l'application. Ouvrez ensuite l'écran **Commissaire** ou **Panneau**. L'appareil trouve la Caméra et s'y connecte automatiquement.
4. Un navigateur Web ne peut pas trouver la Caméra automatiquement. Dans le navigateur, saisissez l'adresse IP et le port de la Caméra. L'écran Caméra affiche ces valeurs (par exemple `192.168.1.50:8080`). Pour une connexion manuelle, le port de la Caméra ne doit pas être 0. Voir « Connexion sur les Réseaux Wi-Fi Publics ».
5. Quand les autres écrans affichent les données de course, fixez le téléphone Caméra au-dessus de la piste. Ensuite, vous n'avez plus besoin de toucher le téléphone Caméra pour mettre en pause, réinitialiser ou configurer la course.

### Recommandations

* **Vitesse** : Pour le délai le plus court entre la Caméra et la TV, utilisez une bande Wi-Fi 5 GHz. Vous pouvez aussi utiliser un routeur local sans connexion Internet, réservé à la salle de slot.
* **Son** : L'application prononce les annonces et les données des tours. Si vous utilisez plusieurs appareils, connectez l'appareil Commissaire ou la TV au système audio de la salle. Ainsi, tous les pilotes entendent les annonces.

### Plusieurs pistes sur le même réseau Wi-Fi

S'il y a plusieurs pistes sur le même réseau Wi-Fi, chaque piste a sa propre Caméra, son propre Commissaire et sa propre TV.

Donnez à chaque piste son propre nom de service. Réglez-le dans le champ **Nom** des **Paramètres**. Ainsi, les écrans de la Piste 1 ne se connectent pas à la Caméra de la Piste 2.

1. Sur tous les appareils de la Piste 1 (Caméra 1, Commissaire 1, TV 1), ouvrez les **Paramètres**. Réglez le champ **Nom** sur `_track1._tcp` (ou `_pisterouge._tcp`).
2. Sur tous les appareils de la Piste 2 (Caméra 2, Commissaire 2, TV 2), ouvrez les **Paramètres**. Réglez le champ **Nom** sur `_track2._tcp` (ou `_pistebleue._tcp`).
3. Dans les **Paramètres**, définissez un **Nom du Circuit** pour chaque piste (par exemple « Anneau Principal » ou « Piste de Montagne »). Tous les tableaux d'affichage montrent ce nom. Ainsi, chacun voit à quelle piste son appareil est connecté.
4. Si vous utilisez un navigateur Web, saisissez l'adresse IP et le port de la Caméra de cette piste. Par exemple, `192.168.1.50:8080` pour la Piste 1 et `192.168.1.51:8081` pour la Piste 2.
