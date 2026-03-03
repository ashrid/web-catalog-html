# Architecture Research: PHP Catalog/Inventory Systems

**Domain:** University Procurement Catalog (PHP/JavaScript Conversion)
**Researched:** 2026-03-03
**Confidence:** HIGH

## Standard Architecture

### System Overview

Modern PHP catalog/inventory systems follow a **Layered Architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │   Public    │  │   Admin     │  │   Auth      │  │   Upload   │ │
│  │   Views     │  │   Panel     │  │   Views     │  │   Handler  │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘ │
│         │                │                │               │        │
├─────────┴────────────────┴────────────────┴───────────────┴────────┤
│                     APPLICATION LAYER                                │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Controllers                             │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │   │
│  │  │ Catalog  │ │  Item    │ │  Auth    │ │  Import/ │       │   │
│  │  │Controller│ │Controller│ │Controller│ │ Export   │       │   │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘       │   │
│  └───────┼────────────┼────────────┼────────────┼─────────────┘   │
│          │            │            │            │                  │
├──────────┴────────────┴────────────┴────────────┴──────────────────┤
│                      SERVICE LAYER                                   │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │   Item      │  │   Search    │  │   Image     │  │   Import   │ │
│  │   Service   │  │   Service   │  │   Service   │  │   Service  │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘ │
│         │                │                │               │        │
├─────────┴────────────────┴────────────────┴───────────────┴────────┤
│                      DATA LAYER                                      │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │  Item       │  │  Category   │  │   User      │  │   Image    │ │
│  │ Repository  │  │ Repository  │  │ Repository  │  │ Repository │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘ │
│         │                │                │               │        │
├─────────┴────────────────┴────────────────┴───────────────┴────────┤
│                      DATABASE                                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │
│  │   items    │  │ categories │  │   users    │  │    images    │  │
│  └────────────┘  └────────────┘  └────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| **Controllers** | Handle HTTP requests, validate input, delegate to services | PHP classes with action methods |
| **Services** | Business logic, orchestrate operations, enforce rules | Service classes with focused methods |
| **Repositories** | Data access abstraction, query building | Repository pattern with interfaces |
| **Models/Entities** | Domain objects, business rules, validation | PHP classes with typed properties |
| **Views** | Template rendering, UI presentation | PHP templates or Twig/Blade |
| **Middleware** | Cross-cutting concerns (auth, logging, CORS) | PSR-15 compatible middleware |

## Recommended Project Structure

For a university procurement catalog system:

```
/procurement-catalog
├── /config                     # Configuration files
│   ├── database.php            # Database configuration
│   ├── routes.php              # Route definitions
│   └── app.php                 # Application settings
├── /public                     # Web server document root
│   ├── index.php               # Front controller (entry point)
│   ├── /assets                 # CSS, JS, images
│   │   ├── /css
│   │   ├── /js
│   │   └── /images
│   └── /uploads                # User-uploaded files
│       └── /items              # Item images
├── /src                        # Core PHP source code
│   ├── /Controllers            # HTTP request handlers
│   │   ├── CatalogController.php
│   │   ├── ItemController.php
│   │   ├── AuthController.php
│   │   ├── CategoryController.php
│   │   └── ImportController.php
│   ├── /Services               # Business logic layer
│   │   ├── ItemService.php
│   │   ├── CategoryService.php
│   │   ├── ImageService.php
│   │   ├── ImportService.php
│   │   └── ExportService.php
│   ├── /Repositories           # Data access layer
│   │   ├── ItemRepository.php
│   │   ├── CategoryRepository.php
│   │   ├── UserRepository.php
│   │   └── ImageRepository.php
│   ├── /Models                 # Domain entities
│   │   ├── Item.php
│   │   ├── Category.php
│   │   ├── User.php
│   │   └── Image.php
│   ├── /Middleware             # HTTP middleware
│   │   ├── AuthMiddleware.php
│   │   ├── CorsMiddleware.php
│   │   └── JsonMiddleware.php
│   ├── /Database               # Database utilities
│   │   ├── Connection.php
│   │   └── QueryBuilder.php
│   └── /Utils                  # Helper utilities
│       ├── JWT.php
│       ├── Validator.php
│       └── FileUploader.php
├── /resources                  # Non-PHP resources
│   └── /views                  # Templates
│       ├── /layouts
│       ├── /catalog
│       ├── /admin
│       └── /partials
├── /storage                    # Writable runtime data
│   ├── /cache
│   ├── /logs
│   └── /temp                   # Temporary upload processing
├── /tests                      # Test suites
│   ├── /Unit
│   └── /Integration
├── /migrations                 # Database migrations
├── composer.json               # Dependencies & autoloading
└── .env                        # Environment variables
```

### Structure Rationale

- **public/**: Only folder exposed to web server; all requests go through index.php (Front Controller pattern)
- **src/Controllers/**: Thin controllers that delegate to services; no business logic
- **src/Services/**: Contains business rules; reusable across controllers
- **src/Repositories/**: Abstracts database access; allows swapping implementations
- **src/Models/**: Plain PHP objects representing domain entities
- **storage/**: Writable directory for cache, logs, and temporary processing files

## Architectural Patterns

### Pattern 1: Front Controller

**What:** Single entry point (index.php) that handles all requests and dispatches to appropriate controllers.

**When to use:** All web applications; enables centralized request handling, routing, and middleware.

**Trade-offs:**
- Pros: Centralized control, clean URLs, consistent middleware application
- Cons: Slight overhead, requires URL rewriting

**Example:**
```php
<?php
// public/index.php
require_once __DIR__ . '/../vendor/autoload.php';

$router = new Router();
$router->get('/api/items', [ItemController::class, 'index']);
$router->get('/api/items/{id}', [ItemController::class, 'show']);
$router->post('/api/items', [ItemController::class, 'create']);
$router->put('/api/items/{id}', [ItemController::class, 'update']);
$router->delete('/api/items/{id}', [ItemController::class, 'delete']);

$dispatcher = new Dispatcher($router);
$dispatcher->handle(Request::fromGlobals());
```

### Pattern 2: Repository Pattern

**What:** Abstracts data access behind interfaces; controllers/services depend on interfaces, not concrete implementations.

**When to use:** When you need flexibility to change storage mechanisms (MySQL to PostgreSQL, or add caching).

**Trade-offs:**
- Pros: Testability, flexibility, separation of concerns
- Cons: Additional abstraction layer, more code

**Example:**
```php
<?php
// src/Repositories/ItemRepositoryInterface.php
interface ItemRepositoryInterface {
    public function findById(int $id): ?Item;
    public function findAll(array $filters = [], int $page = 1, int $perPage = 15): PaginatedResult;
    public function save(Item $item): void;
    public function delete(int $id): void;
    public function search(string $query, ?int $categoryId = null): array;
}

// src/Repositories/MySQLItemRepository.php
class MySQLItemRepository implements ItemRepositoryInterface {
    public function __construct(private PDO $pdo) {}

    public function findById(int $id): ?Item {
        $stmt = $this->pdo->prepare("SELECT * FROM items WHERE id = ?");
        $stmt->execute([$id]);
        $row = $stmt->fetch();
        return $row ? Item::fromArray($row) : null;
    }
    // ...
}
```

### Pattern 3: Service Layer

**What:** Encapsulates business logic in dedicated service classes; keeps controllers thin.

**When to use:** When business rules are complex or shared across multiple controllers.

**Trade-offs:**
- Pros: Reusability, testability, clear separation of concerns
- Cons: Additional layer of indirection

**Example:**
```php
<?php
// src/Services/ItemService.php
class ItemService {
    public function __construct(
        private ItemRepositoryInterface $itemRepo,
        private ImageService $imageService,
        private Validator $validator
    ) {}

    public function createItem(array $data, array $uploadedFiles): Item {
        $this->validator->validate($data, Item::rules());

        $item = new Item($data);
        $this->itemRepo->save($item);

        if (!empty($uploadedFiles['images'])) {
            $this->imageService->processUploads($item->getId(), $uploadedFiles['images']);
        }

        return $item;
    }
}
```

### Pattern 4: Middleware Pipeline

**What:** Chain of handlers that process requests before reaching controllers; each middleware can modify request/response or short-circuit.

**When to use:** Cross-cutting concerns like authentication, CORS, logging, rate limiting.

**Trade-offs:**
- Pros: Reusable, composable, clean separation of concerns
- Cons: Can make debugging harder if overused

**Example:**
```php
<?php
// src/Middleware/AuthMiddleware.php
class AuthMiddleware implements MiddlewareInterface {
    public function __construct(private JWT $jwt) {}

    public function process(Request $request, Handler $handler): Response {
        $token = $request->getHeader('Authorization');

        if (!$token || !$this->jwt->verify($token)) {
            return new Response(401, ['error' => 'Unauthorized']);
        }

        $request = $request->withAttribute('user', $this->jwt->decode($token));
        return $handler->handle($request);
    }
}

// Applied to routes
$router->group('/api/admin', function($router) {
    $router->get('/items', [AdminController::class, 'items']);
    $router->post('/items', [AdminController::class, 'createItem']);
})->middleware(AuthMiddleware::class);
```

## Data Flow

### Request Flow

```
[Browser Request]
       ↓
[Web Server] → [public/index.php]
       ↓
[Front Controller]
       ↓
[Middleware Pipeline] → Auth → CORS → Logging
       ↓
[Router] → Matches route to Controller
       ↓
[Controller] → Validates input
       ↓
[Service Layer] → Business logic
       ↓
[Repository] → Database queries
       ↓
[Database] → Returns data
       ↓
[Repository] → Maps to Models
       ↓
[Service] → Applies transformations
       ↓
[Controller] → Formats response
       ↓
[JSON Response] → [Browser]
```

### Key Data Flows

1. **Item Creation Flow:**
   - Request → AuthMiddleware → ItemController → ItemService → ItemRepository → Database
   - Images: ItemService → ImageService → File storage + ImageRepository

2. **Catalog Browse Flow:**
   - Request → CatalogController → ItemService (with filters/pagination) → ItemRepository → Database
   - Response: Items with categories, paginated

3. **Bulk Import Flow:**
   - Upload → ImportController → ImportService (chunked processing)
   - Validation → Batch insert via ItemRepository
   - Progress tracking via session or database

4. **Search Flow:**
   - Request → SearchController → SearchService → ItemRepository (with search query)
   - Optional: Cache layer for frequent queries

## Component Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| **Browser ↔ Controller** | HTTP/JSON | RESTful API or form submissions |
| **Controller ↔ Service** | Direct method calls | DTOs for data transfer |
| **Service ↔ Repository** | Interface methods | Dependency injection |
| **Repository ↔ Database** | PDO/Prepared statements | SQL abstraction |
| **Service ↔ File System** | File upload handlers | Validation, virus scanning |

## Build Order Implications

Based on component dependencies, recommended build order:

1. **Database Layer** (Foundation)
   - Migrations
   - Connection management
   - Base Repository class

2. **Models** (Domain definitions)
   - Item, Category, User entities
   - Validation rules

3. **Repositories** (Data access)
   - CRUD operations
   - Search/query methods

4. **Services** (Business logic)
   - ItemService
   - ImageService
   - Import/ExportService

5. **Middleware** (Cross-cutting)
   - AuthMiddleware (depends on JWT utility)
   - CORS, logging

6. **Controllers** (HTTP interface)
   - Public catalog endpoints
   - Admin endpoints

7. **Frontend** (Presentation)
   - Templates/views
   - JavaScript interactivity

## Scaling Considerations

| Scale | Users | Items | Architecture Adjustments |
|-------|-------|-------|--------------------------|
| **Small** | < 100 | < 10K | Single server, file-based sessions, no caching needed |
| **Medium** | 100-1K | 10K-100K | Database indexing, query caching, image CDN |
| **Large** | 1K+ | 100K+ | Read replicas, Redis caching, queue workers for imports |

### Scaling Priorities

1. **First bottleneck: Database queries**
   - Add indexes on search fields (name, sku, category_id)
   - Implement query result caching
   - Use pagination for all list endpoints

2. **Second bottleneck: Image serving**
   - Serve images from separate domain/subdomain
   - Implement image resizing/caching
   - Consider CDN for static assets

3. **Third bottleneck: Bulk operations**
   - Move CSV import/export to background jobs
   - Use queue system (Redis) for processing
   - Implement progress tracking

## Anti-Patterns

### Anti-Pattern 1: Fat Controllers

**What people do:** Put business logic directly in controllers.

**Why it's wrong:** Controllers become unmaintainable, logic cannot be reused, testing is difficult.

**Do this instead:** Move business logic to Service classes; keep controllers thin (request validation + service call + response formatting).

### Anti-Pattern 2: Direct Database Access in Controllers

**What people do:** Execute SQL queries directly from controller methods.

**Why it's wrong:** Tight coupling to database schema, difficult to test, no abstraction.

**Do this instead:** Use Repository pattern; controllers depend on repository interfaces.

### Anti-Pattern 3: Synchronous Bulk Processing

**What people do:** Process large CSV imports or image uploads in the HTTP request cycle.

**Why it's wrong:** Request timeouts, poor user experience, server resource exhaustion.

**Do this instead:** Use chunked processing with progress tracking; queue large jobs for background processing.

### Anti-Pattern 4: Storing Images in Database

**What people do:** Store image binary data in BLOB columns.

**Why it's wrong:** Database bloat, slower backups, difficult to serve via CDN.

**Do this instead:** Store files on filesystem/object storage; store file paths/metadata in database.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| **JWT Library** | Composer package (firebase/php-jwt) | Token generation/validation |
| **CSV Processing** | Native fgetcsv/fputcsv or league/csv | Streaming for large files |
| **Image Processing** | GD or Intervention/Image | Resize, optimize on upload |
| **Excel Import** | PhpSpreadsheet | For XLSX support (higher memory) |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| **Public API ↔ Admin API** | Shared controllers with middleware differentiation | Same endpoints, different auth requirements |
| **Item Service ↔ Image Service** | Direct method calls | Image service handles file operations |
| **Import Service ↔ Item Repository** | Batch operations | Transaction per chunk for reliability |

## Sources

- [PHP: The Right Way - Design Patterns](https://phptherightway.com/pages/Design-Patterns.html)
- [Tony Marston - MVC Design Pattern for PHP](https://www.tonymarston.net/php-mysql/model-view-controller.html)
- [Refactoring Guru - Design Patterns in PHP](https://refactoring.guru/design-patterns/php)
- [Nikola Posa - On Structuring PHP Projects](https://www.nikolaposa.in.rs/blog/2017/01/16/on-structuring-php-projects/)
- [Pennine Techno Labs - Modern PHP Project Structure](https://penninetechnolabs.com/blog/structure-a-modern-php-project/)
- [IRJMETS - Jewellery Shop Management System (2025)](https://www.irjmets.com/uploadedfiles/paper//issue_4_april_2025/72540/final/fin_irjmets1744868610.pdf)
- [Seahi Publications - Web-Based Inventory Management (2025)](https://www.seahipublications.org/wp-content/uploads/2025/01/IJIISTR-M-15-2025.pdf)

---
*Architecture research for: University Procurement Catalog*
*Researched: 2026-03-03*
