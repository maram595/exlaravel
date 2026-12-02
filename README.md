# Mini-CMS

## Description

Mini-CMS est une application de gestion de contenu développée avec Laravel 13. Elle permet de consulter des articles publiés, de gérer des brouillons et de proposer une API REST sécurisée avec Laravel Sanctum.

Le projet met en pratique l'authentification, les autorisations, les relations Eloquent, les ressources JSON, la validation et les tests automatisés avec Pest.

## Fonctionnalités

- Consultation des articles publiés.
- Consultation du détail d'un article.
- Filtrage des articles par catégorie et par tag.
- Pagination des résultats.
- Inscription, connexion et déconnexion des utilisateurs.
- Création, modification et suppression des articles.
- Gestion des brouillons et de la publication.
- Association des articles à une catégorie et à plusieurs tags.
- Espace d'administration réservé aux administrateurs.
- Gestion des catégories et des tags.
- Protection des accès avec les Gates et les Policies.
- API REST au format JSON.
- Authentification de l'API avec des jetons Laravel Sanctum.
- Tests automatisés avec Pest.

## Installation

### Bash

Cloner le dépôt :

```bash
git clone https://github.com/maram595/exlaravel.git
cd exlaravel
```

Installer les dépendances :

```bash
composer install
npm install
npm run build
```

Configurer l'environnement :

```bash
cp .env.example .env
php artisan key:generate
```

Configurer la base de données SQLite dans le fichier `.env`.

Préparer la base de données et les données de test :

```bash
php artisan migrate:fresh --seed
```

Lancer l'application :

```bash
composer run dev
```

L'application est accessible à l'adresse :

http://localhost:8000

### PowerShell

Cloner le dépôt :

```powershell
git clone https://github.com/maram595/exlaravel.git
cd exlaravel
```

Installer les dépendances :

```powershell
composer install
npm install
npm run build
```

Configurer l'environnement :

```powershell
Copy-Item .env.example .env
php artisan key:generate
```

Configurer la base de données SQLite dans le fichier `.env`.

Préparer la base de données et les données de test :

```powershell
php artisan migrate:fresh --seed
```

Lancer l'application :

```powershell
composer run dev
```

L'application est accessible à l'adresse :

http://localhost:8000

## Comptes de test

Le seeder crée un compte administrateur :

| Rôle | Email | Mot de passe |
|---|---|---|
| Administrateur | test@example.com | password |

Les autres utilisateurs sont générés par les factories avec des adresses email aléatoires.

## API

L'API est accessible à partir de :

http://localhost:8000/api

Les réponses sont au format JSON.

### Endpoints

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/api/posts` | Liste paginée des articles publiés |
| GET | `/api/posts/{post}` | Détail d'un article |
| POST | `/api/posts` | Créer un article |
| PUT | `/api/posts/{post}` | Modifier un article |
| PATCH | `/api/posts/{post}` | Modifier partiellement un article |
| DELETE | `/api/posts/{post}` | Supprimer un article |
| GET | `/api/categories` | Liste des catégories |
| GET | `/api/categories/{category}` | Détail d'une catégorie |
| GET | `/api/tags` | Liste des tags |
| GET | `/api/tags/{tag}` | Détail d'un tag |
| POST | `/api/login` | Connexion et génération d'un jeton |
| POST | `/api/logout` | Révocation du jeton courant |
| GET | `/api/user` | Informations de l'utilisateur connecté |

La liste des articles accepte les paramètres suivants :

| Paramètre | Description |
|---|---|
| `category` | Filtrer par slug de catégorie |
| `tag` | Filtrer par slug de tag |
| `per_page` | Nombre d'articles par page, de 1 à 50 |

Exemples :

```text
GET /api/posts?category=laravel
GET /api/posts?tag=securite
GET /api/posts?category=laravel&tag=securite
GET /api/posts?per_page=5
```

Les listes de catégories et de tags retournent le nombre d'articles publiés associés (`posts_count`).

### Authentification par jeton

L'authentification utilise Laravel Sanctum.

Pour obtenir un jeton, envoyer une requête POST à `/api/login` avec un email et un mot de passe :

```powershell
curl.exe -X POST http://localhost:8000/api/login `
  -H "Accept: application/json" `
  -H "Content-Type: application/json" `
  -d "{\"email\":\"test@example.com\",\"password\":\"password\"}"
```

La réponse contient un jeton Bearer :

```json
{
  "token": "VOTRE_JETON",
  "token_type": "Bearer"
}
```

Pour accéder aux routes protégées, envoyer les en-têtes suivants :

```text
Accept: application/json
Authorization: Bearer VOTRE_JETON
```

Exemple de création d'article :

```powershell
curl.exe -X POST http://localhost:8000/api/posts `
  -H "Accept: application/json" `
  -H "Authorization: Bearer VOTRE_JETON" `
  -H "Content-Type: application/json" `
  -d "{\"title\":\"Mon article\",\"body\":\"Contenu de l'article\"}"
```

Pour se déconnecter et révoquer le jeton courant :

```powershell
curl.exe -X POST http://localhost:8000/api/logout `
  -H "Accept: application/json" `
  -H "Authorization: Bearer VOTRE_JETON"
```

La déconnexion retourne une réponse HTTP 204 sans contenu.

Ne jamais publier un véritable jeton dans le dépôt Git ou dans les captures d'écran.

### Codes d'erreur

| Code HTTP | Signification |
|---|---|
| 200 | Requête réussie |
| 201 | Ressource créée ou jeton généré |
| 204 | Opération réussie sans contenu |
| 401 | Authentification requise ou jeton invalide |
| 403 | Accès interdit |
| 404 | Ressource introuvable |
| 422 | Erreur de validation |

### Exemple curl.exe

Consulter les articles publiés :

```powershell
curl.exe -H "Accept: application/json" http://localhost:8000/api/posts
```

Consulter les tags :

```powershell
curl.exe -H "Accept: application/json" http://localhost:8000/api/tags
```

Filtrer les articles par tag :

```powershell
curl.exe -H "Accept: application/json" "http://localhost:8000/api/posts?tag=securite"
```

Consulter une catégorie :

```powershell
curl.exe -H "Accept: application/json" http://localhost:8000/api/categories/1
```

## Captures d'écran

Les captures d'écran disponibles sont regroupées dans le dossier `screenshots/`.

### Interface et navigation

![Page d'accueil](screenshots/s01-accueil.png)

![Page de bienvenue](screenshots/s01-bienvenue.png)

![Liste des articles](screenshots/s03-articles.png)

![Détail d'un article](screenshots/s03-article.png)

### Validation et administration

![Erreur 404](screenshots/s10-404.png)

![Validation](screenshots/s10-validation.png)

![Accès administrateur interdit](screenshots/s12-admin-interdit.png)

![Menu auteur](screenshots/s12-menu-auteur.png)

## Choix d'architecture

### Pourquoi les écritures de l'API passent par PostPolicy

La `PostPolicy` centralise les règles d'autorisation liées aux articles.

- Un utilisateur peut consulter un article publié.
- Un utilisateur connecté peut consulter son propre brouillon.
- Le propriétaire d'un article peut le modifier et le supprimer.
- Un administrateur peut modifier et supprimer les articles.

Le contrôleur API utilise `Gate::authorize()` pour vérifier les autorisations avant certaines opérations. Les Form Requests prennent en charge la validation des données et les autorisations nécessaires.

Cette organisation évite de disperser les règles d'accès dans les contrôleurs et permet de réutiliser les règles du projet.

### Pourquoi preventLazyLoading est activé

Dans `AppServiceProvider`, le projet utilise :

```php
Model::preventLazyLoading(! app()->isProduction());
```

Cette configuration détecte les chargements tardifs non prévus des relations Eloquent pendant le développement et les tests.

Par exemple, parcourir une liste d'articles puis accéder à l'auteur de chaque article sans charger préalablement la relation peut provoquer plusieurs requêtes SQL : c'est le problème N+1.

Pour l'éviter, le contrôleur utilise notamment :

```php
Post::published()->with('user', 'category');
```

Le chargement anticipé des relations réduit le nombre de requêtes et améliore les performances.

### Pourquoi l'API utilise des jetons et non la session

L'API utilise Laravel Sanctum avec des jetons Bearer.

Contrairement à l'authentification web basée sur une session et des cookies, le client API transmet son jeton dans l'en-tête `Authorization`.

Cette approche permet à des clients externes, comme Postman ou une application mobile, d'accéder aux routes protégées sans dépendre de la session du navigateur.

Le jeton courant peut être révoqué lors de la déconnexion avec Sanctum.

## Dépôt GitHub

https://github.com/maram595/exlaravel

Projet Mini-CMS — Laravel 13