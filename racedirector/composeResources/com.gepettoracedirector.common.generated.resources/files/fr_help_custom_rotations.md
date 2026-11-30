# 🔄 Rotations Personnalisées et Séquences de Voies (`Setup -> Rotations Personnalisées`)

Race Director propose un système complet de gestion des rotations pour créer des horaires de manches, des séquences de voies et des tableaux de participation pour circuits de 1 à 8 voies.

Accédez-y via **Setup -> Rotations Personnalisées** (juste après *Courses*) ou dans le **Centre de Gestion**.

---

## 1. Différenciation des Deux Modes Personnalisés

| Type | Badge | Description | Utilisé Dans la Course |
|---|---|---|---|
| **Tableau Matriciel** | `[ Matrix Table ]` | Tableau de correspondance avec affectation exacte des pilotes par manche et effectif (ex. USRA). | **Matrice Personnalisée (Tableau)** |
| **Séquence** | `[ Sequence ]` | Ordre cyclique des voies physiques (ex. 1 → 3 → 2 → 4) avec pauses programmées. | **Séquence Personnalisée (Round Robin)** |

---

## 2. Séquences Personnalisées (`CustomRoundRobin`)
* Progression séquentielle des pilotes le long d'une chaîne de voies définie.
* **Pauses (Voie 0)**: Permet d'intercaler des manches d'inactivité pour le ramassage ou le repos.
* Éditeur visuel interactif intégré et autonome.

---

## 3. Tableaux Matriciels (`Custom`)
* Onglets distincts par nombre de participants (ex. 4, 5, 6, 8 pilotes).
* Grille interactive avec bouton de suppression de manche `(✕)`.
* **Analyse d'équité en temps réel** (Vérification de l'équilibre des voies et manches).
* Générateurs automatiques Standard et Européen.

---

## 4. Gestion et Modèles d'Usine
* Création guidée avec choix du type (**Matrice** ou **Séquence**).
* Filtres par type et par nombre de voies.
* Préréglages d'usine protégés (`[ Défaut ]`), conservés lors des mises à jour et réinitialisations.
