<p align="right"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="200" alt="Laravel Logo"></a></p>

# Les Liens du Quartier

**Site web d'une association fictive développé avec Laravel, Inertia.js et Vue.js.**

## Présentation du projet

Les Liens du Quartier est un projet de développement web ayant pour objectif de concevoir le site internet d'une association fictive à vocation sociale et solidaire.

Ce projet personnel est réalisé dans le cadre de la constitution de mon portfolio et de la présentation de mes compétences sur GitHub. Il me permet de mettre en pratique mes connaissances en développement web à travers un projet concret, inspiré des besoins et des problématiques que pourrait rencontrer une véritable association.

L'ensemble du contenu relatif à l'association, à ses membres, à ses activités et à son fonctionnement est fictif.

## Objectifs

Ce projet poursuit plusieurs objectifs :

- **Démontrer mes compétences techniques** à travers la conception et le développement d'une application web complète.
- **Mettre en pratique Laravel** pour la gestion de la logique métier, des données, des routes et des traitements côté serveur.
- **Développer une interface avec Vue.js** en concevant des composants réutilisables et une architecture frontend structurée.
- **Utiliser Inertia.js** pour assurer la communication entre Laravel et Vue.js sans avoir à développer une API REST distincte pour le fonctionnement principal de l'application.
- **Concevoir une interface utilisateur** claire, accessible, responsive et adaptée aux besoins d'une association.
- **Développer des fonctionnalités métier** répondant à des besoins associatifs concrets.
- **Appliquer de bonnes pratiques de développement** en matière d'organisation du code, de sécurité, de maintenabilité et de qualité logicielle.
- **Constituer un projet présentable** dans le cadre de mon portfolio et de mon parcours professionnel.

## Technologies utilisées

Le projet repose principalement sur les technologies suivantes :

### Backend

- **PHP** : langage de programmation côté serveur.
- **Laravel** : framework PHP pour la gestion de la logique métier, des routes, des contrôleurs et des données.
- **MySQL** : système de gestion de base de données relationnelle.

### Frontend

- **Vue.js** : framework JavaScript utilisé pour construire l'interface utilisateur à partir de composants réutilisables.
- **Inertia.js** : couche de liaison entre Laravel et Vue.js permettant de construire une application web moderne sans imposer une API REST séparée.
- **JavaScript** : langage de programmation côté client.
- **Tailwind CSS** : framework CSS pour la conception et la mise en forme de l'interface utilisateur.

### Outils

- **Composer** : gestionnaire de dépendances PHP.
- **NPM** : gestionnaire de dépendances JavaScript.
- **Vite** : outil de développement et de compilation des ressources frontend.
- **Git** : gestion de versions du projet.

## Architecture technique

L'application repose sur une architecture monolithique moderne associant Laravel et Vue.js grâce à Inertia.js.

Laravel assure notamment :

- La gestion des routes.
- Le traitement des requêtes HTTP.
- La logique métier.
- L'accès à la base de données.
- L'authentification et les autorisations.
- La transmission des données aux pages frontend.

Vue.js assure notamment :

- Le rendu des interfaces utilisateur.
- La création de composants réutilisables.
- La gestion des interactions côté client.
- La structuration des différentes pages de l'application.

Inertia.js assure la communication entre les deux environnements et permet de transmettre les données de Laravel aux composants Vue.js.

## Fonctionnalités envisagées

Le site a vocation à proposer plusieurs fonctionnalités :

### Partie publique

- Présentation de l'association et de ses missions.
- Présentation des activités et des actions menées.
- Publication et consultation d'actualités.
- Calendrier des événements.
- Informations relatives à l'adhésion.
- Formulaire de contact.
- Présentation du bureau et du fonctionnement associatif.

### Espace d'administration

- Authentification des administrateurs.
- Gestion des actualités.
- Gestion des activités et des événements.
- Gestion des informations de l'association.
- Gestion des adhérents et des membres, selon les besoins retenus.

Ces fonctionnalités constituent une orientation générale du projet et pourront être enrichies progressivement.

## Contexte du projet

Les Liens du Quartier est une association entièrement fictive créée dans un objectif de démonstration technique.

Ce projet ne représente aucune association réelle et n'est affilié à aucun organisme existant.

Les informations, coordonnées, personnes, événements et données présentés sur le site sont inventés.

## Installation

### Prérequis

Avant de commencer, assurez-vous de disposer des outils suivants :

- PHP et ses extensions nécessaires à Laravel.
- Composer.
- Node.js et NPM.
- MySQL.
- Git.

### Cloner le dépôt

```bash
git clone git@github.com:elams-coding/modele-laravel-association.git
cd modele-laravel-association
```

### Installer les dépendances PHP

```bash
composer install
```

### Configurer l'environnement

```bash
cp .env.example .env
php artisan key:generate
```

Configurer ensuite les variables d'environnement dans `.env`, notamment les paramètres de connexion à la base de données.

### Installer les dépendances frontend

```bash
npm install
```

### Initialiser la base de données

```bash
php artisan migrate
```

### Lancer l'application en développement

Dans un premier terminal :

```bash
php artisan serve
```

Dans un second terminal :

```bash
npm run dev
```

Une alternative plus simple est d'utiliser Composer :

```bash
composer run dev
```

L'application sera accessible à l'adresse :

`http://127.0.0.1:8000`

### Compiler les ressources pour la production

```bash
npm run build
```

## Documentation

La documentation complémentaire du projet est disponible dans le dossier `docs/`.

- [`docs/ABOUT.md`](docs/ABOUT.md) : présentation générale de l'association fictive, de ses missions et de son fonctionnement.

## Licence

Ce projet est distribué sous licence MIT.

Consultez le fichier [`LICENSE.md`](LICENSE.md) pour connaître les conditions de réutilisation, de modification et de distribution du code source.
