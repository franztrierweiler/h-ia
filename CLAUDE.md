# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

`h-ia` : réalisation d'animations 3D à contenu humoristique.

## Structure et publication

- `docs/` est la racine prévue pour GitHub Pages (branche `main`, dossier `/docs`).
- Un scénario d'animation = un fichier HTML autonome dans `docs/scenarios/`.
- `docs/index.html` n'est pas un menu : il redirige toujours vers « L'Étoile Noire » (`scenarios/02-etoile-noire.html`). Ne pas changer cette adresse pour une nouvelle animation : les autres s'ouvrent par leur propre lien, `https://franztrierweiler.github.io/h-ia/scenarios/<fichier>.html`.
- Chaque scénario s'ouvre figé sur sa première image, avec un bouton de démarrage (« Bienvenue chez Pozzo ! » pour Pozzo).
- Règle de publication : un push sur `main` met le site en ligne, chaque animation à sa propre adresse. Développer chaque animation sur sa branche `anim-<nom>`, et ne fusionner dans `main` qu'à la demande de l'utilisateur.

## Commandes

Aperçu local (les modules JavaScript ne se chargent pas en `file://`) : `python -m http.server 8000 --directory docs`

Figer un scénario à un instant donné, en secondes, pour vérifier une image : `scenarios/01-pozzo.html?t=2.6`

Aucun build, lint ou test.

## Moteur 3D

Three.js, copié dans `docs/vendor/three/` (version dans `VERSION`) et chargé par importmap avec un chemin relatif. Pas de CDN. Les objets sont modelés en code, sans fichier de modèle externe. Les répliques et leurs durées sont dans le tableau `REPLIQUES` du scénario ; les autres repères de temps en découlent. L'image est une fonction du temps (`dessine(t)`), ce qui permet `?t=` et « Rejouer ».
