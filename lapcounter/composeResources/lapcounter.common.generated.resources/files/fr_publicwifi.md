# Connexion sur les Réseaux Wi-Fi Publics

## Pourquoi les appareils ne se trouvent pas sur un Wi-Fi public

Lorsque vous installez votre circuit de slot car dans un lieu public—tel qu’un hôtel, un club, un magasin de modélisme, une école ou un café—vous pouvez connecter votre téléphone Caméra et vos écrans d'affichage (tablette, ordinateur portable ou téléviseur) au même réseau Wi-Fi public, pour constater ensuite qu’ils refusent de se connecter entre eux.

Cela se produit parce que les réseaux publics sont configurés avec des barrières de confidentialité strictes pour protéger les utilisateurs les uns des autres :
- **Des cloisons invisibles entre les appareils** : Même si tous vos appareils indiquent qu’ils sont connectés au même nom de réseau Wi-Fi, le réseau public leur interdit de communiquer directement entre eux. Ils ont seulement l’autorisation de se connecter à Internet, et non à d’autres appareils situés dans la même pièce.
- **Annonces locales bloquées** : Les appareils LapCounter se découvrent normalement de manière automatique en diffusant une annonce sur le réseau local. Les réseaux publics bloquent ces annonces pour économiser la bande passante sans fil.

Heureusement, il existe trois méthodes simples pour connecter vos appareils où que vous soyez.

---

## Alternative 1 : Transformer votre téléphone en Point d’accès mobile (Recommandé)

C’est la méthode la plus simple, la plus rapide et la plus fiable lorsque vous pilotez hors de chez vous. Plutôt que de dépendre du Wi-Fi du lieu, l’un de vos téléphones crée son propre réseau sans fil privé.

Un point d’accès mobile fonctionne exactement comme une box Internet domestique : il ne comporte aucune barrière de confidentialité entre vos appareils, ce qui permet à la caméra et aux écrans de se trouver instantanément et de fonctionner sans aucun temps de latence. **Aucune connexion de données cellulaires (4G/5G) n’est nécessaire**—les appareils communiquent localement via le Wi-Fi.

### Comment le configurer :

#### Étape 1 : Activer le point d’accès sur votre téléphone
- **Sur Android** :
  1. Ouvrez l'application **Paramètres** de votre téléphone.
  2. Appuyez sur **Réseau et Internet** (ou **Connexions** sur les appareils Samsung).
  3. Appuyez sur **Point d'accès et partage de connexion**, puis sélectionnez **Point d'accès Wi-Fi**.
  4. Activez l’interrupteur.
  5. Notez le **Nom du point d’accès** (nom du réseau) et le **Mot de passe** affichés à l’écran.
- **Sur iPhone / iPad** :
  1. Ouvrez l'application **Réglages**.
  2. Appuyez sur **Partage de connexion**.
  3. Activez l’option **Autoriser d'autres utilisateurs**.
  4. Notez le **Mot de passe Wi-Fi** affiché à l’écran.

#### Étape 2 : Connecter vos autres appareils au point d’accès
1. Sur vos autres appareils (tablette du Commissaire/Steward ou écran Billboard), ouvrez les **Paramètres Wi-Fi**.
2. Sélectionnez le nom du point d’accès de votre téléphone dans la liste des réseaux disponibles.
3. Entrez le mot de passe et connectez-vous.

#### Étape 3 : Ouvrir LapCounter
- Lancez LapCounter sur tous les appareils. Les écrans du Steward et du Billboard détecteront automatiquement votre Caméra et s’y connecteront immédiatement !

---

## Alternative 2 : Connexion manuelle à l'aide de l'adresse IP et du port

Si vous devez rester sur le réseau Wi-Fi public du lieu, vous pouvez contourner la détection automatique en saisissant directement l'adresse réseau exacte de la caméra (son adresse IP et son numéro de port) sur les autres appareils.

Chaque appareil connecté à un réseau Wi-Fi reçoit une adresse numérique unique appelée **Adresse IP** (par exemple, `192.168.1.50`), et la caméra écoute les connexions sur un canal dédié appelé **Port** (comme `8080`).

> **Remarque importante sur le Port 0 :** Par défaut, LapCounter configure le port de la caméra sur `0`. Un port à `0` indique à l'appareil d'attribuer un port temporaire aléatoire et de le diffuser via la détection automatique (mDNS). Cependant, comme le Wi-Fi public bloque cette détection automatique, les autres écrans ne peuvent pas le trouver et le port `0` ne peut pas être utilisé pour se connecter manuellement. Vous devez donc d'abord définir un numéro de port fixe sur le téléphone Caméra avant de configurer les autres écrans.

### Comment le configurer :

#### Étape 1 : Définir un port fixe sur le téléphone Caméra
1. Ouvrez LapCounter sur l'**appareil Caméra**.
2. Appuyez sur l'icône des **Paramètres** (icône d'engrenage).
3. Faites défiler jusqu'aux champs **Nom**, **Adresse IP** et **Port**. Sur un téléviseur, ces champs se trouvent dans la section **WebSockets de la Caméra**.
4. Repérez le champ **Port**. S'il affiche `0`, modifiez-le pour un port fixe, tel que `8080`.
5. Quittez les Paramètres.

#### Étape 2 : Noter l'adresse IP et le port de la caméra
1. Sur l'appareil Caméra, accédez à l'écran **Caméra**.
2. Regardez en haut de l'écran (ou dans le bandeau d'information de la caméra). Vous verrez l'adresse réseau locale affichée sous ce format :
   `192.168.1.50:8080`
   - Les chiffres situés avant les deux-points (`192.168.1.50`) représentent l'**Adresse IP**.
   - Le chiffre situé après les deux-points (`8080`) représente le **Port**.

#### Étape 3 : Saisir l'adresse sur l'appareil Steward ou Billboard
1. Ouvrez LapCounter sur votre appareil secondaire (contrôleur Steward ou écran Billboard).
2. Appuyez sur l'icône des **Paramètres** (icône d'engrenage).
3. Faites défiler jusqu'aux champs **Nom**, **Adresse IP** et **Port**. Sur un téléviseur, ces champs se trouvent dans la section **WebSockets de la Caméra**.
4. Dans le champ **Adresse IP**, saisissez l'adresse IP de votre caméra (ex. : `192.168.1.50`).
5. Dans le champ **Port**, saisissez le même numéro de port configuré sur la caméra (ex. : `8080`).
6. Quittez les Paramètres. Votre appareil tentera alors de se connecter directement à la caméra sans passer par la détection automatique.

*Remarque : Si le Wi-Fi public bloque totalement les communications directes entre appareils, la connexion échouera même avec l'adresse IP saisie. Dans ce cas, appliquez l'Alternative 1 (Point d'accès mobile) ou l'Alternative 3 (Routeur portable).*

---

## Alternative 3 : Utiliser un routeur portable de voyage

Si vous organisez régulièrement des courses en club, dans des magasins ou des salles polyvalentes, un petit routeur de voyage constitue un excellent équipement.

Un routeur portable est un petit boîtier Wi-Fi très abordable qui se branche sur une prise secteur ou sur une batterie externe USB. Il crée un réseau Wi-Fi privé et autonome spécialement conçu pour votre circuit :
- Aucune connexion Internet n'est requise—LapCounter a seulement besoin du Wi-Fi local entre vos appareils.
- Il garantit une vitesse maximale et une réactivité optimale, sans aucune perturbation due à d'autres utilisateurs du lieu.

### Comment le configurer :
1. Branchez le routeur portable sur une prise ou une batterie USB.
2. Connectez votre téléphone Caméra, votre tablette Steward et votre écran Billboard au réseau Wi-Fi du routeur.
3. Lancez LapCounter sur tous vos appareils. Tout se connectera automatiquement pour une performance optimale !
