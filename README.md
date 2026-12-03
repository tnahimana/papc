# PAPC — Promotions des Actions Paysannes au Congo

![Laravel 12](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP 8.2+](https://img.shields.io/badge/PHP_8.2%2B-777BB4?style=flat-square&logo=php&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

Web application for **PAPC (Promotions des Actions Paysannes au Congo)**, a community and nonprofit organization supporting education, rural development, and humanitarian initiatives in the Democratic Republic of the Congo.

## Features

- **Mission & Programs Showcase:** Interactive hero carousel and dedicated pages highlighting key initiatives (education, community development, and impact stories).
- **Multi-Page Laravel Architecture:** Clean Blade templating (`layout.app`) with routes for Home (`/`), About (`/about`), Services (`/service`), Donations (`/donate`), Team (`/team`), Testimonials (`/testimonial`), and Contact (`/contact`).
- **Responsive UI:** Modern responsive design using Bootstrap 5, Google Fonts, Animate.css, and Font Awesome / Bootstrap Icons.

## Tech Stack

- **Backend:** PHP 8.2+, Laravel 12
- **Frontend:** Blade Templates, Bootstrap 5, CSS3, JavaScript, Vite
- **Tooling:** Composer, npm, PHPUnit

## Local Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
npm install && npm run build
php artisan serve
```
