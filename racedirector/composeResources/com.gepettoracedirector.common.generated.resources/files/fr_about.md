# Gepetto Race Director

**Gepetto Race Director** est l'application compagnon officielle de **Gepetto Slot Car Lap Counter**, conçue pour les passionnés et clubs de slot racing nécessitant un système de gestion de course (RMS) complet et performant.

Tandis que le Gepetto Slot Car Lap Counter assure le comptage optique des tours et le chronométrage via la caméra d'un appareil ou un PC équipé d'une webcam USB, **Race Director** prend en charge l'organisation globale : gestion des séries, attribution des voies, classements de championnats, télémétrie avancée et diffusion sur plusieurs écrans.

---

## 🏎️ Fonctionnalités Clés

* **Compagnon Officiel de Gepetto Lap Counter** :
  Connexion directe avec le système optique **Gepetto Slot Car Lap Counter** par WebSockets haute vitesse pour recevoir les déclenchements de tours en temps réel.
* **Intégration Billboard sur TV** :
  Lorsque **Gepetto Lap Counter** s'exécute sur un téléviseur, son mode **Billboard** peut se connecter à Race Director pour afficher en direct le **Classement (Leaderboard)** et le chronométrage de la manche (**Heat Live Timing**).
* **Formats de Courses & Rotations de Séries** :
  Prise en charge de multiples modes de rotation : **Round Robin**, **Friendly Round Robin** (pauses équilibrées), **European Round Robin** (alternance des voies paires/impaires), **Manches Simples** et **Contre-la-Montre Solo**.
* **Télémétrie en Temps Réel & Tableaux de Bord** :
  Temps par voie en direct, décompte automatique, calcul des écarts avec le leader, records du tour et graphiques de régularité.
* **Affichages Classement & Heat Live Timing** :
  Tableaux d'affichage adaptatifs à fort contraste conçus pour les écrans de stand, téléviseurs et projecteurs.
* **Configuration des Circuits** :
  Concepteur de tracés multi-voies (1 à 8 voies) avec couleurs personnalisées, longueurs de pistes et calibrage de secteurs.
* **Pilotes, Écuries & Championnats** :
  Profils de pilotes, écuries de relais pour courses d'endurance et championnats avec règles de jokers (décomptes).
* **Historique, Statistiques & Exportation** :
  Archivage chronologique des épreuves avec analyse tour par tour et export vers **CSV**, **Excel (.xlsx)** et rapports **PDF**.
* **Multilingue & Multiplateforme** :
  Disponible sur macOS, Windows, Linux et Android, entièrement localisé en 6 langues.

---

## 🌐 Architecture & Écosystème

Gepetto Race Director repose sur une **Architecture Client-Serveur** :
* **Moteur Serveur** : Gère l'état de la course, les chronos, les rotations et la base de données.
* **Interface Client** : Interface réactive Compose Multiplatform en local ou sur plusieurs appareils via Wi-Fi.
* **Intégration Lap Counter & Billboard TV** : Se synchronise avec l'application **Gepetto Slot Car Lap Counter** (sur smartphone, tablette ou PC avec webcam USB). Lorsqu'il tourne sur un téléviseur, le **Billboard** du Lap Counter se connecte à Race Director pour diffuser le **Leaderboard** et le **Heat Live Timing** en direct.

---

## 📖 Aide & Documentation

Pour des guides pas à pas et des tutoriels de prise en main, ouvrez le manuel intégré via **Aide -> Guide de l'utilisateur** dans le menu principal.
