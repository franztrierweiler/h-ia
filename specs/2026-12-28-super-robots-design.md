# Super Robots : conception

Fichier : `docs/scenarios/05-super-robots.html`. Branche : `anim-super-robots`.
Conception validée par Franz le 28 décembre 2026. **[décidé]** = choix de Franz ; **[proposé]** = proposition de Claude, validée avec ce document.

## Intention

Camille a un robot à construire, à chenilles et télécommandé. L'animation lui donne envie de continuer : faire des cascades, ou améliorer le robot en bricolant.

## Objectifs

- Camille reconnaît tout de suite Franz, son salon de jeu et son robot. **[proposé]**
- Il repart avec au moins une chose à faire avec le vrai robot, et le matériel pour la faire est à la maison. **[proposé]**
- Il est invité à inventer lui-même un élément. **[décidé]**

## Hors périmètre

- Plan de montage pièce par pièce à partir des 631 pièces. **[décidé]**
- Voix enregistrée, version imprimable, sauvegarde de la progression. **[proposé]**

## À éviter

- Une étape de bricolage impossible à refaire ou incompréhensible sans aide.
- Une cascade qui peut casser le robot : pas de chute de plus de 5 cm.
- Des données privées : le site est public. Seuls « Franz », « Camille » et « Nantes » apparaissent. Ni nom de famille, ni adresse, ni photo de Franz dans le dépôt.

## Approches envisagées

- **A. 3D en couleur** : robot et bricolages lisibles, mais modelage long. **Choisie [décidé], dans un style de BD à la Tintin.**
- B. Fil de fer sur fond noir : continuité avec « L'Étoile Noire », mais étapes peu lisibles.
- C. Histoire en 3D, fiches en 2D : fiches imprimables, mais on ne voit pas le montage sur le robot.

## Style : ligne claire

- Aplats de couleur, sans dégradé, sans reflet ; ombres rares, en un seul aplat.
- Contour noir d'épaisseur régulière à l'écran. La technique existe dans `03-pozzo-salaud.html` (fonction `contour`).
- Couleurs franches : jaune du robot, bleu ciel, rouge brique, vert tendre.
- Visages simples : yeux en points, sourcils courts, petit nez. Exception : les lunettes de Franz.
- Bulles blanches rectangulaires à coins légèrement arrondis, texte en capitales ; cartouches jaune pâle pour le récit (« À NANTES, UN MATIN DE DÉCEMBRE... »).
- S'inspirer du style seulement : aucun personnage, décor ou logo de Tintin.

## Personnages

- **Franz, le super maître des robots** : visage plein, front dégagé, cheveux châtains ondulés relevés sur le dessus et courts sur les côtés, lunettes rondes à épaisse monture noire, col de chemise bleu clair, pull marine à épaulettes **[décidé, d'après photo]**, pantalon bleu, chaussures Richelieu marron **[décidé]**. Cape rouge et télécommande géante en bandoulière. **[proposé]**
- **Camille** : personnage dessiné, assis en tailleur, télécommande à deux mains. **[décidé]**
- **Le robot** : bas, deux grandes chenilles triangulaires sombres de chaque côté d'un corps étroit, lumière bleu-violet au centre. Il ressemble au petit modèle en bas à droite de l'image du produit (le troisième de la rangée du bas), dont on reprend les touches jaunes et bleues. Ni tête ni bras. **[décidé]** Sur l'emballage dessiné : « ROBOT », sans marque.

## Déroulé

### 1. L'arrivée (27,5 s)

1. Cartouche et rue de Nantes : façades en tuffeau, balcons en fer forgé, toits d'ardoise, tramway qui passe, éléphant mécanique au bout de la rue, guirlandes, chat à une fenêtre, boîte aux lettres, vélo. Franz marche vers la porte, de dos, cape au vent.
2. Camille habite une maison moderne **[décidé]** : maison imaginaire des années 50 (toit en ailes de papillon, mur de pierres, claustra, hublot, poteaux obliques, teintes pastel), avec jardin, portillon et balançoire. Les commentaires (hors bulles) s'affichent sur un panneau à LED. Franz remonte l'allée. Cartouche « CHEZ CAMILLE ».
3. Gros plan : son doigt appuie sur la sonnette. Onomatopée « DRIIING ! ».
4. Personne n'ouvre : Franz allume un sabre laser (« J'AI MA CLÉ ! », « VZOUM ! ») et découpe la porte **[décidé]**. À l'allumage, l'image passe en fil de fer, comme dans « L'Étoile Noire » ; il devient Dark Vador pendant 3 s, puis tout revient en couleur **[décidé]**. Vue de l'entrée, très détaillée : la lame fait le tour, le panneau tombe (« BOUM ! »), le chat sursaute.
5.  Contre-plongée, depuis la hauteur des yeux de Camille : Franz occupe tout le cadre, ciel derrière lui. Bulle : « L'HEURE EST VENUE DE FAIRE PLUS DE ROBOTS ! » **[décidé]**
   Cartouche : « FRANZ, SUPER MAÎTRE DES ROBOTS ». **[proposé]**

### 2. Le salon (3 s) **[décidé]**

Camille dirige son robot avec la télécommande. Le robot file sur le parquet et tourne sur lui-même, sa lumière change de couleur. Décor imaginaire. **[décidé]**

### 3. Le choix

Franz : « QUE VEUX-TU FAIRE, CAMILLE ? » Deux grands boutons : « 1. DES CASCADES » et « 2. AMÉLIORER MON ROBOT ». L'image reste animée en boucle.

### 4. Choix 1 : cascades **[proposé]**

Un sous-menu de six vignettes. Chaque cascade : matériel affiché, démonstration en boucle, puis un défi.

| Cascade | Matériel | Démonstration | Défi |
|---|---|---|---|
| Le tremplin | planche, 1 livre | le robot monte la rampe et redescend de l'autre côté sur une seconde planche | ajouter un livre, sans dépasser 5 cm de haut |
| Le slalom | 5 cubes | il zigzague entre les cubes | sans en toucher un seul |
| Le pont | 2 piles de livres de même hauteur (4 cm au plus), 3 planches larges (deux rampes, un tablier), 1 feuille bleue pour la rivière | il traverse le pont | s'arrêter au milieu et repartir |
| Le bulldozer | 6 cubes légers (carton ou mousse) en mur | il fonce et le mur s'écroule | pousser tous les cubes derrière une ligne de ruban adhésif |
| Sur une chenille **[décidé]** | 1 planche étroite, 2 livres (4 cm au plus) | il prend son élan, monte sur la butte d'un seul côté et roule penché sur une chenille | rouler le plus loin possible |
| Le grand saut **[décidé]** | 1 planche large, 2 livres, 1 oreiller | il prend son élan sur la planche, saute et finit dans l'oreiller | éloigner l'oreiller |

Les capacités du vrai robot (pente, largeur, force) ne sont pas mesurées : pentes douces, planches larges d'au moins deux fois le robot, et mention « Règle la pente si ton robot glisse ».

Conseil affiché une fois : « Joue par terre, jamais sur une table. »

### 5. Choix 2 : améliorations

Un sous-menu de quatre vignettes, plus « Invente la tienne ! ». Chaque amélioration montre le matériel, puis 3 ou 4 étapes ; à chaque étape, l'élément se monte sur le robot. Une mission courte termine. Chasse-neige et drone militaire **[décidé]**, les autres **[proposé]**.

| Amélioration | Matériel | Étapes | Mission |
|---|---|---|---|
| Chasse-neige | carton, ruban adhésif, 2 élastiques | couper un rectangle ; le plier en V ; coller deux languettes derrière ; fixer à l'avant avec les élastiques | pousser des boules de papier |
| Drone militaire | carton, feutres, paille, attaches parisiennes, élastiques | découper et colorier une carrosserie camouflage ; fixer 4 hélices en carton avec les attaches ; coller l'antenne en paille ; poser sur le dos avec les élastiques | retrouver trois drapeaux cachés |
| Dépanneuse | carton, ficelle, trombone, ruban adhésif | plier un bras en triangle ; nouer la ficelle au bout ; accrocher le trombone en crochet ; fixer à l'arrière | remorquer une petite voiture |
| Explorateur de Mars | carton, papier aluminium, paille, ruban adhésif | couper deux panneaux ; les couvrir d'aluminium ; les relier par la paille ; fixer sur le dos | rapporter un « caillou » |

- Le drone est un robot de reconnaissance, sans arme, et reste au sol.
- Les éléments se fixent sur le corps central, entre les chenilles, et dépassent à l'avant, à l'arrière ou au-dessus. Ils sont démontables et ne touchent jamais les chenilles.
- Ils restent légers : le robot est petit et bas.
- « Demande à un adulte pour découper » apparaît avec la première étape de découpe.
- Ligne facultative « Tu as des LEGO Technic ? », à n'afficher qu'après le test réel d'un connecteur. Désactivée par défaut.
- **Invente la tienne [décidé]** : le robot tourne avec un emplacement « ? » en pointillés, entouré de carton, ciseaux et ruban. Franz : « ET MAINTENANT, INVENTE LA TIENNE ! »

### Navigation

- « Suivant » et « Précédent » dans les étapes : Camille avance à son rythme.
- « Retour au choix » toujours visible après l'introduction ; « Rejouer » reprend au début.
- Boutons utilisables au doigt et au clavier, lisibles sur téléphone.

## Contraintes techniques

- Règles du projet : un fichier HTML autonome, Three.js local, objets modelés en code, aucun fichier externe, page figée sur la première image avec un bouton de démarrage : « DRIIING ! ».
- Chaque scène est une fonction du temps : `dessine(scene, t)`. `?t=` fige l'introduction ; `?scene=<nom>&t=` fige toute autre scène. `?t=` seul garde son sens actuel.
- Son : sonnette et musique synthétisées, lancées après le clic de démarrage. À l'arrivée, house filtrée dans l'esprit de Daft Punk, composition originale **[décidé]**, qui s'éteint quand Franz est entré et laisse place à une mélodie très douce **[décidé]**.
- `docs/index.html` ne change pas.

## Contrôle de ressemblance

Les portraits de Franz, de Camille et du robot sont montrés à Franz avant la construction des scènes. Les images de référence restent hors du dépôt ; elles sont fournies dans la conversation.

## Laissé au constructeur

Durées exactes hors celle du salon, cadrages, détails du décor, mélodie, noms internes des scènes.

## Vérification

- Captures de chaque scène et de chaque étape avec `?scene=&t=`, en 16/9 et en format téléphone vertical.
- Parcours complet des deux branches, avec retour au choix, à la souris et au clavier.
- Aucune erreur dans la console.
