# Snow-Wars : plan de réalisation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** produire l'animation « Snow-Wars - la guerre des places assises », environ 45 s, en fil de fer.

**Architecture:** un seul fichier HTML autonome, où l'image est une fonction du temps, `dessine(t)`. Les outils de dessin, l'afficheur LED et la tête de Sixtine sont copiés de `docs/scenarios/02-etoile-noire.html`. Les décors sont des groupes Three.js visibles selon le plan en cours.

**Tech Stack:** Three.js local (`docs/vendor/three/`), canvas 2D, Web Audio. Vérification par captures Chrome sans fenêtre.

**Spec:** `specs/2026-12-28-ter-moulins-design.md`

## Global Constraints

- Fichier créé : `docs/scenarios/04-ter-moulins.html`. Ni `docs/index.html` ni les autres scénarios ne changent.
- Branche `anim-ter-moulins`. Ni push ni fusion dans `main` sans demande.
- Pas de CDN, pas de modèle externe, pas de son enregistré ; musique originale.
- Fil de fer blanc sur noir. Couleurs : combinaison orange, visière jaune, cheveux bruns, doudounes, phares, LED vertes.
- Aucun dialogue.
- `dessine(t)` ne dépend que de `t` : aucun état conservé d'une image à l'autre, aucun `Math.random()` dans l'image (utiliser `hasard()`).
- Textes exacts : « CHAMBÉRY », « MOÛTIERS », « SIXTINE », « SNOW-WARS », « LA GUERRE DES PLACES ASSISES ».

## Review Focus

1. Format portrait (390 × 844) : visages, panneaux et titre entiers dans l'image. Tâches 2 à 5.
2. « Rejouer » pendant la lecture : retour à 0, une seule musique. Tâche 6.
3. `?t=` à une limite de plan, au-delà de la fin ou non numérique : une image valide, jamais un écran noir. Tâche 1.
4. Son indisponible ou bloqué : l'image se déroule quand même. Tâche 6.
5. Redimensionnement après la fin : le titre reste affiché et centré. Tâche 5.

## Vérification commune

Le projet n'a pas de tests. L'outil de capture reste dans le dossier temporaire de la session, hors du dépôt.

`capture.sh <t> <largeur> <hauteur>` : sert `docs/` sur le port 8123, ouvre `scenarios/04-ter-moulins.html?t=<t>` dans Chrome sans fenêtre (`--headless=new --use-angle=swiftshader --enable-unsafe-swiftshader --virtual-time-budget=8000`), enregistre un PNG et affiche les erreurs de console. Chaque image est ensuite regardée. Formats : 960 × 540 et 390 × 844.

---

### Tâche 1 : socle, neige et TGV de face (0-12 s)

**Files:** Create `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes, copiés de `02-etoile-noire.html` : `v3`, `mix`, `borne`, `doux`, `hasard`, `matiere`, `regle`, `Fil`, `souple`, `cercle`, `GLYPHES`, `enPoints`, `dimensionne`, `boucle`.
- Produces :
  - `T` : repères en secondes. `tgv: [0, 12]`, `descente: [12, 22]`, `ter: [22, 36]`, `depart: [36, 45]`, `fin: 45`.
  - `dessine(t: number): void`
  - `plan(de: Vector3, a: Vector3, t0: number, t1: number, vise: Vector3): void`, qui place la caméra.
  - `neige.pose(t: number, etirement: number): void`, étirement de 0 (flocons) à 1 (traits d'hyperespace).
  - `dessineTextes(t: number): void`, qui lit `TEXTES`.
  - Groupes `gare` et `tgv` (nez vers +z, rail à y = 0).

- [ ] Écrire `capture.sh` ; le lancer à t = 0. Attendu : page introuvable.
- [ ] Créer la page : style et canevas de « L'Étoile Noire », bouton « Embarquement immédiat », « Rejouer ». `t` est ramené dans [0, `T.fin`], et vaut 0 s'il n'est pas un nombre.
- [ ] Modeler `gare` : deux quais, rails, caténaire, horloge, panneau « CHAMBÉRY ».
- [ ] Modeler `tgv` : nez effilé, pare-brise, deux phares avec halo, attelage, caisse et pantographe.
- [ ] Animer : phares seuls au loin de 0 à 3 s, approche continue, caméra au ras du quai en contre-plongée, tremblement croissant, nez plein écran vers 10 s, arrêt et vapeur à 12 s. Générique LED entre 4 et 8 s, sur le modèle existant (« Une production FTR-IA » et le nombre de lignes).
- [ ] Capturer à t = 0, 3, 6, 9, 11.9, 999 et `abc`, dans les deux formats. Attendu : aucune erreur ; le TGV domine l'image à 9 s ; 999 donne la dernière image et `abc` la première.
- [ ] Commit : `Snow-Wars : arrivée du TGV en gare de Chambéry`

### Tâche 2 : Sixtine en pied et descente du TGV (12-22 s)

**Files:** Modify `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes : `gare`, `tgv`, `plan`, `Fil`, `souple`.
- Produces : `sixtine: Group` (origine aux pieds, regard vers -z, 1,70 m casque compris), `sixtine.tete: Group`, `sixtine.marche(phase: number, ampleur: number): void`, `sixtine.expression(k: number): void` (0 : impassible, 1 : sourcil levé).

- [ ] Copier la tête, le casque, la visière, les cheveux, le buste et le gilet. Retirer manette, manche et gouttes de sueur.
- [ ] Créer bassin, jambes articulées aux hanches et aux genoux, bottes, bras le long du corps et sac de voyage.
- [ ] Animer : porte qui coulisse et vapeur (12-14 s), gros plan des bottes sur la marche (14-16 s), caméra qui remonte des bottes au visage (16-19 s), marche sur le quai (19-22 s). « SIXTINE » s'affiche sous le visage de 18 à 21 s.
- [ ] Capturer à t = 13, 15, 17, 18.8, 20.5, dans les deux formats. Attendu : visage identique à celui de « L'Étoile Noire » ; aucun membre détaché ; pied d'appui posé sur le quai ; nom entier dans l'image.
- [ ] Commit : `Snow-Wars : Sixtine descend du TGV en pilote`

### Tâche 3 : TER et passagers en doudounes (décor de 22-36 s)

**Files:** Modify `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes : `Fil`, `souple`, `matiere`, `sixtine`.
- Produces : `terInterieur: Group` (couloir le long de z), `terExterieur: Group` (girouette « MOÛTIERS »), `PASSAGERS: { g: Group, tete: Group, regarde(k: number): void, surprise(k: number): void }[]`.

- [ ] Modeler l'intérieur : sièges par deux de chaque côté, fenêtres, porte-bagages, barres, écran « MOÛTIERS ».
- [ ] Créer `passager({ couleur, taille, bonnet, cheveux, lunettes })` : doudoune à boudins horizontaux, visage simplifié, yeux, sourcils et bouche déformables.
- [ ] Placer 12 passagers tous différents, dont un enfant et une dame à lunettes au premier plan. Toutes les places assises sont prises, deux passagers sont debout.
- [ ] Capturer le wagon à t = 24, dans les deux formats. Attendu : wagon visiblement plein, doudounes reconnaissables, aucun corps dans un siège ou une paroi.
- [ ] Commit : `Snow-Wars : TER bondé et passagers en doudounes`

### Tâche 4 : les regards (22-36 s)

**Files:** Modify `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes : `PASSAGERS`, `sixtine.marche`, `sixtine.expression`, `terInterieur`, `terExterieur`, `plan`.
- Produces : rien pour la suite.

- [ ] Animer : montée vue du quai, girouette « MOÛTIERS » lisible (22-24.5 s) ; entrée dans le couloir, têtes qui se tournent l'une après l'autre avec 0,25 s d'écart (24.5-29 s) ; gros plan de l'enfant bouche bée (29-31 s) ; gros plan de la dame, sourcils levés et lunettes baissées (31-33 s) ; Sixtine debout, impassible, main sur la barre, tous les regards sur elle ; elle lève un seul sourcil à 35 s (33-36 s).
- [ ] Capturer à t = 23.5, 25, 27, 28.8, 30, 32, 34, 35.5, dans les deux formats. Attendu : à 28.8 s, toutes les têtes visent Sixtine ; à 34 s, elle se détache nettement des passagers.
- [ ] Commit : `Snow-Wars : les passagers dévisagent Sixtine`

### Tâche 5 : départ et titre (36-45 s)

**Files:** Modify `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes : `terExterieur`, `gare`, `neige.pose`, `enPoints`.
- Produces : `dessineTitre(t: number): void`

- [ ] Animer : portes fermées et secousse (36-37 s), départ avec Sixtine visible à la fenêtre parmi les doudounes (37-39.5 s), TER qui file vers l'horizon pendant que `etirement` passe de 0 à 1 (39.5-41 s).
- [ ] Dessiner le titre en points LED : « SNOW-WARS » en grand à 40.5 s, « LA GUERRE DES PLACES ASSISES » à 42 s. En portrait, la seconde ligne se coupe après « GUERRE ». Le titre reste sur la dernière image.
- [ ] Capturer à t = 36.5, 38.5, 40, 41.5, 45, dans les deux formats ; puis redimensionner la fenêtre après la fin. Attendu : titre entier, centré et lisible.
- [ ] Commit : `Snow-Wars : départ du TER et titre`

### Tâche 6 : musique et contrôle d'ensemble

**Files:** Modify `docs/scenarios/04-ter-moulins.html`

**Interfaces:**
- Consumes : `T`, `boucle`.
- Produces : `joueMusique(): void`

- [ ] Écrire la musique, avec le même volume discret que « L'Étoile Noire » : grave et montée à l'arrivée du TGV, choc à l'arrêt, pulsation pendant la descente, quasi-silence avec un tic régulier pendant les regards, thème complet au titre. Mélodie originale, sans citer celle de Star Wars.
- [ ] Si `AudioContext` manque ou échoue, l'animation continue sans son.
- [ ] Piloter Chrome : démarrer, cliquer « Rejouer » après 5 s. Attendu : l'instant revient à 0 et le premier `AudioContext` est fermé. Recommencer avec `AudioContext` supprimé. Attendu : l'image avance, aucune erreur.
- [ ] Capturer une image par seconde de 0 à 45 s et les regarder en planche. Attendu : aucun écran noir, aucun saut de décor hors des changements de plan.
- [ ] Vérifier `git diff --stat main` : seuls le scénario et `specs/` apparaissent.
- [ ] Commit : `Snow-Wars : musique et réglages`
