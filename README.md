# Laravel Web Development Environment

This repository contains a Laravel 13 starter project prepared with PHP 8.5 and Composer. Extract `Laravel-13-Starter.zip` to access its source folders and files.

## Requirements

- PHP 8.3 or later
- Composer
- Node.js and npm (for frontend assets)

## Run locally

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
php artisan serve
```

Open `http://127.0.0.1:8000` in a browser. For the first run, configure a database in `.env` before running migrations. SQLite is the default option in `.env.example`.

## Frontend assets

```powershell
npm install
npm run dev
```

Do not commit `.env`, credentials, or generated dependency folders.
