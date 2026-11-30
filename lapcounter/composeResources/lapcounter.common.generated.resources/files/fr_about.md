# Compteur de Tours et Chronomètre Gepetto Club Slot Car

Gepetto adore les courses de voitures de circuit (slot car). Il a créé cette application pour disposer d'un chronomètre et d'un compteur de tours fiables pour ses courses. Elle ne nécessite aucune inscription et est une solution fonctionnant exclusivement sur téléphone.

Les composants principaux : une Caméra, un composant Commissaire, un composant Pilote et un composant Panneau (Billboard). Ils peuvent tous fonctionner sur un seul appareil ou être répartis sur plusieurs appareils (téléphones, tablettes, ordinateurs et téléviseurs) de votre réseau local.

*   **La Caméra** : Doit être placée au-dessus d'un pont de départ surplombant la piste.
*   **Le composant Commissaire** : Utilisé pour démarrer ou arrêter une course et visualiser les classements, les temps au tour, etc.
*   **Le composant Pilote** : Destiné à un seul pilote, il affiche ses temps au tour, son nombre de tours et son meilleur tour. Il peut également annoncer les temps au tour vocalement.
*   **Le composant Panneau (Billboard)** : Destiné à l'affichage sur grand écran, il montre dynamiquement le classement actuel de la course et les résultats provisoires de la manche en cours.

Ces composants communiquent via votre réseau local : la Caméra agit comme serveur et les autres composants s'y connectent automatiquement. Cela signifie que les appareils doivent être sur le même réseau Wi-Fi.

## Le composant Caméra
Le composant Caméra est la partie la plus importante du système. Vous commencez par prendre une photo de référence (baseline) de la piste. La caméra détecte le passage des voitures en comparant dynamiquement le flux vidéo en direct avec cette photo de référence.

Positionnez votre téléphone (ou votre webcam connectée à un ordinateur) au-dessus du pont de départ/arrivée et appuyez sur l'icône Caméra. Vous devriez voir une image de la piste avec des superpositions jaunes représentant les zones de détection. Ensuite, prenez la photo de référence. L'icône du drapeau passera du gris au rouge, signifiant que vous êtes prêt à partir. Si vous appuyez sur le drapeau rouge, il deviendra vert et commencera à compter et chronométrer les tours.

Vous pouvez pincer pour zoomer jusqu'à ce que chaque voie soit alignée avec les guides affichés dans la vue caméra. Cela fonctionne mieux si votre téléphone possède un objectif grand angle ; sinon, vous devrez peut-être placer votre téléphone plus haut. Vous pouvez ajuster les zones de détection jaunes pour les rendre plus précises. La précision du chronométrage est d'environ 1/30 de seconde, selon les performances de votre téléphone.

## Le composant Commissaire
Le composant Commissaire peut être lancé sur un autre appareil. Il suffit d'appuyer sur l'icône du drapeau quadriculé pour le démarrer. La connexion avec le composant Caméra prendra quelques secondes. Une fois connecté, vous pouvez prendre la photo de référence, démarrer ou arrêter la course, et voir les compteurs de tours et les classements de toutes les pistes directement depuis le second appareil. Appuyer sur une piste spécifique ouvrira le composant Pilote pour cette voie.

## Le composant Pilote
Vous pouvez ouvrir le composant Pilote en appuyant sur les icônes de couleur de l'écran principal ou en sélectionnant une voie dans le composant Commissaire. Dans le composant Pilote, vous verrez la plupart des informations disponibles dans le composant Commissaire, mais vous ne pourrez pas démarrer ou arrêter la course. Vous pouvez éventuellement appuyer sur l'icône du haut-parleur pour que l'appareil énonce les temps au tour à haute voix. L'utilisation d'écouteurs est recommandée.

## Le composant Panneau (Billboard)
Lorsqu'il fonctionne sur un appareil Android TV, Google TV ou Android TV (et bientôt FireTV), il permet l'affichage des classements provisoires de la course et des classements provisoires de la manche en cours. Il permet également d'afficher un composant Pilote sur grand écran. Le composant Panneau peut également fonctionner sur n'importe quel grand appareil Android, comme une grande tablette ou un ordinateur Chromebook. Vous pouvez également utiliser un ordinateur Mac ou Windows.

## Exécution de plusieurs composants sur un seul appareil
Bien que ce ne soit pas la configuration idéale, vous pouvez exécuter les composants Caméra et Commissaire côte à côte. Pour ce faire, placez votre téléphone en orientation paysage sur le pont et configurez le composant Caméra. Une fois prêt, appuyez sur l'icône **Direction de Course** pour afficher le composant Commissaire en mode écran partagé.

De même, si vous souhaitez exécuter les composants Caméra et Pilote côte à côte, configurez la caméra comme décrit ci-dessus, puis appuyez sur la zone d'information de la piste souhaitée pour lancer le composant Pilote à côté du flux de la caméra.
