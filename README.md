

git clone https://github.com/maram595/exlaravel.git
cd exlaravel

2. Installer les dépendances

composer install
npm install

3. Configurer l'environnement

cp .env.example .env
php artisan key:generate

Sous Windows PowerShell, si la commande cp n'est pas disponible :

Copy-Item .env.example .env

Configurer la connexion à la base de données dans .env.

4. Préparer la base de données

php artisan migrate

5. Lancer l'application

Dans un premier terminal :

php artisan serve

Dans un deuxième terminal :

npm run dev

L'application est accessible à l'adresse :

http://127.0.0.1:8000

Fonctionnalités principales

Espace public

Affichage des articles publiés.

Consultation du détail d'un article.

Consultation des articles par catégorie.

Affichage des catégories et des tags.

Pagination des articles.

Authentification

Inscription des utilisateurs.

Connexion et déconnexion.

Gestion des sessions.

Protection des routes nécessitant une authentification.

Gestion des articles

Création d'articles.

Modification et suppression.

Gestion du titre, du slug, de l'extrait et du contenu.

Publication et dépublication.

Association à une catégorie.

Association à plusieurs tags.

Gestion des brouillons.

Administration

Accès réservé aux administrateurs.

Gestion des catégories.

Gestion des tags.

Contrôle des permissions avec les Gates et les Policies.

Protection des routes d'administration.

API REST

L'API est installée avec Laravel Sanctum.

Les réponses sont au format JSON.

Consultation des articles

Méthode

Endpoint

Description

GET

/api/posts

Liste des articles publiés

GET

/api/posts/{post}

Détail d'un article

Consultation des catégories

Méthode

Endpoint

Description

GET

/api/categories

Liste des catégories

GET

/api/categories/{category}

Détail d'une catégorie

Les catégories retournent également le nombre d'articles publiés associés.

Filtrage et pagination

La liste des articles accepte les paramètres suivants :

Paramètre

Description

category

Filtrer par slug de catégorie

tag

Filtrer par slug de tag

per_page

Nombre d'articles par page (1 à 50)

Exemples :

GET /api/posts?category=laravel
GET /api/posts?tag=securite
GET /api/posts?category=laravel&tag=securite
GET /api/posts?per_page=5

Un slug inconnu ou une valeur invalide retourne une réponse HTTP 422.

Authentification API

Méthode

Endpoint

Description

POST

/api/login

Connexion et génération d'un token

POST

/api/logout

Révocation du token

GET

/api/user

Informations de l'utilisateur connecté

L'authentification utilise un token Bearer généré par Laravel Sanctum.

Exemple d'en-tête :

Authorization: Bearer YOUR_TOKEN
Accept: application/json

Gestion des articles par API

Les opérations d'écriture nécessitent une authentification Sanctum.

Méthode

Endpoint

Description

POST

/api/posts

Créer un article

PUT

/api/posts/{post}

Modifier un article

PATCH

/api/posts/{post}

Modifier partiellement un article

DELETE

/api/posts/{post}

Supprimer un article

Les opérations réutilisent les Form Requests et les règles de la PostPolicy du site.

Codes HTTP principaux

Code

Signification

200

Requête réussie

201

Ressource créée

204

Opération réussie sans contenu

401

Authentification requise

403

Accès interdit

404

Ressource introuvable

422

Erreur de validation

Tests

Le projet utilise Pest pour les tests automatisés.

Exécuter tous les tests :

php artisan test

Exécuter les tests de l'API :

php artisan test --filter=Api

Exécuter uniquement les tests de lecture :

php artisan test --filter=ApiReadTest

Exécuter uniquement les tests d'écriture :

php artisan test --filter=ApiWriteTest

Les tests vérifient notamment :

L'affichage des articles publiés.

Le filtrage par catégorie et par tag.

Le nombre d'articles publiés par catégorie.

La validation des paramètres.

Les réponses JSON 404 et 422.

L'authentification Sanctum.

La création, la modification et la suppression des articles.

Les autorisations et les interdictions d'accès.

Structure importante du projet

app/
├── Http/
│   ├── Controllers/
│   │   ├── Api/
│   │   │   ├── AuthController.php
│   │   │   ├── CategoryController.php
│   │   │   └── PostController.php
│   │   └── ...
│   ├── Requests/
│   │   └── Api/
│   │       └── IndexPostRequest.php
│   └── Resources/
│       ├── CategoryResource.php
│       └── PostResource.php
├── Models/
├── Policies/
└── Providers/

routes/
├── web.php
└── api.php

tests/
└── Feature/
    ├── ApiReadTest.php
    ├── ApiWriteTest.php
    └── ...

database/
├── factories/
├── migrations/
└── seeders/

Versions et tags Git

Les tags Git permettent d'identifier les étapes importantes du développement.

lab-01 : premières étapes du projet.

lab-01b : évolution du projet.

lab-02 : composants et fonctionnalités.

lab-02b : amélioration de l'interface.

lab-06 : gestion et administration.

lab-06b : finalisation de l'administration.

lab-07 : première version de l'API.

lab-07b : API en lecture et tests.

lab-08 : API REST avancée, authentification Sanctum et opérations protégées.

Captures d'écran

Les captures d'écran du projet sont regroupées dans le dossier screenshots/.

Session 14

screenshots/s14-postman-201.png : création d'un article avec une réponse 201 Created.

screenshots/s14-postman-403.png : tentative de modification d'un article appartenant à un autre utilisateur, réponse 403 Forbidden.

Dépôt GitHub

https://github.com/maram595/exlaravel

Projet Mini-CMS — Laravel 13