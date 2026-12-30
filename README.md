# CONGO WORLD — Prototype 0.1

Premier socle jouable en navigateur : scène 3D procédurale, quartier urbain provisoire, déplacement à la première personne et contrôle souris.

## Prérequis
- Node.js 20.19+ ou 22.12+
- npm

## Installation et lancement
```bash
npm install
npm run dev
```
Ouvrir l'adresse locale affichée par Vite.

## Vérification de production
```bash
npm run build
npm run preview
```

## Contrôles
- ZQSD / WASD ou flèches : déplacement
- Souris : orientation (cliquer dans le monde pour reprendre le contrôle)
- Shift : courir
- Échap : libérer la souris

## Déploiement Vercel
Importer le dépôt Git dans Vercel. Framework Preset : Vite. Build command : `npm run build`. Output directory : `dist`. Aucun secret ni variable d'environnement n'est requis pour ce prototype.

## Limites connues
Ce prototype est une base technique, pas encore le jeu complet. Les bâtiments et arbres sont des formes provisoires générées en code. Il n'y a pas encore de personnages, véhicules, missions, sauvegarde, réseau multijoueur, audio, assets 3D finaux ni physique Rapier.
