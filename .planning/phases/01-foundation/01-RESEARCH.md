# Phase 1: Foundation - Research

**Researched:** 2026-03-03
**Domain:** Laravel 11.x + Filament 3.x, JWT Authentication, Database Schema Design
**Confidence:** HIGH

## Summary

Phase 1 establishes the core backend infrastructure for the University Procurement Catalog using Laravel 11.x LTS with Filament 3.x for the admin panel. This foundation phase focuses on database schema design, JWT-based authentication via Laravel Sanctum, and CRUD operations for categories and items.

The recommended approach leverages Laravel's built-in conventions and Filament's auto-generated admin panels to accelerate development while maintaining security best practices. Key architectural decisions include using eager loading to prevent N+1 queries, implementing proper JWT token handling with algorithm whitelisting, and enforcing SKU uniqueness at the database level.

**Primary recommendation:** Use Laravel 11.x with Filament 3.x, Sanctum for JWT authentication, and MySQL 8.0+ with proper indexing for the foundation layer.

## User Constraints (from CONTEXT.md)

### Locked Decisions

**Tech Stack:**
- **Framework**: Laravel 11.x LTS with Filament 3.2+ admin panel
- **Database**: MySQL 8.0+ (JSON columns for extensibility)
- **Authentication**: Laravel Sanctum 4.3+ for JWT token-based auth
- **PHP Version**: 8.3+ (active support through Dec 2027)

**Admin Panel Approach:**
- Use Filament's auto-generated CRUD resources for rapid development
- Admin interface at `/admin` route
- Default Filament theming (customization in later phases)
- Form validation via Filament's built-in validation rules

**Database Schema:**
- **Categories**: id, name, description, parent_id (self-referential for hierarchy), timestamps
- **Items**: id, name, sku (unique), category_id, description (text), unit, price, timestamps
- **Users**: id, username, email, password_hash, role, timestamps
- **JWT Tokens**: Use Sanctum's default token table

**Authentication Flow:**
- Login endpoint: POST `/api/auth/login` returns JWT token
- Token validity: 24 hours
- Logout: Client-side token deletion
- Protected routes: Middleware validates token via Sanctum

**Validation Rules:**
- SKU: Unique, required, alphanumeric with dashes/underscores
- Name: Required, max 255 chars
- Category: Required, must exist in categories table
- Price: Required, numeric, positive
- Password: bcrypt with cost factor 12

### Claude's Discretion
- Exact Filament resource field organization (tabs vs sidebar)
- Database index naming conventions
- Specific validation error message wording
- API response structure details (follow JSON:API or simple JSON)

### Deferred Ideas (OUT OF SCOPE)
- Admin dashboard widgets/analytics — Phase 4
- Advanced user roles (super admin vs catalog manager) — v2
- API rate limiting — Phase 4

## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| AUTH-01 | Admin can log in with username and password | Laravel Sanctum 4.3+ provides token-based auth; implement custom login endpoint |
| AUTH-02 | Admin receives JWT token valid for 24 hours | Sanctum tokens support expiration; configure in config/sanctum.php |
| AUTH-03 | Token is validated on all protected API endpoints | Sanctum middleware `auth:sanctum` validates tokens automatically |
| AUTH-04 | Admin can log out (token invalidated client-side) | Client deletes token; optional server-side token revocation via Sanctum |
| AUTH-05 | Passwords are hashed with bcrypt (cost factor 12+) | Laravel Hash facade uses bcrypt by default; verify cost factor in config |
| CATEGORY-01 | Admin can create categories with name and description | Filament Resource with form fields for name/description |
| CATEGORY-02 | Admin can edit existing categories | Filament EditAction on resource table |
| CATEGORY-03 | Admin can delete categories (with confirmation) | Filament DeleteAction with confirmation modal |
| CATEGORY-04 | Categories are displayed in hierarchical tree structure | Filament Tree plugin or custom recursive relation display |
| CATEGORY-05 | Public users can view all categories | API endpoint with eager-loaded category tree |
| ITEM-01 | Admin can create items with name, SKU, category, description, unit, and price | Filament Resource with all fields; SKU unique validation |
| ITEM-02 | Admin can edit existing items | Filament EditAction on resource table |
| ITEM-03 | Admin can delete items (with confirmation) | Filament DeleteAction with confirmation modal |
| ITEM-08 | SKU is unique across all items | Database unique constraint + validation rule |
| UI-03 | Admin panel has clean, organized interface | Filament provides clean default theming |
| UI-04 | All forms have validation feedback | Filament forms show validation errors inline |
| UI-06 | Success/error messages are displayed after actions | Filament notifications for CRUD operations |
| SECURITY-01 | All user inputs are sanitized before storage | Laravel's Eloquent ORM uses prepared statements by default |
| SECURITY-03 | API endpoints require authentication where appropriate | Sanctum middleware on protected routes |
| SECURITY-05 | Database queries use prepared statements | Laravel Query Builder and Eloquent use PDO prepared statements |

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| PHP | 8.3+ | Server-side language | Active security support through Dec 2027 |
| Laravel | 11.x LTS | Full-stack PHP framework | Standard for PHP web apps; LTS until 2028 |
| Filament | 3.2+ | Admin panel framework | Auto-generates CRUD panels; purpose-built for Laravel |
| MySQL | 8.0+ | Primary database | JSON columns, window functions; shared hosting compatible |
| Laravel Sanctum | 4.3+ | API authentication | Official Laravel package; simpler than Passport |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Laravel Pint | 1.x | Code formatting | Development only; Laravel preset for PHP-CS-Fixer |
| PHPUnit | 11.x | Testing framework | Unit and feature testing |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Sanctum | Passport | Passport is OAuth2-compliant but heavier; use only if OAuth2 needed |
| Filament | Nova | Nova is paid ($99/site); Filament is free and feature-rich |
| MySQL | PostgreSQL | PostgreSQL has better JSON ops; MySQL better for shared hosting |

**Installation:**
```bash
# Create Laravel project
composer create-project laravel/laravel:^11.0 procurement-catalog
cd procurement-catalog

# Core dependencies
composer require laravel/sanctum:^4.3
composer require filament/filament:^3.2

# Development tools
composer require --dev laravel/pint
composer require --dev phpunit/phpunit

# Publish Sanctum config
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

## Architecture Patterns

### Recommended Project Structure
```
app/
├── Filament/
│   └── Resources/
│       ├── CategoryResource.php
│       └── ItemResource.php
├── Http/
│   ├── Controllers/
│   │   └── Api/
│   │       ├── AuthController.php
│   │       └── CategoryController.php
│   ├── Middleware/
│   │   └── EnsureTokenIsValid.php
│   └── Requests/
│       ├── LoginRequest.php
│       └── StoreItemRequest.php
├── Models/
│   ├── Category.php
│   ├── Item.php
│   └── User.php
├── Services/
│   └── AuthService.php
└── Providers/
    └── FilamentServiceProvider.php
database/
├── migrations/
│   ├── 0001_01_01_000000_create_users_table.php
│   ├── 0001_01_01_000001_create_categories_table.php
│   ├── 0001_01_01_000002_create_items_table.php
│   └── 0001_01_01_000003_create_personal_access_tokens_table.php
└── seeders/
    ├── DatabaseSeeder.php
    └── AdminUserSeeder.php
```

### Pattern 1: Filament Resource Pattern
**What:** Auto-generate admin CRUD from Eloquent models using Filament resources
**When to use:** All admin CRUD operations in this phase
**Example:**
```php
// Source: https://filamentphp.com/docs/3.x/panels/resources/getting-started
class ItemResource extends Resource
{
    protected static ?string $model = Item::class;

    public static function form(Form $form): Form
    {
        return $form->schema([
            TextInput::make('name')->required()->maxLength(255),
            TextInput::make('sku')->required()->unique(),
            Select::make('category_id')
                ->relationship('category', 'name')
                ->required(),
            Textarea::make('description'),
            TextInput::make('unit')->required(),
            TextInput::make('price')->numeric()->required(),
        ]);
    }
}
```

### Pattern 2: Eager Loading Pattern
**What:** Load related data in single query using `with()` to prevent N+1
**When to use:** Any query fetching models with relationships
**Example:**
```php
// Source: https://laravel.com/docs/11.x/eloquent-relationships#eager-loading
// BAD: N+1 queries
$items = Item::all();
foreach ($items as $item) {
    echo $item->category->name; // Query per item
}

// GOOD: 2 queries total
$items = Item::with('category')->get();
foreach ($items as $item) {
    echo $item->category->name; // Already loaded
}
```

### Pattern 3: Form Request Validation
**What:** Separate validation logic into dedicated request classes
**When to use:** All API endpoints accepting user input
**Example:**
```php
// Source: https://laravel.com/docs/11.x/validation#form-request-validation
class StoreItemRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255',
            'sku' => 'required|string|unique:items,sku',
            'category_id' => 'required|exists:categories,id',
            'price' => 'required|numeric|min:0',
        ];
    }
}
```

### Anti-Patterns to Avoid
- **Lazy loading in loops:** Always eager load relationships for catalog listings
- **Raw SQL without parameterization:** Use Query Builder or Eloquent for all queries
- **Storing passwords in JWT payload:** Only store user ID, fetch other data from DB
- **Accepting `alg: none` in JWT:** Whitelist only HS256 algorithm

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Admin CRUD UI | Custom Blade templates | Filament Resources | Auto-generated, validated, extensible |
| JWT token generation | Custom JWT implementation | Laravel Sanctum | Security-reviewed, maintained by Laravel team |
| Form validation | Manual validation in controllers | Laravel Form Requests | Reusable, testable, automatic error handling |
| Database migrations | Manual SQL scripts | Laravel Migrations | Version controlled, rollback support |
| Password hashing | Custom hash functions | Laravel Hash facade | bcrypt with proper cost factor, secure |

**Key insight:** Laravel and Filament provide battle-tested solutions for common web app patterns. Custom implementations risk security vulnerabilities and maintenance burden.

## Common Pitfalls

### Pitfall 1: N+1 Query Death Spiral in Catalog Listings
**What goes wrong:** Loading items then accessing category for each item causes thousands of queries
**Why it happens:** ORM lazy loading without realizing query cost
**How to avoid:** Use `with('category')` eager loading; set query log limit in development
**Warning signs:** Query count increases linearly with items per page

### Pitfall 2: JWT Authentication State Confusion
**What goes wrong:** Algorithm confusion, weak secrets, or treating JWTs like sessions
**Why it happens:** Accepting `alg: none`, using weak secrets, storing sensitive data in payload
**How to avoid:** Whitelist HS256 only; use 256+ bit secrets; store only user ID in payload
**Warning signs:** JWTs never expire; payload contains passwords or roles

### Pitfall 3: Missing Database Constraints
**What goes wrong:** SKU uniqueness enforced only in application, not database
**Why it happens:** Race conditions allow duplicate SKUs under load
**How to avoid:** Add `unique` constraint in migration; use database transactions
**Warning signs:** Duplicate data appearing; validation passing but save failing

### Pitfall 4: Insufficient Input Sanitization
**What goes wrong:** XSS via item descriptions or other user input
**Why it happens:** Outputting raw user input without escaping
**How to avoid:** Use `htmlspecialchars()` when outputting; validate on input
**Warning signs:** HTML/JS appearing in rendered output

## Code Examples

### Sanctum JWT Authentication Setup
```php
// Source: https://laravel.com/docs/11.x/sanctum
// config/sanctum.php - Token expiration
'expiration' => 1440, // 24 hours in minutes

// routes/api.php
Route::post('/auth/login', [AuthController::class, 'login']);
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/auth/logout', [AuthController::class, 'logout']);
    Route::get('/categories', [CategoryController::class, 'index']);
});

// AuthController
public function login(LoginRequest $request)
{
    $user = User::where('username', $request->username)->first();

    if (!$user || !Hash::check($request->password, $user->password)) {
        return response()->json(['message' => 'Invalid credentials'], 401);
    }

    $token = $user->createToken('auth-token', expiresAt: now()->addDay())->plainTextToken;

    return response()->json(['token' => $token]);
}
```

### Database Migration with Constraints
```php
// Source: https://laravel.com/docs/11.x/migrations
// Categories migration
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->foreignId('parent_id')->nullable()->constrained('categories');
    $table->timestamps();
});

// Items migration
Schema::create('items', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('sku')->unique(); // Database-level uniqueness
    $table->foreignId('category_id')->constrained();
    $table->text('description')->nullable();
    $table->string('unit');
    $table->decimal('price', 10, 2);
    $table->timestamps();

    $table->index(['category_id', 'name']); // For catalog queries
});
```

### Filament Resource with Validation
```php
// Source: https://filamentphp.com/docs/3.x/forms/validation
class ItemResource extends Resource
{
    public static function table(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('name')->searchable(),
                TextColumn::make('sku')->searchable(),
                TextColumn::make('category.name'),
                TextColumn::make('price')->money('USD'),
            ])
            ->actions([
                Tables\Actions\EditAction::make(),
                Tables\Actions\DeleteAction::make()
                    ->requiresConfirmation(),
            ]);
    }
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Laravel 10.x | Laravel 11.x | March 2024 | Simplified structure, health routing, PHP 8.2+ required |
| Passport for API auth | Sanctum for SPA auth | 2020+ | Simpler token management for first-party apps |
| Manual admin panels | Filament auto-generation | 2023+ | Rapid CRUD development with security built-in |
| jQuery/Vue for admin | Livewire (Filament) | 2023+ | Server-side reactivity, less JS complexity |

**Deprecated/outdated:**
- PHP 7.x or 8.0: End-of-life, no security patches
- Laravel 10 or earlier: Support ends early 2025
- Custom JWT implementations: Security risk, use established libraries

## Open Questions

1. **Filament Customization Limits**
   - What we know: Filament supports custom themes and components
   - What's unclear: Exact complexity for highly customized admin workflows
   - Recommendation: Start with defaults, customize in later phases

2. **Shared Hosting PHP Extensions**
   - What we know: Laravel 11 requires PHP 8.2+, common extensions
   - What's unclear: Exact extensions available on target hosting
   - Recommendation: Test deployment early in Phase 1

## Sources

### Primary (HIGH confidence)
- https://laravel.com/docs/11.x/releases — Laravel 11 release cycle and requirements
- https://laravel.com/docs/11.x/sanctum — Sanctum authentication documentation
- https://filamentphp.com/docs — Filament admin panel documentation
- https://packagist.org/packages/laravel/sanctum — Package verification
- https://packagist.org/packages/filament/filament — Package verification

### Secondary (MEDIUM confidence)
- https://phptherightway.com/ — PHP best practices
- https://refactoring.guru/design-patterns/php — Design pattern implementations

### Tertiary (LOW confidence)
- Specific shared hosting limitations — varies by provider; needs validation

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — Official Laravel/Filament documentation verified
- Architecture: HIGH — Well-documented Laravel patterns
- Pitfalls: HIGH — Specific technical pitfalls documented with prevention strategies

**Research date:** 2026-03-03
**Valid until:** 2026-04-03 (30 days for stable stack)
