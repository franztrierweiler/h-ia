# Snow-Wars : conception (validée le 2026-12-28)

## Intention
Faire rire par le décalage : Sixtine, pilote de X-wing, voyage dans un TER bondé avec le sérieux d'une mission. Suite de « L'Étoile Noire », dont l'animation reprend les codes.

## Demandé par l'utilisateur
- Sixtine arrive à Chambéry en TGV, puis prend le TER pour Moûtiers.
- a) Le TGV arrive en gare, vu de face, impressionnant comme une puissante machine.
- b) Sixtine descend, habillée en pilote de X-wing.
- c) Elle monte dans le TER ; les autres passagers sont en doudounes et la regardent curieusement.
- d) Le TER démarre, le titre s'affiche : « Snow-Wars - la guerre des places assises ».

## Déroulé (environ 45 s)
- 0-12 s : nuit, neige, deux phares au loin ; le TGV grossit de face, en contre-plongée, jusqu'à remplir l'écran. Panneau « CHAMBÉRY ». Générique LED.
- 12-22 s : porte, vapeur, bottes, puis Sixtine en entier (casque, visière, combinaison orange). Son nom s'affiche.
- 22-36 s : TER « MOÛTIERS » plein ; les têtes se tournent l'une après l'autre ; gros plans d'un enfant bouche bée et d'une dame aux sourcils levés ; Sixtine impassible.
- 36-45 s : le TER démarre et s'éloigne ; la neige s'étire comme en hyperespace. « SNOW-WARS », puis « LA GUERRE DES PLACES ASSISES ». Fin sur le titre.

## Choix proposés et validés
- Fil de fer blanc sur noir, couleurs rares, textes LED verts, musique électronique originale calculée par le navigateur.
- Aucun dialogue. Doudounes en couleur.
- Visage et casque de Sixtine repris ; jambes et marche à créer.

## Approches
- Retenue : fichier autonome `docs/scenarios/04-ter-moulins.html`, avec copie des fonctions utiles.
- Écartée : module commun, car il impose de modifier « L'Étoile Noire », déjà en ligne.

## Contraintes
- L'image est une fonction du temps (`dessine(t)`, `?t=`, « Rejouer ») ; ouverture figée sur la première image, avec un bouton de démarrage.
- Lisible en format paysage et en format portrait.
- `docs/index.html` et les autres scénarios ne changent pas. Pas de fusion dans `main` sans demande.

## Hors périmètre
La bataille pour les places, les dialogues, l'arrivée à Moûtiers.

## Laissé au réalisateur
Cadrages, durées exactes, nombre et apparence des passagers, texte du bouton, musique.

## Ajout du 2026-12-28 (demande de l'utilisateur)
- TGV plus détaillé, avec les marquages « SNCF », « TGV » et « ALSTHOM ».
- Plan de profil de 6 s intercalé à 12 s : travelling du nez à la première voiture. Durée totale : 51 s ; la suite du déroulé est décalée de 6 s.
- Marquages du TGV réduits de moitié. Face avant du TER redessinée.
- Après le titre, une tête de petit chat surgit, dit « Dans vos salles dès aujourd'hui », tire la langue et s'en va ; le titre revient. Durée totale : 57,5 s.
