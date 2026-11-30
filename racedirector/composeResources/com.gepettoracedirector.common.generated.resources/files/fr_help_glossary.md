# 📖 Glossaire et Termes

Explication des concepts clés et de la hiérarchie dans **Gepetto Race Director** :

---

## ⏱️ Manche (Heat)
Une **Manche** est un segment individuel de temps ou de tours d'une course.
* **Déroulement** : Un groupe de pilotes (un par voie) court simultanément sur la piste.
* **Rotation** : À la fin de la manche, les pilotes changent de voie avant la manche suivante.

---

## 🏁 Course (Race)
Une **Course** est la compétition globale régie par un modèle de règles.
* **Composition** : Une Course est composée d'une série de **Manches**.
* **Classement** : L'application cumule les tours et temps de toutes les manches pour déterminer le vainqueur.

---

## 🏆 Événement (Event)
Un **Événement** rassemble **plusieurs Courses** consécutives lors d'une même réunion (ex. *Qualifications* ➔ *Course Sprint* ➔ *Course Principale*).

---

## 📅 Championnat
Une **Championnat** est un championnat de ligue qui cumule les points sur plusieurs réunions.

---

## 🏎️ Voie et Piste
* **Voie (Lane)** : Une fente physique sur la piste repérée par un numéro (1–8) et une couleur.
* **Piste (Track)** : La configuration globale du circuit.

---

## 👥 Pilote et Équipe
* **Pilote** : Profil individuel de compétiteur.
* **Équipe** : Groupe de pilotes pour les courses par équipes.

---

## 🔄 Style de Rotation
Règle régissant le changement de voies des pilotes (ex. *Round Robin*).

---

## 🎮 Mode Démo
Mode simulé générant automatiquement des tours fictifs.

---

## 🏁 Derniers tours fractionnaires et Autoriser à terminer
* **Derniers tours fractionnaires** : Règles de comptabilisation des tours incomplets à la fin d'une manche, mesurés en centièmes de tour (0..99).
* **Calcul automatique** : Calcule automatiquement les fractions à partir des chronos (ACTIVÉ) ou ouvre un dialogue de saisie manuelle pour consigner les positions (DÉSACTIVÉ).
* **Autoriser à terminer** : Maintient le courant sous drapeau à damier pour boucler le tour en cours (ACTIVÉ) ou coupe le courant immédiatement (DÉSACTIVÉ).
