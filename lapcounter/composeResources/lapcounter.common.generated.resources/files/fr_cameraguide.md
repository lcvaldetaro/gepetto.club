# Guide de Configuration de la Caméra & Détection Optique

Le **Gepetto Slot Car Lap Counter** utilise la caméra de votre appareil pour convertir les passages visuels en un chronométrage précis au tour. Suivez ce guide pour une fiabilité optimale.

---

## 1. Emplacement et Orientation de la Caméra

* **Fixation**: Placez votre smartphone (ou webcam USB d'ordinateur) au-dessus de la ligne d'arrivée (par exemple sur une passerelle), dirigé vers le bas.
* **Orientation**: Utilisez le mode **paysage (horizontal)** pour couvrir l'ensemble des voies de façon équilibrée.
* **Éclairage**: Assurez un éclairage franc, homogène et sans scintillement. Évitez les lumières rasantes projetant de longues ombres sur les voies voisines.

---

## 2. Positionnement des Zones de Détection (Liberté Totale)

Sur l'écran de la Caméra, des rectangles jaunes numérotés apparaissent: ce sont les **Zones de Détection**.

* **Déplacement Libre**: Les zones peuvent être déplacées **librement sur tout l'écran**, horizontalement comme verticalement. Elles ne sont plus bloquées dans des couloirs fixes.
* **Alignement**: Faites glisser chaque zone exactement sur la fente de sa voie correspondante.
* **Lignes Décalées**: Si votre circuit présente des lignes d'arrivée en courbe ou en décalé, ajustez chaque zone individuellement le long de la voie.

---

## 3. Réglage de la Hauteur de Zone (Contrôle Uniforme par Pas)

* **Badge Pas-à-Pas de Hauteur**: Situé directement sur l'affichage de la caméra (`📐 Hauteur: [ − ] 20% [ + ]`).
* **Ajustement Uniforme**: Appuyer sur `+` ou `−` modifie la hauteur de **toutes les zones de détection en même temps** par pas de 2% (de 10% à 60%). Toutes les voies conservent toujours rigoureusement la même hauteur uniforme.
* **Ancrage Centré**: Lors du redimensionnement, le rectangle de chaque voie s'élargit ou se réduit autour de son propre centre, préservant tout décalage vertical ou angle de perspective sur la piste.
* **Conseil**: Conservez une hauteur suffisante pour capter les voitures très rapides sans déborder sur d'autres éléments. La hauteur par défaut de 20% est idéale pour la plupart des circuits.

---

## 4. Contrôle de la Sensibilité de Détection (Réglage Pas à Pas)

Vous pouvez régler la sensibilité de détection directement via le **Badge Pas-à-Pas de Sensibilité** sur l'écran de la caméra (`⚡ Sensibilité: [ − ] 10% [ + ]`), de **3% à 40%** (valeur par défaut : **10%**).

* **Réglage Granulaire sur la Caméra**: Touchez `+` ou `−` pour modifier la sensibilité par paliers précis de **1%**. Les boutons disposent de zones tactiles élargies facilitant la sélection sur mobile comme sur ordinateur.
* **Enregistrement Automatique**: Chaque ajustement est immédiatement sauvegardé et conservé entre les sessions de l'application.
* **Chiffre Plus Petit = Plus Sensible**:
  * Un pourcentage faible (ex.: **3% à 8%**) détecte de légères variations de contraste de pixels.
  * Un pourcentage élevé (ex.: **15% à 30%**) requiert un contraste visuel plus prononcé.
* **Conseils de Réglage**:
  * **Augmenter la sensibilité (% plus bas)**: Si des voitures franchissent la ligne sans être comptabilisées (voitures très rapides ou couleurs proches de la piste).
  * **Réduire la sensibilité (% plus haut)**: En cas de tours fantômes causés par des ombres, vibrations ou variations de lumière.
* Démarrez avec la valeur par défaut de **10%**, effectuez quelques tours d'essai et affinez selon votre piste.

---

## 5. Réinitialisation des Paramètres de Détection

Pour rétablir la configuration de détection de la caméra aux paramètres par défaut :
* **Bouton Réinitialiser la détection et Confirmation** : Touchez le bouton **Réinitialiser la détection** (↺) dans la barre d'outils flottante inférieure. Une boîte de dialogue de confirmation s'affiche (*« Voulez-vous vraiment réinitialiser la détection ? Toutes les zones de détection, hauteur et sensibilité reviendront aux paramètres par défaut. »*).
* **Ce qui est réinitialisé** :
  * Toutes les zones de détection reprennent leur position centrale d'origine.
  * La hauteur de détection revient à sa valeur par défaut de **20%**.
  * La sensibilité de détection revient à sa valeur par défaut de **10%**.
  * L'image de référence (ligne de base) est effacée pour permettre un nouvel étalonnage propre.
* Ce n'est qu'en confirmant avec **Réinitialiser la détection** que les paramètres sont restaurés, évitant ainsi les réinitialisations accidentelles en pleine course.

---

## 6. Capture de l'Image de Référence ("Photo") & Départ de la Course

La caméra compare le flux vidéo continu avec une prise de vue de la piste vide (la **Ligne de Base**).

1. **Dégagez la Piste**: Retirez toutes les voitures et les mains du champ visuel.
2. **Appuyez sur Photo**: Touchez l'icône de caméra (**Photo**) dans la barre inférieure.
3. **Confirmation**: Un son d'obturateur retentit et le drapeau affiche le drapeau **Avant le départ** (rouge par défaut), signalant que le système est étalonné et prêt pour la course.
4. **Démarrer la Course**: Touchez le drapeau (ou appuyez sur Démarrer depuis un appareil Commissaire/Steward connecté) pour lancer le compte à rebours de 5 secondes. À la fin du compte à rebours, la course commence et le drapeau affiche le drapeau **En course** (vert par défaut).
5. **Fin de Manche**: Lorsque le nombre de tours ou la durée de manche est atteint, la manche s'achève automatiquement et le drapeau affiche le **Drapeau à Damiers**.

---

## 7. Direction de Course sur la Caméra & Interruptions de Course (Pause / Reprise)

Vous pouvez gérer la course directement depuis l'appareil caméra sans avoir besoin d'un appareil Commissaire séparé :

* **Volet Direction de Course**: Touchez le bouton **Direction de Course** pour ouvrir la feuille de télémétrie en direct, affichant les positions des pilotes, les tours complétés et les temps au tour en temps réel.
* **Interruption de Course / Track Call (Pause)**: Si une voiture déraille ou qu'un problème survient sur la piste, appuyez sur l'icône du **Bouton d'Alimentation** (Power).
  * La détection optique des tours s'arrête immédiatement.
  * Si un relais de prise connectée (ex. Shelly) est configuré, l'alimentation de la piste est coupée instantanément.
  * Le chronomètre de course se fige, préservant tous les tours et positions des pilotes.
  * La manche n'est **pas** terminée prématurément.
* **Reprendre la Course**: Appuyez à nouveau sur l'icône d'alimentation pour reprendre. Un compte à rebours de 5 secondes avec bips d'avertissement commence. À 0 seconde, le courant de piste est rétabli, la détection redémarre et la course continue sans à-coup exactement là où elle a été interrompue.

---

## 8. Bouton « Effacer les tours » & Confirmation de Sécurité

* **Bouton Effacer les tours**: Situé dans la barre d'outils flottante inférieure, le bouton **Effacer les tours** permet d'effacer toutes les données de course et de repartir de zéro.
* **Protection contre les clics accidentels**: En touchant « Effacer les tours », une boîte de dialogue de confirmation s'affiche demandant : *« Voulez-vous vraiment effacer les tours actuels ? Tous les tours et données de course seront réinitialisés. »*
* Ce n'est qu'après avoir confirmé par **Effacer les tours** que les tours, manches et classements seront réinitialisés, évitant ainsi toute perte accidentelle de données en plein événement.

---

## 9. Zoom, Détection de Mouvement & Réétalonnage

* **Cadrage**: Vous pouvez pincer l'écran pour zoomer et cadrer parfaitement la largeur des voies.
* **Détection Automatique de Mouvement**: L'application surveille en permanence la stabilité de la caméra. Si le support bouge, est heurté ou subit de fortes vibrations, un bandeau d'alerte apparaît à l'écran et la ligne de base optique est automatiquement réinitialisée.
* **Réétalonnage**: Chaque fois que la ligne de base est effacée (par déplacement ou réglage du zoom), assurez-vous que la piste est libre et appuyez sur **Photo** pour reprendre un cliché de référence avant la reprise.

---

## 10. Activation et Désactivation des Voies (Isolation des Voies)

Vous pouvez configurer des courses en utilisant seulement une partie des voies physiques de votre circuit (par exemple, organiser une course à 3 voitures sur une piste 4 voies, ou désactiver une voie défectueuse) :

* **Activer/Désactiver les voies** : Dans l'écran de **Configuration de Course** (🏁), touchez n'importe quel cercle numéroté de voie pour l'activer (rempli) ou la désactiver (grisé).
* **Rotation équitable automatique** : Les pilotes effectuent la rotation exclusivement sur les voies actives. Aucun pilote n'est jamais affecté aux voies désactivées dans aucune manche.
* **Isolation de détection optique** : Le détecteur optique de la caméra ignore automatiquement tout mouvement sur les voies désactivées. Les voitures passant sur les voies coupées ne déclenchent **aucun** comptage de tours, aucun signal sonore et n'entraînent pas de fin prématurée de manche.
* **Indication visuelle** : Sur l'écran Caméra, les voies inactives apparaissent grisées dans l'en-tête supérieur avec `"-"` pour le nom du pilote et les tours. Elles sont également exclues du tableau de classement en direct.
* **Persistance immédiate** : La sélection des voies est enregistrée instantanément et conservée lors du choix des pilotes nommés ou anonymes et lors de la navigation entre les écrans.
