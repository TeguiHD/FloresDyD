# Flores D&D

Online store for Flores D&D, a florist in Chile: catalog, cart, checkout with bank-transfer payment, order tracking and an admin panel. Built for a real client and live at [floresdyd.cl](https://floresdyd.cl).

[Español](README.es.md)

![Laravel 12](https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Livewire 3](https://img.shields.io/badge/Livewire-3-4E56A6?style=flat-square&logo=livewire&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

## Why

Flores D&D sells online but is paid by bank transfer, not through a card gateway. Customers place an order, upload a photo or PDF of the transfer receipt, and staff verify it before preparing the flowers. This app runs that flow end to end, emails the customer at each step, and runs on shared cPanel hosting without SSH access.

## Highlights

- **Transfer-based checkout.** Delivery or store pickup, card messages, product variants and coupons. Totals are recalculated on the server from database prices inside a transaction that locks the product rows, instead of trusting the cart state held in the browser.
- **Payment proof review.** Receipts are checked for size, extension, real MIME type (read from the file's magic bytes with `finfo`), MIME and extension agreement, and polyglot content; EXIF metadata is stripped and files go to private storage that only the order's owner and admins can download. An optional OCR pass through the OCR.space API extracts the amount and date to help staff review; with OCR off, proofs wait for manual review.
- **Order lifecycle.** Status history per order, public tracking by code, a customer account with order history, and 11 transactional emails (order created, status changed, payment verified, proof rejected, in delivery, delivered, welcome, password reset and change, sign-in notice, new order for admins).
- **Password storage.** Argon2id (19 MiB, 2 iterations, 1 thread, following the OWASP cheat sheet) applied to an HMAC-SHA256 of the password with a server-side pepper, with rehash on login when parameters change.
- **Encrypted personal data.** Customer phone and address, the order's name, email, phone and delivery address, and payment transaction codes are encrypted at the model layer with Laravel's encrypter (AES-256-CBC with an HMAC).
- **Abuse controls.** Per-IP attempt limits on login, registration, password reset, Google sign-in, checkout and proof upload; a fraud score per order (order velocity per IP, unusual amounts, disposable email domains, bot user agents); signed coupon state so a Livewire client cannot alter a discount; and trap routes such as `/wp-admin` that log scanners to a separate security log.
- **Admin panel.** Orders, products and variants, customers, coupons, popups and promo banners, contact messages, analytics, users and roles (spatie/laravel-permission), an audit log viewer and site settings.

## Tech stack

- PHP 8.2+, Laravel 12, Livewire 3 with Flux UI, Alpine.js
- Tailwind CSS 4 and Vite 6
- MariaDB or MySQL
- Laravel Socialite (Google sign-in), spatie/laravel-permission

## Architecture

A server-rendered Laravel app where every page and admin screen is a Livewire component (`app/Livewire/Pages`, `app/Livewire/Admin`, `app/Livewire/Account`). Business rules live in plain service classes under `app/Services` (cart, coupons, email, file security, fraud detection, payment proof OCR, audit). Audit and security events are written to separate daily log channels, kept for 365 and 90 days. A bulk product import runs as an Artisan command (`products:import-csv`). Deployment targets shared hosting: `deploy-tools/` builds the release locally, and a standalone `cron.php` runs the scheduler and queue from cPanel's cron jobs (see [`docs/DEPLOY_CPANEL.md`](docs/DEPLOY_CPANEL.md)).

## Getting started

Requirements: PHP 8.2+ with the sodium, intl, gd, mbstring, mysql, curl, xml and bcmath extensions, Composer 2, Node.js 18+ and MariaDB 10.6+ or MySQL 8.

```bash
git clone https://github.com/TeguiHD/FloresDyD.git
cd FloresDyD
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Fill in the database, mail and `PASSWORD_PEPPER` values in `.env`. To create an initial admin, set `ADMIN_SEED_EMAIL`, `ADMIN_SEED_PASSWORD` and `ADMIN_SEED_NAME` before seeding; there are no hard-coded accounts.

```bash
php artisan migrate
php artisan db:seed      # roles, categories, social links and the admin from .env
npm run dev              # terminal 1
php artisan serve        # terminal 2
```

For production assets, run `npm run build`.

## Security

Beyond the points above: CSRF protection on all forms, a Content Security Policy with per-request nonces, HSTS in production, `X-Frame-Options`, `Permissions-Policy`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy`, and `no-store` caching on admin, account, checkout and sign-in pages. The full specification is in [`docs/ESPECIFICACION_SEGURIDAD_ARQUITECTURA.md`](docs/ESPECIFICACION_SEGURIDAD_ARQUITECTURA.md) (Spanish).

## License

Proprietary. Built for Flores D&D; all rights reserved.
