# ⚙️ Paramètres Système (`Paramètres`)

L'écran **Paramètres** vous permet de personnaliser l'apparence visuelle, la langue, les liaisons réseau et les sauvegardes de base de données :

---

## 🎨 1. Thème de l'Application

Personnalisez l'affichage visuel de l'interface :
* **🖥️ Thème Système** : S'adapte automatiquement au mode clair ou sombre de votre système d'exploitation.
* **☀️ Mode Clair** : Fond clair à fort contraste idéal pour les courses en journée et les pièces bien éclairées.
* **🌙 Mode Sombre** : Thème sombre idéal pour les stands, la direction de course et les écrans de scores.

---

## 🌐 2. Langue & Localisation

* **Sélecteur de Langue** : Changez la langue de l'interface à tout moment.
* **Langues Prises en Charge** : Français, Anglais, Allemand (*Deutsch*), Espagnol (*Español*), Italien (*Italiano*) et Portugais (*Português*).
* **Par Défaut du Système** : Choisissez *Système* pour adopter automatiquement la langue de votre système d'exploitation.

---

## 🖥️ 3. Configuration Serveur & Réseau

Ces réglages gèrent la communication sur votre réseau Wi-Fi local. Race Director peut fonctionner comme serveur ou client sur Desktop et Android :
* **Sur Desktop** : Le serveur local est activé par défaut.
* **Sur Android** : Le serveur local est **désactivé par défaut** pour économiser la batterie et les ressources. Lorsqu'il est désactivé, l'application Android agit comme un client léger. Pour héberger des courses directement sur votre appareil Android, activez **Lancer le serveur local**.

La signification de ces champs change selon que le serveur est **ACTIVÉ** ou **DÉSACTIVÉ** :

### Lorsque le Serveur est ACTIVÉ (Cet Appareil est le Serveur Principal)
Utilisez ce mode lorsque cet ordinateur ou appareil Android héberge la course, gère la base de données et reçoit le signal de la caméra :
* **Lancer le serveur local** : Laisser **ACTIVÉ**.
* **Port du Serveur** (Par défaut : `8077`) : Le canal de communication sur **cet appareil** auquel les autres appareils se connectent.
* **Nom de Service WebSocket** (Par défaut : `racedirector`) : Le nom de diffusion de **cet appareil**. Lorsque **Gepetto Lap Counter** s'exécute sur un téléviseur, son affichage **Billboard** peut se connecter automatiquement à ce nom sans saisir d'adresse IP. Les autres écrans pour spectateurs l'utilisent également.
* **Adresse IP Locale** : Affiche l'adresse IP locale de **cet appareil** à titre informatif (en gris clair).

### Lorsque le Serveur est DÉSACTIVÉ (Cet Appareil est un Client / Écran Secondaire)
Utilisez ce mode si cet ordinateur ou appareil Android sert uniquement d'affichage pour spectateurs connecté à un autre poste principal hébergeant déjà la course :
* **Lancer le serveur local** : Mettre sur **DÉSACTIVÉ**.
* **Port du Serveur** : Le port du **serveur de course distant** (par défaut : `8077`).
* **Nom de Service WebSocket** : Le nom de service du **serveur de course distant** pour la recherche automatique (par défaut : `racedirector`).
* **Adresse IP du Serveur** : L'adresse IP du **serveur de course distant**. La saisie manuelle de l'IP n'est nécessaire que si la détection automatique par nom échoue sur votre réseau.

---

## ⚠️ 4. Zone Dangereuse & Gestion de Base de Données

*(Administrateurs uniquement / Admin Only)*

Gestion des données de course, sauvegardes et intégrité du système :
* **Exporter la BD (Export DB)** : Enregistre la base de données active dans un fichier compressé `.zip` pour une sauvegarde sécurisée ou un transfert sur un autre PC.
* **Importer la BD (Import DB)** : Restaure une sauvegarde `.zip` existante en lui attribuant un nom de votre choix.
* **Réinitialiser aux Valeurs d'Usine (Reset DB)** : Remet la base de données à zéro avec les circuits, pilotes, écuries et formats types de départ.

> **📱 Android — Fichiers & Dossiers :**
> Tous les fichiers sont enregistrés et lus depuis le dossier **Téléchargements** de votre appareil. Des noms de fichiers fixes sont utilisés afin qu'aucune boîte de dialogue de sélection n'apparaisse :
> - **Export DB** enregistre sous : `racedirector_backup.zip` *(chaque export écrase le fichier précédent)*
> - **Import DB** recherche : `racedirector_backup.zip` dans Téléchargements
> - **Export Paramètres** enregistre sous : `gepettoracedirector_settings.json` *(chaque export écrase le fichier précédent)*
> - **Import Paramètres** recherche : `gepettoracedirector_settings.json` dans Téléchargements
>
> Pour restaurer une sauvegarde depuis un autre appareil, copiez le fichier `.zip` dans votre dossier Téléchargements et renommez-le en `racedirector_backup.zip` avant de toucher Importer.

