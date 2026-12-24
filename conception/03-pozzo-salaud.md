# « Pozzo le robot... gros salaud ! » : fiche de conception

Statut : validée ; le scénario a ensuite évolué au fil des retours, le fichier HTML fait foi.

## Intention

Suite de « Pozzo ! » : le robot du syndic dilapide l'argent des copropriétaires au poker, avec la CB de l'agence. Satire du syndic, environ 65 secondes.

## Règles visuelles

- Fil de fer sur fond noir, faces cachées par le noir.
- Pozzo est le seul élément coloré. Décor, joueuses, couple Picon, CB et terminal sont en traits blancs et gris ; les plans se distinguent par l'intensité du trait.
- Joueuses glamour, façon cinéma des années 30 : robes longues, gants, tailleur cintré, talons, coiffures crantées, regard assuré. Ni lingerie, ni pose suggestive, ni cadrage sur les corps.

## Déroulé

| Temps | Scène |
|---|---|
| 0–14 s | Travelling dans un salon Art déco : haut plafond, cheminée allumée, canapés. Quatre joueuses autour d'une table de poker : une au porte-cigarette, deux complices qui échangent des regards, une debout en tailleur. |
| 14–22 s | Porte en bois des années 30, à deux battants, panneaux géométriques et poignées en éventail. Elle s'ouvre. Pozzo apparaît de face, en contre-plongée, bras croisés, nœud papillon, sûr de lui : première couleur du film. Après 3 secondes sur ce plan, il sourit : « Ce soir les filles, je sors ma grosse mécanique ! » |
| 22–29 s | Un zip descend tout seul le long de son torse et s'arrête à la taille. Le torse s'ouvre sur un moteur à vapeur (bielles, pistons, volant, engrenages) qui bat les cartes à toute vitesse, puis cale. Une carte retombe seule. La joueuse au porte-cigarette, sans lever les yeux : « C'est tout ? » Il pose la CB « Agence Pozzo » sur la table : « C'est pour moi. Enfin, pour les copropriétaires. » |
| 29–47 s | La partie : Pozzo perd et surchauffe. Le terminal affiche « Ravalement : 120 000 € », puis « Ascenseur : 380 000 € ». |
| 47–59 s | M. Picon lit son relevé, sa femme derrière lui : « Charges exceptionnelles : champagne ». Il hurle : « Pozzo... gros salaud ! » |
| 59–65 s | Doigt d'honneur du robot, puis titre de fin. |

## Approches

- **Retenue : fil de fer de « L'Étoile Noire »** (classe `Fil`), avec le robot et le couple redessinés d'après « Pozzo ! ».
- Écartée : rendu plein de « Pozzo ! », contraire au fil de fer demandé.
- Écartée : images dessinées à plat, sans mouvement de caméra possible.

## Réalisation

- Fichier autonome `docs/scenarios/03-pozzo-salaud.html`, Three.js local, image fonction du temps (`?t=`, « Rejouer »).
- Bouton de démarrage : « Entrez, Monsieur Pozzo ».
- Jazz des années 30 composé en code.
- `docs/index.html` n'est modifié qu'à la publication.
