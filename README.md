# CICS Student Admission System (PAES)

PAES is a Laravel application for the College of Information and Computing Sciences (CICS) student admission process. The planned workflow includes student registration, admission and interview appointments, document submissions, exam and interview results, and admission updates. See [LOGIC.md](LOGIC.md) for the workflow description.

> **Project status:** This repository is currently an application scaffold. The admission workflow is not implemented yet; the home page and included tests are still Laravel defaults.

## Requirements

- PHP 8.3 or later, with the extensions required by Laravel
- Composer 2
- Node.js and npm
- SQLite (the default database), or a separately configured supported database

On Windows with XAMPP, make sure the XAMPP PHP directory is on `PATH` before running Composer or Artisan. For a standard XAMPP installation, that directory is `C:\xampp\php`. Also make sure Composer's executable directory is on `PATH` (the Composer Windows installer commonly uses `C:\ProgramData\ComposerSetup\bin`). Open a new terminal after changing `PATH`, then verify that `php -v` reports PHP 8.3, `where.exe php` points to the XAMPP installation, and `composer -V` works. Composer must use that same PHP executable.

## Local setup

Run these commands from the project directory in PowerShell:

```powershell
composer install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
php artisan key:generate
if (-not (Test-Path database\database.sqlite)) { New-Item -ItemType File database\database.sqlite | Out-Null }
php artisan migrate
npm install
npm run build
```

The example configuration uses SQLite and database-backed sessions, cache, and queues. To use MySQL or another supported database, update the corresponding `DB_*` settings in `.env` before migrating.

Start the Laravel development server:

```powershell
php artisan serve
```

Open the URL printed by Artisan (typically `http://127.0.0.1:8000`). During front-end development, run the Vite server in a separate terminal instead of building assets:

```powershell
npm run dev
```

## Tests

Run the PHP test suite with:

```powershell
php artisan test
```

## Dependencies

PHP dependencies and their exact versions are recorded in `composer.lock`; use `composer install` to install them reproducibly. The project requires PHP `^8.3`, so PHP 8.3 is supported and PHP 8.5 is not required.
