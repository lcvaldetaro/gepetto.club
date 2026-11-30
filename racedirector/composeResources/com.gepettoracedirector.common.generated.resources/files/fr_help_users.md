# 🛡️ Setup des Utilisateurs (`Setup -> Utilisateurs`)

L'écran **Setup des Utilisateurs** permet d'administrer les comptes d'utilisateurs, leurs identifiants de connexion et leurs rôles d'accès dans la base de données active.

## Rôles / Types d\'Utilisateurs
* **Admin**: Accès complet au système, contrôles administratifs et gestion des utilisateurs.
* **Directeur (Director)**: Contrôle des sessions de course, des événements, des manches et de la télémétrie.
* **Aucun (None)**: Accès observateur / spectateur standard.

## Champs du Compte & Règles
* **Identifiant**: Identifiant unique de connexion (3 à 32 caractères, alphanumérique plus `.`, `_`, `-`, sans espaces).
* **Mot de passe**: Mot de passe du compte (minimum 4 caractères, maximum 64 caractères).
* **Nom**: Nom d\'affichage de l\'utilisateur (1 à 64 caractères).
* **Description**: Remarques ou notes optionnelles.
* **Téléphone**: Numéro de téléphone optionnel.
* **E-mail**: Adresse e-mail de contact optionnelle.
* **Délai d\'expiration de session**: Durée en heures avant expiration des identifiants sur les clients distants (par défaut : 24 heures). Prend en charge des préréglages (24 h, 7 jours, 30 jours, 1 an et Très long / 100 ans).

## Fonctionnalités
* **+ Ajouter un Utilisateur**: Créer un nouveau compte utilisateur avec sélection du rôle, délai d'expiration et validation des entrées.
* **Modifier l\'Utilisateur**: Mettre à jour le nom, le mot de passe, le téléphone, l\'e-mail, la description, le rôle ou le délai d'expiration.
* **Supprimer l\'Utilisateur**: Retirer définitivement un compte utilisateur de la base de données.

---

## 🔒 Règles de Connexion & Sécurité
* **Serveur Local (Même Appareil)**:
  - Lorsque l'application fonctionne sur le même appareil que le serveur (Desktop ou Android avec serveur local activé), le rôle **Admin** est attribué automatiquement.
  - L'option de connexion est masquée car les droits d'administration sont déjà actifs.
* **Clients Distants (Web, Android Distant, Desktop Distant)**:
  - Lors de la connexion à un serveur distant, le client démarre avec le rôle **Aucun** (invité) sauf si des identifiants valides sont enregistrés.
  - Un bouton **Connexion** apparaît dans la barre de menu ou de navigation.
  - La connexion avec des identifiants valides active le rôle **Admin** ou **Directeur** et enregistre la session localement pour la durée configurée pour cet utilisateur dans la base de données (par défaut : 24 heures).
  - Une fois le délai d'expiration écoulé, les identifiants sont automatiquement effacés et le client repasse en accès **Aucun** (invité).
  - Une fois connecté, l'option devient **Déconnexion**, permettant de terminer la session et supprimer les identifiants à tout moment.
* **Changement de Serveur**:
  - Changer de serveur réinitialise automatiquement la session précédente.

---

## 📋 Accès aux Menus par Rôle
* **Admin**: Accès complet à tous les menus, configurations, Setup des Utilisateurs, Charger une Course et Recherche.
* **Directeur (Director)**: Accès à toutes les fonctionnalités, configurations, Charger une Course et Recherche (le Setup des Utilisateurs est masqué).
* **Aucun (None / Invité)**: Accès à la Direction de Course, Télémétrie et Historique. Tous les menus de configuration, Charger une Course, Recherche et Setup des Utilisateurs sont masqués.

---

## 🖥️ Contrôle d'Accès par Écran
* **Écran Direction de Course (Aucune course en cours)**:
  - **Admin**: Options complètes de configuration plus le sélecteur de Base de Données active.
  - **Directeur (Director)**: Options complètes de configuration (le sélecteur de Base de Données est masqué).
  - **Aucun (None / Invité)**: Affiche uniquement la notification passive "Aucune course active".
* **Écran Direction de Course (Course en cours)**:
  - **Admin et Directeur**: Commandes interactives complètes (Pause, Reprendre, Manche suivante, Terminer la course, menu 3-points pour sauvegarder/exporter).
  - **Aucun (None / Invité)**: Mode d'affichage passif de la télémétrie et du classement (tous les boutons d'action et le menu 3-points sont masqués).
* **Écran Paramètres**:
  - **Admin**: Zone de Danger (Exporter, Importer et Réinitialiser la Base de Données) visible.
  - **Directeur et Aucun**: Zone de Danger masquée.
