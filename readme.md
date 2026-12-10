# Lara13

A Laravel 13 application built with the Laravel Livewire starter kit (Livewire 4, Flux UI, Laravel Fortify, Passkeys, and Tailwind CSS v4).

## Requirements

- **PHP** `^8.3` (with standard Laravel extensions, including `pdo_sqlite` / `sqlite3` if using the default SQLite database)
- **Composer**
- **Node.js** & **npm**

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/nayliulya-boop/lara13.git
cd lara13
```

### 2. Quick Setup

If you want to use the default SQLite setup, create the SQLite database file first and run the Composer setup script:

```bash
touch database/database.sqlite
composer run setup
```

`composer run setup` will install PHP dependencies, copy `.env.example` to `.env`, generate the application key, run database migrations, install npm dependencies, and build frontend assets.

### 3. Manual Setup (Step-by-Step)

1. **Install PHP dependencies:**

   ```bash
   composer install
   ```

2. **Install Node dependencies:**

   ```bash
   npm install
   ```

3. **Configure environment variables:**

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Set up the database:**

   By default, `.env.example` is configured for SQLite (`DB_CONNECTION=sqlite`):

   ```bash
   touch database/database.sqlite
   php artisan migrate
   ```

   If you prefer MySQL/MariaDB or PostgreSQL, update the `DB_*` variables in `.env` before running `php artisan migrate`.

   *(Optional)* Seed a test user (`test@example.com`):

   ```bash
   php artisan db:seed
   ```

5. **Build frontend assets:**

   ```bash
   npm run build
   ```

## Running the Application

Start the local development environment:

```bash
composer run dev
```

Or run the Laravel server and Vite dev server separately:

```bash
php artisan serve
npm run dev
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## Testing & Code Quality

Run the full check suite (Pint lint check, Larastan static analysis, and Pest tests):

```bash
composer run test
```

Individual commands:

- **Format code (Laravel Pint):** `composer run lint`
- **Check formatting:** `composer run lint:check`
- **Static analysis (PHPStan / Larastan):** `composer run types:check`
- **Run Pest tests:** `php artisan test`

