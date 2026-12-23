# Skipperfly

Multilingual Laravel blog with an admin panel.

## Features

- Articles, categories and tags
- Comments and favourites
- Search with autocomplete
- Email subscribers
- Roles and permissions

## Tech stack

- Laravel 7.24
- PHP `^7.2.5`
- MySQL or another Laravel-supported database
- Laratrust

## Getting started

You need:

- PHP matching `^7.2.5`
- Composer
- A database such as MySQL
- Node.js and npm

```bash
git clone https://github.com/ElassouliDev/Skipperfly.git
cd Skipperfly
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
php artisan serve
```

Set the `DB_*` values in `.env` before running the migrations.

## Project structure

| Path | Contents |
|---|---|
| `routes/api.php` | API routes |
| `routes/web.php` | Web routes |
| `app/Http/Controllers` | Controllers |
| `app/Models` | Models |
| `database/migrations` | Database structure |
| `resources/views` | Blade templates |

## Notes

- This project uses an older Laravel version that no longer receives security updates. Upgrade it before using it in production.
- Older project, not under active development. Last updated in 2020.
