# User Manager

Application fullstack de gestion des utilisateurs, construite avec Laravel 13 + Inertia.js + Vue 3 + Tailwind CSS.

## Stack technique

- **Backend** : PHP 8.4, Laravel 13, SQLite
- **Frontend** : Vue 3, Inertia.js, Tailwind CSS, Vite
- **Typo** : JetBrains Mono
- **Infra** : Docker, Docker Compose

---

## Prérequis

### Sans Docker

- PHP 8.4+ avec les extensions `pdo` et `pdo_sqlite`
- Composer
- Node.js 22 LTS + npm

### Avec Docker

- Docker Desktop (Windows/macOS) ou Docker Engine + Docker Compose (Linux)

---

## Installation locale (sans Docker)

### 1. Cloner le projet

```bash
git clone <url-du-repo>
cd user-manager-api
```

### 2. Installer les dépendances PHP

```bash
composer install
```

### 3. Installer les dépendances JS

```bash
npm install
```

### 4. Configurer l'environnement

```bash
cp .env.example .env
php artisan key:generate
```

Dans `.env`, vérifie que la connexion est en SQLite :

```env
DB_CONNECTION=sqlite
```

### 5. Créer la base de données

```bash
touch database/database.sqlite
```

### 6. Lancer les migrations

```bash
php artisan migrate
```

### 7. Démarrer les serveurs

Ouvre **deux terminaux** :

**Terminal 1 — frontend :**

```bash
npm run dev
```

**Terminal 2 — backend :**

```bash
php artisan serve
```

L'app est disponible sur `http://127.0.0.1:8000`.

---

## Installation avec Docker

C'est la méthode recommandée pour partager et déployer le projet. Pas besoin d'installer PHP ou Node sur la machine cible.

### 1. Cloner le projet

```bash
git clone <url-du-repo>
cd user-manager-api
```

### 2. Configurer l'environnement

```bash
cp .env.example .env
```

Ouvre `.env` et vérifie ces valeurs :

```env
DB_CONNECTION=sqlite
APP_ENV=local
APP_DEBUG=true
```

### 3. Builder et démarrer

```bash
docker compose build
docker compose up
```

### 4. Générer la clé (première fois uniquement)

Dans un autre terminal :

```bash
docker compose exec app php artisan key:generate
```

### 5. Lancer les migrations (première fois uniquement)

```bash
docker compose exec app php artisan migrate --force
```

L'app est disponible sur `http://127.0.0.1:8000`.

### Commandes Docker utiles

```bash
# Démarrer en arrière-plan
docker compose up -d

# Voir les logs
docker compose logs -f

# Arrêter
docker compose down

# Rebuilder après modification du code
docker compose build --no-cache
docker compose up
```

---

## Dépannage

**Erreur `Class "PDO" not found` (Linux)**

```bash
sudo dnf install php-pdo php-sqlite3     # Fedora/RHEL
sudo apt install php-sqlite3             # Ubuntu/Debian
```

**Erreur `No application encryption key has been specified`**

```bash
php artisan key:generate
# ou dans Docker :
docker compose exec app php artisan key:generate
```

**Erreur `The route api/users could not be found`**

Vérifie que `routes/api.php` est enregistré dans `bootstrap/app.php` :

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

**Erreur `vendor/autoload.php` introuvable**

```bash
composer install
```

**Page blanche après `php artisan serve`**

Vérifie que `npm run dev` tourne aussi dans un terminal séparé.

**Erreur `ReferenceError: vue is not defined` dans Vite**

Vérifie que `vite.config.js` importe bien le plugin Vue :

```js
import vue from "@vitejs/plugin-vue";
```

**Erreur `Could not find package laravel/xxx`**

La bonne commande pour créer un projet Laravel est :

```bash
composer create-project laravel/laravel nom-du-projet
```

---

## Guide d'utilisation

### Lister les utilisateurs

Ouvre `http://127.0.0.1:8000/users`.

La page affiche toutes les fiches utilisateurs avec leur nom, email, date de création et statut. Un champ de recherche en haut filtre en temps réel par nom ou email.

### Créer un utilisateur

Clique sur **nouveau** en haut à droite, ou sur le bouton dans l'état vide. Remplis les trois champs (nom, email, mot de passe) et valide.

### Modifier un utilisateur

Clique sur **modifier** sur la carte de l'utilisateur. Le mot de passe peut être laissé vide pour ne pas le changer.

### Supprimer un utilisateur

Clique sur **supprimer** sur la carte. Une confirmation est demandée avant la suppression.

---

## Endpoints API REST

L'API REST est aussi disponible pour une utilisation externe (Postman, Bruno, autre frontend) :

| Méthode | URL               | Description                 |
| ------- | ----------------- | --------------------------- |
| GET     | `/api/users`      | Liste tous les utilisateurs |
| POST    | `/api/users`      | Crée un utilisateur         |
| GET     | `/api/users/{id}` | Affiche un utilisateur      |
| PUT     | `/api/users/{id}` | Modifie un utilisateur      |
| DELETE  | `/api/users/{id}` | Supprime un utilisateur     |

Ajoute le header `Accept: application/json` pour recevoir les erreurs en JSON.

**Exemple POST :**

```json
{
    "name": "Alice Martin",
    "email": "alice@mail.com",
    "password": "secret123"
}
```

**Exemple PUT (champs optionnels) :**

```json
{
    "name": "Alice Rakoto"
}
```

---

## Structure du projet

```
user-manager-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── UserController.php
│   │   └── Middleware/
│   │       └── HandleInertiaRequests.php
│   └── Models/
│       └── User.php
├── bootstrap/
│   └── app.php
├── database/
│   ├── migrations/
│   └── database.sqlite
├── resources/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   ├── app.js
│   │   ├── Layouts/
│   │   │   └── AppLayout.vue
│   │   └── Pages/
│   │       └── Users/
│   │           ├── Index.vue
│   │           ├── Create.vue
│   │           └── Edit.vue
│   └── views/
│       └── app.blade.php
├── routes/
│   ├── api.php
│   └── web.php
├── Dockerfile
├── docker-compose.yml
├── vite.config.js
└── README.md
```
