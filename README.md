# BoolPress

Blog in Laravel realizzato durante il corso Boolean (gennaio 2021).

## Cosa fa

- Parte pubblica con elenco degli articoli, pagina di dettaglio tramite slug e pagina contatti.
- Area riservata con login per gestire articoli e categorie, con tag collegati agli articoli.
- API REST per articoli, categorie e tag, protette da un token che l'utente genera dalla sua area riservata.

## Stack

Laravel 7, PHP, MySQL, Blade, JavaScript.

## Avvio in locale

```bash
composer install
npm install && npm run dev
cp .env.example .env   # poi imposta i dati del database
php artisan key:generate
php artisan migrate
php artisan serve
```
