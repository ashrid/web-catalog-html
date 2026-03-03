# Technology Stack Research

**Project:** University Procurement Catalog (PHP/JavaScript Conversion)
**Domain:** Web-based procurement catalog with admin panel, file uploads, JWT auth
**Researched:** 2026-03-03
**Confidence:** HIGH

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| PHP | 8.3+ | Server-side language | Active security support through Dec 2027; PHP 8.4+ preferred for active support through Dec 2028. PHP 8.3 is the minimum for modern libraries. Avoid PHP 8.1 (EOL) and any 7.x versions. |
| Laravel | 11.x LTS | Full-stack PHP framework | Standard for PHP web apps in 2025. Laravel 11 (released March 2024) requires PHP 8.2+ and provides modern routing, Eloquent ORM, migration system, and queue support. LTS version receives security fixes until 2028. |
| Filament | 3.2+ | Admin panel framework | Purpose-built for Laravel. Auto-generates CRUD admin panels, handles file uploads, forms, tables, and role-based access. Open source (vs paid Laravel Nova). Integrates with Laravel's auth system. |

### Database

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| MySQL | 8.0+ or 9.x | Primary database | Standard for shared hosting environments. MySQL 8.0+ provides JSON columns, window functions, and CTEs. Compatible with university IT infrastructure. |
| SQLite | 3.46+ | Development/testing | File-based, zero-config option for local development. Not recommended for production with concurrent writes. |

### Authentication & Security

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Laravel Sanctum | 4.3+ | API authentication | Official Laravel package for SPA/API token auth. Simpler than Passport for this use case. Supports token-based auth for JavaScript frontend. |
| firebase/php-jwt | 7.0+ | JWT token handling | Industry-standard JWT library. Lightweight, actively maintained by Google Firebase team. Use if custom JWT needed beyond Sanctum. |
| Laravel Breeze | 2.x | Auth scaffolding | Minimal auth starter kit. Provides login/register views and controllers that can be adapted for admin access. |

### File Handling & Processing

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Intervention Image | 3.11+ | Image processing | Modern PHP image manipulation library. Handles resize, crop, format conversion (JPG/PNG/WebP). Version 3.x is a complete rewrite with better API. |
| League CSV | 9.28+ | CSV import/export | The standard PHP CSV library. Handles large files, proper encoding, streaming for memory efficiency. Essential for bulk catalog imports. |
| PhpSpreadsheet | 2.x or 5.x | Excel import/export | Successor to PHPExcel. Handles XLSX/XLS files for bulk operations. Heavy dependency; use only if Excel support required beyond CSV. |
| Laravel Storage | Built-in | File storage abstraction | Unified API for local/S3 storage. Handles file uploads, visibility, URL generation. Required for image upload feature. |

### Frontend

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Vanilla JavaScript | ES2022+ | Frontend interactivity | No build step required. Modern JS (modules, fetch API, async/await) sufficient for catalog search, pagination, lightbox. Keeps deployment simple. |
| Tailwind CSS | 3.4+ or 4.x | Styling framework | Utility-first CSS. Can be used via CDN for prototyping or compiled for production. Filament uses Tailwind internally. |
| Alpine.js | 3.x | Lightweight reactivity | Optional. 15KB vanilla JS framework for reactive components (dropdowns, modals). Alternative to React/Vue for simple interactions. |

### Development Tools

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Composer | 2.7+ | Dependency management | Standard PHP package manager. Required for Laravel and all packages. Version 2.x has significant performance improvements over 1.x. |
| Laravel Pint | 1.x | Code formatting | Opinionated PHP code style fixer. Based on PHP-CS-Fixer with Laravel presets. Ensures consistent code style. |
| PHPUnit | 11.x | Testing framework | Standard for PHP unit testing. Laravel integrates seamlessly. |

## Installation

```bash
# Create Laravel project
composer create-project laravel/laravel:^11.0 procurement-catalog
cd procurement-catalog

# Core framework
composer require laravel/sanctum:^4.3
composer require filament/filament:^3.2

# File handling
composer require intervention/image:^3.11
composer require league/csv:^9.28

# Optional: Excel support (heavy dependency)
composer require phpoffice/phpspreadsheet:^2.0

# Optional: JWT if custom implementation needed
composer require firebase/php-jwt:^7.0

# Development tools
composer require --dev laravel/pint
composer require --dev phpunit/phpunit
```

## Alternatives Considered

| Category | Recommended | Alternative | When to Use Alternative |
|----------|-------------|-------------|-------------------------|
| Framework | Laravel 11 | Symfony 7.x | Use Symfony for enterprise-grade architecture, complex domain logic, or when strict DDD patterns required. Steeper learning curve. |
| Admin Panel | Filament 3.x | Laravel Nova | Nova is official but paid ($99/site). Use Nova if you need official support and don't mind the cost. Filament is free and feature-rich. |
| Auth | Sanctum | Passport | Passport is OAuth2-compliant but heavier. Use Passport if you need full OAuth2 flows (third-party API access). Sanctum is simpler for first-party SPAs. |
| Database | MySQL 8.x | PostgreSQL 16+ | Use PostgreSQL if you need advanced JSON operations, full-text search, or complex data types. MySQL is better for shared hosting compatibility. |
| Frontend | Vanilla JS | Inertia.js + Vue/React | Use Inertia if you want React/Vue components with Laravel routing. Adds build complexity but better for highly interactive UIs. |
| CSS | Tailwind | Bootstrap 5 | Use Bootstrap if team already familiar or need pre-built components. Tailwind is more flexible and modern. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| PHP 7.x or 8.0 | End-of-life, no security patches. PHP 7.4 EOL was Nov 2022. | PHP 8.3+ (minimum), PHP 8.4+ (preferred) |
| PHP 8.1 | End-of-life as of late 2025. No security support. | PHP 8.3+ |
| mysql_* functions | Deprecated since PHP 5.5, removed in PHP 7.0. SQL injection risk. | PDO or Eloquent ORM |
| CodeIgniter 3 | Legacy framework, minimal modern PHP features. CI4 exists but ecosystem smaller than Laravel. | Laravel or Symfony for new projects |
| Laravel 10 or earlier | Laravel 10 support ends early 2025. Missing Laravel 11 features (simplified structure, health routing). | Laravel 11.x LTS |
| Silex | Officially deprecated by Symfony team. No longer maintained. | Slim 4 or Laravel for micro-framework needs |
| Lumen | Laravel's micro-framework is essentially abandoned. No updates since 2022. | Full Laravel (boot time difference negligible with PHP 8+) or Slim 4 |
| PHPExcel | Deprecated, replaced by PhpSpreadsheet. Security vulnerabilities in old versions. | PhpSpreadsheet 2.x+ |
| Custom JWT implementation | Security risk if not implemented correctly. Timing attacks, algorithm confusion. | firebase/php-jwt or Laravel Sanctum |
| jQuery (2025) | Unnecessary overhead. Modern vanilla JS handles all jQuery use cases. | Vanilla JavaScript ES2022+ |
| Shared hosting with < PHP 8.1 | Incompatible with modern Laravel and security requirements. | Upgrade hosting or use PHP 8.3+ compatible host |

## Stack Patterns by Variant

**If deploying to shared hosting with limited resources:**
- Use Laravel but optimize with `composer install --optimize-autoloader --no-dev`
- Use database queue driver instead of Redis
- Enable OPcache via hosting control panel
- Use local disk storage instead of S3
- Consider SQLite for single-tenant deployments (but test concurrency)

**If building API-only (no Filament admin):**
- Use Laravel API resources
- Sanctum for token auth
- Skip Filament, build custom admin with Blade templates
- Consider Laravel Folio for page-based routing

**If high image processing volume:**
- Add Laravel Queue with database driver
- Process images asynchronously
- Consider intervention/image with GD driver (default) or Imagick for better quality

## Version Compatibility

| Package | Requires PHP | Compatible With | Notes |
|---------|--------------|-----------------|-------|
| Laravel 11.x | PHP 8.2+ | MySQL 8.0+, PostgreSQL 13+, SQLite 3.8+ | LTS until 2028 |
| Filament 3.2 | PHP 8.1+ | Laravel 10/11 | Requires Livewire 3.x |
| Intervention Image 3.x | PHP 8.1+ | GD or Imagick extension | Version 3 is API-incompatible with 2.x |
| firebase/php-jwt 7.x | PHP 8.0+ | Any framework | Major version 7 requires PHP 8.0+ |
| League CSV 9.x | PHP 8.0+ | Any framework | Streaming support for large files |

## Confidence Assessment

| Area | Confidence | Reason |
|------|------------|--------|
| PHP Versions | HIGH | Official PHP.net supported versions page verified |
| Laravel Version | HIGH | Laravel.com releases documentation verified |
| Package Versions | HIGH | Packagist.org verified for all major packages |
| Filament Choice | MEDIUM | Web research + community usage; rapidly evolving project |
| Shared Hosting Feasibility | MEDIUM | General patterns documented; specific host limitations vary |

## Sources

- https://www.php.net/supported-versions.php — PHP version support status (HIGH confidence)
- https://laravel.com/docs/11.x/releases — Laravel release cycle and requirements (HIGH confidence)
- https://packagist.org/packages/firebase/php-jwt — JWT library versions (HIGH confidence)
- https://packagist.org/packages/intervention/image — Image processing library (HIGH confidence)
- https://packagist.org/packages/league/csv — CSV library (HIGH confidence)
- https://packagist.org/packages/phpoffice/phpspreadsheet — Excel library (HIGH confidence)
- https://packagist.org/packages/filament/filament — Admin panel (HIGH confidence)
- https://packagist.org/packages/laravel/sanctum — Auth library (HIGH confidence)
- https://packagist.org/packages/vlucas/phpdotenv — Environment management (HIGH confidence)
- https://filamentphp.com/docs — Filament documentation (MEDIUM confidence)

---
*Stack research for: University Procurement Catalog*
*Researched: 2026-03-03*
