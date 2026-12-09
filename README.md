# LED Display E-commerce Platform

A full e-commerce website for LED display products, built with Laravel. It has a customer-facing store and a complete admin panel to manage products, content and enquiries, plus a custom site search engine, an FAQ chatbot and an LED wall calculator.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Features

### Store (customer side)
- Home page with banners (image and video) and configurable theme sections
- Product catalogue by category, with product attributes, features, image galleries and spec sheets
- **Site search engine** — custom query parser and product/site index for relevant results
- **LED wall calculator** — works out an LED wall setup from the chosen LED module
- **FAQ chatbot** — answers common and product-specific questions, with chat logs
- Customer accounts, **cart** and **wishlist**
- Downloadable catalogues and certifications
- Blog, testimonials and demo request form
- XML sitemap and redirects for old URLs (SEO)

### Admin panel
- Dashboard
- Manage products, categories, attributes and attribute values
- Manage banners, theme sections, catalogues, certifications and LED modules
- Blog posts and testimonials
- Chatbot FAQs
- View demo requests
- Site settings

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.3, Laravel 13, Eloquent ORM |
| Frontend | Blade templates, CSS, JavaScript |
| Database | MySQL |
| Tooling | Laravel Pint, PHPUnit |

## Project structure

```
app/Http/Controllers/Admin/   admin panel controllers (products, banners, settings, ...)
app/Http/Controllers/Store/   storefront controllers (cart, wishlist, search, chatbot, ...)
app/Services/                 Cart, ChatbotService, LedCalculationService
app/Services/Search/          QueryParser, ProductIndex, SiteIndex, SearchEngine
app/Support/SpecSheet.php     product specification sheets
```

## Getting started

```bash
git clone https://github.com/Dev-Santhosh-steven/ecommerce.git
cd ecommerce
composer install
cp .env.example .env
php artisan key:generate
# set your database details in .env
php artisan migrate
php artisan storage:link
php artisan serve
```

Open http://127.0.0.1:8000. The admin panel uses users with the `is_admin` flag.

## Author

**Santhosh** — [GitHub](https://github.com/Dev-Santhosh-steven)
