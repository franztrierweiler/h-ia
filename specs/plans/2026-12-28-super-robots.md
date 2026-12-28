# Super Robots : plan de réalisation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** produire l'animation interactive « Super Robots », en 3D couleur style ligne claire : une introduction, puis des cascades ou des améliorations du robot au choix de Camille.

**Architecture:** un seul fichier HTML autonome. Chaque scène est une entrée de `SCENES` avec sa durée et sa fonction `dessine(t)` ; un petit navigateur passe de l'une à l'autre. Les textes et boutons sont du HTML posé sur le canevas.

**Tech Stack:** Three.js local (`docs/vendor/three/`), HTML/CSS, Web Audio. Vérification par captures Chrome sans fenêtre.

**Spec:** `specs/2026-12-28-super-robots-design.md`

## Global Constraints

- Fichier créé : `docs/scenarios/05-super-robots.html`. Ni `docs/index.html` ni les autres scénarios ne changent.
- Branche `anim-super-robots`. Ni push ni fusion dans `main` sans demande.
- Pas de CDN, de modèle externe, de son enregistré ni d'image externe. Photos de référence hors du dépôt.
- Aplats sans dégradé ni reflet, contour noir régulier. Aucun élément repris de Tintin.
- Données affichées : « Franz », « Camille », « Nantes » seulement. Aucune marque.
- `SCENES[x].dessine(t)` ne dépend que de `t` : pas d'état conservé, pas de `Math.random()` (utiliser `hasard()`).
- Textes exacts : « L'HEURE EST VENUE DE FAIRE PLUS DE ROBOTS ! », « FRANZ, SUPER MAÎTRE DES ROBOTS », « QUE VEUX-TU FAIRE, CAMILLE ? », « 1. DES CASCADES », « 2. AMÉLIORER MON ROBOT », « ET MAINTENANT, INVENTE LA TIENNE ! », « DEMANDE À UN ADULTE POUR DÉCOUPER », « JOUE PAR TERRE, JAMAIS SUR UNE TABLE ».
- Le salon dure 3 s. Aucune hauteur de cascade au-dessus de 5 cm.

## Review Focus

1. Téléphone vertical (390 × 844) : visages, bulles et boutons entiers, sans chevauchement. Tâches 2 à 6.
2. Clics rapides ou répétés sur « Suivant », « Retour au choix », « Rejouer » : une seule scène et une seule musique à la fois. Tâche 4.
3. `?scene=` inconnue, `?t=` non numérique ou au-delà de la fin : une image valide. Tâche 1.
4. Navigation au clavier : le focus suit la nouvelle scène, jamais sur un bouton caché. Tâche 4.
5. Son indisponible : l'animation continue. Tâche 7.

## Vérification commune

`capture.sh <requête> <largeur> <hauteur> <sortie.png>`, dans le dossier temporaire de la session : sert `docs/` sur le port 8123, ouvre `scenarios/05-super-robots.html?<requête>` dans Chrome sans fenêtre (`--headless=new --use-angle=swiftshader --enable-unsafe-swiftshader --virtual-time-budget=8000`), enregistre l'image et affiche les erreurs de console. Chaque image est regardée, en 1280 × 720 et 390 × 844. Attendu partout : zéro erreur.

`parcours.mjs`, au même endroit : pilote Chrome par le protocole DevTools (WebSocket de Node, sans dépendance), clique, tape au clavier et lit `document.body.dataset.scene` et `dataset.etape`.

---

### Task 1: socle, style et portraits

**Files:** Create `docs/scenarios/05-super-robots.html`

**Interfaces — Produces:**
- `SCENES: Record<string, { duree: number, boucle?: boolean, dessine(t: number): void }>`, `affiche(nom: string, t: number): void`
- `aplat(couleur): Material`, `forme(geo, couleur, parent, x, y, z): Mesh` (aplat et contour, d'après `contour` de `03-pozzo-salaud.html`)
- `creeFranz()`, `creeCamille()` → `{ g: Group, tete: Group, bouche(k: number), bras(gauche: Vector3, droite: Vector3) }`
- `creeRobot()` → `{ g: Group, supports: { avant, arriere, dessus: Group }, roule(distance: number), lumiere(couleur: string) }`. Avant du robot vers +z, sol à y = 0, 1 unité = 10 cm.
- `bulle(texte, ancre: Vector3)`, `cartouche(texte)`

- [ ] Écrire `capture.sh`, le lancer. Attendu : page introuvable.
- [ ] Créer la page : canevas, bouton de démarrage « DRIIING ! », lecture de `?scene=` et `?t=`. Scène par défaut `arrivee` ; scène inconnue → `arrivee` ; `t` ramené dans [0, durée], 0 s'il n'est pas un nombre.
- [ ] Modeler Franz, Camille et le robot selon la section « Personnages » de la conception.
- [ ] Ajouter la scène `portraits`, accessible seulement par `?scene=portraits` : les trois côte à côte.
- [ ] Capturer `scene=portraits` dans les deux formats, plus `scene=xyz`, `t=abc`, `t=999`. Attendu : images valides.
- [ ] **Arrêt : montrer les portraits à Franz et corriger jusqu'à son accord.**
- [ ] Commit : `Super Robots : socle et personnages en ligne claire`

### Task 2: l'arrivée à Nantes

**Interfaces — Consumes:** tâche 1. **Produces:** `SCENES.arrivee`, durée 14 s, `T` : `rue: [0, 6]`, `sonnette: [6, 8.5]`, `porte: [8.5, 14]`.

- [ ] Modeler la rue : tuffeau, balcons en fer forgé, ardoise, tramway, éléphant mécanique, guirlandes, chat, boîte aux lettres, vélo.
- [ ] `rue` : cartouche « À NANTES, UN MATIN DE DÉCEMBRE... », Franz de dos, cape au vent. `sonnette` : gros plan du doigt, « DRIIING ! ». `porte` : ouverture, contre-plongée à 1,2 m du sol, cartouche du nom, puis bulle.
- [ ] Capturer à t = 0, 3, 7, 9, 11, 13.9. Attendu : à 11, Franz domine l'image et ses lunettes sont visibles.
- [ ] Commit : `Super Robots : arrivée de Franz à Nantes`

### Task 3: le salon

**Interfaces — Produces:** `SCENES.salon`, durée 3 s ; `decorSalon: Group`, réutilisé par les tâches 4 à 6.

- [ ] Modeler le salon de la conception. Camille assis en tailleur, télécommande à deux mains ; le robot file, tourne sur lui-même, sa lumière change.
- [ ] Capturer à t = 0, 1, 2, 2.9. Attendu : Camille et le robot entiers dans les deux formats.
- [ ] Commit : `Super Robots : Camille pilote son robot`

### Task 4: choix et navigation

**Interfaces — Produces:**
- `va(nom: string, etape = 0): void` : seule fonction qui change de scène ; annule la boucle en cours, met à jour `document.body.dataset.scene` et `dataset.etape`, place le focus sur le premier bouton visible.
- `boutons(liste: { texte: string, action: () => void }[]): void`
- `SCENES.choix` (boucle), `SCENES.cascades` et `SCENES.ameliorations` (sous-menus à vignettes). Enchaînement automatique : `arrivee` → `salon` → `choix`.

- [ ] Écrire `parcours.mjs` : démarrer, attendre `choix` (sous 20 s), ouvrir chaque sous-menu, revenir, 10 clics rapides, « Rejouer », puis le même trajet avec Tab et Entrée. Assertions : `dataset.scene` attendu à chaque pas, une seule boucle active (`window.__boucles === 1`), focus sur un bouton visible.
- [ ] Le lancer. Attendu : échec, `choix` jamais atteint.
- [ ] Écrire `va`, `boutons` et les trois scènes. « Retour au choix » visible partout après l'introduction ; zones cliquables d'au moins 44 px.
- [ ] Relancer. Attendu : réussite. Capturer `choix`, `cascades`, `ameliorations`.
- [ ] Commit : `Super Robots : choix de Camille et navigation`

### Task 5: les quatre cascades

**Interfaces — Consumes:** `va`, `boutons`, `creeRobot`, `decorSalon`. **Produces:** `CASCADES: { nom, titre, materiel: string[], defi: string, duree: number, dessine(t) }[]`, noms `tremplin`, `slalom`, `pont`, `bulldozer`, ajoutées à `SCENES`.

- [ ] Remplir `CASCADES` avec les matériels et défis du tableau de la conception ; conseils « JOUE PAR TERRE, JAMAIS SUR UNE TABLE » et « Règle la pente si ton robot glisse ».
- [ ] Animer chaque démonstration en boucle de 6 à 8 s. Les chenilles suivent le sol et la planche ; la chute des cubes du bulldozer est calculée en fonction de `t`.
- [ ] Capturer chaque cascade à 3 instants. Attendu : robot jamais enfoncé dans un objet, matériel et défi lisibles.
- [ ] Ajouter les quatre scènes à `parcours.mjs`, lancer. Attendu : réussite.
- [ ] Commit : `Super Robots : quatre cascades`

### Task 6: les améliorations

**Interfaces — Consumes:** `robot.supports`, `va`, `boutons`. **Produces:** `AMELIORATIONS: { nom, titre, materiel: string[], etapes: string[], mission: string, support: 'avant'|'arriere'|'dessus', monte(etape: number, t: number): void, mission3d(t: number): void }[]`, noms `chasse-neige`, `drone`, `depanneuse`, `mars` ; `SCENES.invente` ; `LEGO = false`.

- [ ] Remplir `AMELIORATIONS` avec le tableau de la conception. Avertissement adulte sur la première étape de découpe. La ligne « Tu as des LEGO Technic ? » ne s'affiche que si `LEGO` vaut `true`.
- [ ] Modeler chaque élément en carton. À chaque étape, la pièce apparaît, se plie ou se fixe sur son support, sans toucher les chenilles. Après la dernière étape, la mission.
- [ ] « Précédent » et « Suivant » changent `etape` ; `?scene=drone&etape=2&t=1` fige une étape. « Précédent » est absent à l'étape 1.
- [ ] `invente` : robot tournant, « ? » en pointillés, carton, ciseaux, ruban, bulle de Franz.
- [ ] Capturer chaque étape de chaque amélioration, plus `invente`. Attendu : l'étape se comprend sans lire le texte.
- [ ] Ajouter toutes les étapes, dans les deux sens, à `parcours.mjs`, lancer. Attendu : réussite.
- [ ] Commit : `Super Robots : améliorations en carton et invention libre`

### Task 7: son et contrôle final

**Interfaces — Produces:** `joueMusique(): void`, `sonne(): void`, sur le modèle de `04-ter-moulins.html`.

- [ ] Sonnette à `T.sonnette`, mélodie originale enjouée ; arrêt et reprise propres sur « Rejouer ». Sans `AudioContext`, les deux fonctions ne font rien.
- [ ] `parcours.mjs` avec `AudioContext` supprimé, puis normal. Attendu : réussite dans les deux cas.
- [ ] Refaire toutes les captures dans les deux formats et les regarder.
- [ ] Vérifier que `git diff main --stat` ne touche que `05-super-robots.html` et `specs/`.
- [ ] Commit : `Super Robots : sonnette et musique`
