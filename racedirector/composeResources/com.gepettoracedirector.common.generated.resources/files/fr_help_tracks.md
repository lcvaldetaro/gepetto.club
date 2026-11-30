# 🏎️ Setup et Éditeur de Circuits (`Setup -> Pistes`)

Gérez les configurations de circuits de slot car, les couleurs de voies et les interfaces matérielles.

---

## 📱 Disposition Adaptative
* **Bureau et Paysage Large (≥ 720dp)** : Vue maître-détail avec liste des circuits à gauche et résumé détaillé à droite.
* **Mobile en Portrait et Compact (< 720dp)** : Cartes de circuits défilables. Touchez une carte pour voir les détails ou ouvrir l'éditeur.

---

## 🛠️ Commandes du Setup des Circuits
* **`+ Ajouter un Circuit`** : Créer une nouvelle configuration de circuit.
* **`Modifier le Circuit`** : Ouvrir le circuit sélectionné dans l'Éditeur de Circuit.
* **`Supprimer le Circuit`** : Supprimer définitivement le circuit de la base de données.

---

## 🎨 Fonctions de l'Éditeur de Circuit
* **Propriétés** : Nom, résolution des sections de piste (par défaut : 100).
* **Concepteur de Voies** : `+ Ajouter une Voie` et `Supprimer` (configure de 1 à 8 voies physiques), Réordonner (`▲` / `▼`), couleurs personnalisées de fond/texte, longueurs de voie.
* **Valeurs par défaut des tours fractionnaires** :
  - Définit les préférences de la piste (**Derniers tours fractionnaires**, **Calcul automatique**, **Autoriser à terminer**).
  - Lors de l'enregistrement, ces réglages sont automatiquement envoyés aux caméras **Gepetto Lap Counter** connectées via `UPDATE_TRACK`.
* **Interface de Chronométrage par Caméra** :
  - **`+ Caméra Gepetto`** : Configurer des caméras optiques haute vitesse via WebSocket pour la caméra connectée de **Gepetto Slot Car Lap Counter**.
* **Barre d'Action** : `Enregistrer le Circuit`, `Enregistrer Comme Nouveau (Copie)`, `Annuler`, `Rétablir`, `Fermer`.
