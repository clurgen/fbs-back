# FBS — Back (API du site de ma chaîne YouTube)

> API REST Node.js/Express (MySQL) pour gérer les vidéos et les « Fatmen » du site [`fbs`](https://github.com/clurgen/fbs), avec upload d'images sur Cloudinary et authentification.

![Node](https://img.shields.io/badge/Node.js-Express_4-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-images-3448C5?logo=cloudinary&logoColor=white)
![Babel](https://img.shields.io/badge/Babel-ES_modules-F9DC3E?logo=babel&logoColor=black)

## Contexte

Projet personnel, août 2022 : back-end du site de ma chaîne YouTube.

## Fonctionnalités

- CRUD **articles** (vidéos) : liste, par playlist, détail, création, modification avec ou sans nouvelle image, suppression.
- CRUD **« fatmen »** (fiches) avec image.
- Upload d'images (Multer) vers **Cloudinary**.
- Authentification : SuperTokens (sessions, `verifySession`), mots de passe hachés avec bcrypt, JWT, connexion Google prévue (variables `GOOGLE_*`).
- CORS, configuration par environnement, déploiement Heroku (`Procfile`).

## Stack technique

Node.js, Express 4, Babel (ES modules), MySQL (`mysql`), Multer, Cloudinary, SuperTokens, bcrypt, jsonwebtoken, cors.

## Architecture

```
src/
├── index.js         démarrage, CORS, SuperTokens, sessions
├── Routes.js        routes REST
├── controllers/     Article, Fatman, User(s)
├── Database.js      connexion MySQL
├── Multer.js / cloudinary.js   gestion des images
└── Auth.js / jwt.js            jetons et contrôle d'accès
```

## Installation et lancement

```bash
npm install
```

Créer un fichier `.env` (non versionné). Noms de variables lus dans le code : `APP_PORT`, `DB_NAME`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRET`, `api_key` / `api_secret` (Cloudinary), `SP_API_KEY` (SuperTokens), `GOOGLE_CLIENT_SECRET`. Lancement : `npm start` (compilation Babel vers `dist/` puis `node dist/index.js`) ou `npm run server` (nodemon). [À COMPLÉTER : schéma SQL des tables, absent du dépôt]

## Ce que ce projet m'a appris

- Bâtir une API REST complète avec Express, séparée en routes / contrôleurs.
- Gérer des fichiers (Multer → Cloudinary) et l'authentification (hachage, JWT, sessions).
- Déployer un back sur Heroku avec une base MySQL managée.

## Pistes d'amélioration

- **Sécurité (prioritaire)** : `.env.production` et `production.env` ne sont plus suivis par Git (voir `.env.example`), mais leurs anciennes valeurs (identifiants de base de données, secret JWT) restent visibles dans l'historique : les changer.
- Requêtes paramétrées partout, validation des entrées, gestion d'erreurs homogène.
- Une route `PUT /article/edit/:id` est déclarée deux fois dans `Routes.js` (la seconde, pour les fatmen, est probablement à renommer).
- Tests, documentation OpenAPI, migrations de base de données, TypeScript.
- Projet ancien : à **archiver** si le site n'est plus en ligne.
