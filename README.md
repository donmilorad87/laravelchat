# Laravel Chat

A starter project for a chat application built on Laravel 10. It currently holds the base Laravel scaffolding: Sanctum API authentication, the default user and personal-access-token migrations, a private broadcast channel for users, and a Vite asset pipeline. The chat features themselves are not implemented yet.

## What's included

- Laravel 10 application skeleton (PHP 8.1+)
- Laravel Sanctum, with an authenticated `GET /api/user` endpoint
- Broadcasting set up with a private `App.Models.User.{id}` channel
- Default migrations: users, password reset tokens, failed jobs, personal access tokens
- Vite + `laravel-vite-plugin` for front-end assets, and Axios for HTTP
- A root `.htaccess` that rewrites requests to `public/` for shared hosting
- PHPUnit, Laravel Pint and Laravel Sail in the dev dependencies

## Tech stack

- PHP 8.1+, Laravel 10, Laravel Sanctum
- Vite 5, Axios
- PHPUnit 10

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set DB_CONNECTION, DB_DATABASE, DB_USERNAME, DB_PASSWORD in .env
php artisan migrate

npm install
npm run dev          # or: npm run build

php artisan serve
```

Run the tests with:

```bash
php artisan test
```

## Project structure

```
app/          models, HTTP kernel, middleware, providers
routes/       web.php, api.php, channels.php, console.php
database/     migrations, factories, seeders
resources/    Blade views, JS and CSS
public/       web root
tests/        PHPUnit feature and unit tests
```

## License

PolyForm Noncommercial 1.0.0. See [LICENSE](LICENSE).
