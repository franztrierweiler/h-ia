# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

`h-ia` : réalisation d'animations 3D à contenu humoristique.

## Structure et publication

- `docs/` est la racine prévue pour GitHub Pages (branche `main`, dossier `/docs`).
- Un scénario d'animation = un fichier HTML autonome dans `docs/scenarios/`.
- `docs/scenarios.json` liste les scénarios affichés par `docs/index.html` : `[{ "fichier": "exemple.html", "titre": "Exemple" }]`. Retirer une entrée masque le scénario de l'accueil, mais son fichier reste accessible par URL s'il est sur `main`.
- L'utilisateur décide quels scénarios vont sur `main` : ne jamais y déployer sans sa demande explicite.

## Commandes

Aperçu local (`fetch` ne fonctionne pas en `file://`) : `python -m http.server 8000 --directory docs`

Figer un scénario à un instant donné, en secondes, pour vérifier une image : `scenarios/01-pozzo.html?t=2.6`

Aucun build, lint ou test.

## Moteur 3D

Three.js, copié dans `docs/vendor/three/` (version dans `VERSION`) et chargé par importmap avec un chemin relatif. Pas de CDN. Les objets sont modelés en code, sans fichier de modèle externe. Les répliques et leurs durées sont dans le tableau `REPLIQUES` du scénario ; les autres repères de temps en découlent. L'image est une fonction du temps (`dessine(t)`), ce qui permet `?t=` et « Rejouer ».
