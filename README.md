<p align="right"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="200" alt="Laravel Logo"></a></p>

# Les Liens du Quartier

**Site web d'une association fictive développé avec Laravel.**

## Présentation du projet

Les Liens du Quartier est un projet de développement web ayant pour objectif de concevoir le site internet d'une association fictive à vocation sociale et solidaire.

Ce projet personnel a été réalisé dans le cadre de la constitution de mon portfolio et de la présentation de mes compétences sur GitHub. Il me permet de mettre en pratique mes connaissances en développement web à travers un projet concret, inspiré des besoins et des problématiques que pourrait rencontrer une véritable association.

L'ensemble du contenu relatif à l'association, à ses membres, à ses activités et à son fonctionnement est fictif.

## Objectifs

Ce projet a plusieurs objectifs :

- **Démontrer mes compétences techniques** à travers la conception et le développement d'une application web complète.
- **Mettre en pratique Laravel** et ses différentes fonctionnalités : routage, contrôleurs, modèles, migrations, authentification et gestion des données.
- **Concevoir une interface utilisateur** claire, accessible, responsive et adaptée aux besoins d'une association.
- **Développer des fonctionnalités métier** répondant à des besoins associatifs concrets.
- **Appliquer de bonnes pratiques de développement** en matière d'organisation du code, de sécurité, de maintenabilité et de qualité logicielle.
- **Constituer un projet présentable** dans le cadre de mon portfolio et de mon parcours professionnel.

## Technologies utilisées

Le projet repose principalement sur les technologies suivantes :

- **PHP** : langage de programmation côté serveur.
- **Laravel** : framework PHP utilisé pour développer l'application.
- **JavaScript** : gestion des interactions côté client.
- **Tailwind CSS** : conception et mise en forme de l'interface utilisateur.
- **MySQL** : système de gestion de base de données relationnelle.

La liste des technologies pourra évoluer au fil du développement.

## Fonctionnalités envisagées

Le site a vocation à proposer plusieurs fonctionnalités :

- Présentation de l'association et de ses missions.
- Présentation des activités et des actions menées.
- Publication d'actualités.
- Calendrier des événements.
- Informations relatives à l'adhésion.
- Formulaire de contact.
- Espace d'administration pour gérer les contenus et les informations de l'association.

Ces fonctionnalités constituent une orientation générale du projet et pourront être enrichies progressivement.

## Contexte du projet

Les Liens du Quartier est une association entièrement fictive créée dans un objectif de démonstration technique.

Ce projet ne représente aucune association réelle et n'est affilié à aucun organisme existant.

Les informations, coordonnées, personnes, événements et données présentés sur le site sont inventés.

## Installation

Les instructions d'installation et de configuration seront détaillées au fur et à mesure de l'évolution du projet.

Pour initialiser l'environnement de développement :

```bash
git clone git@github.com:elams-coding/modele-laravel-association.git
cd modele-association
composer install
cp .env.example .env
php artisan key:generate
```

Configurer ensuite les paramètres de connexion à la base de données dans le fichier `.env`, puis exécuter :

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

## Documentation

La documentation complémentaire du projet est disponible dans le dossier `docs/`.

- [`docs/ABOUT.md`](docs/ABOUT.md) : présentation générale de l'association fictive, de ses missions et de son fonctionnement.

## Licence

Ce projet est distribué sous licence MIT.

Consultez le fichier [`LICENSE.md`](LICENSE.md) pour connaître les conditions de réutilisation, de modification et de distribution du code source.
