# Project Research Summary

**Project:** University Procurement Catalog (PHP/JavaScript Conversion)
**Domain:** Web-based procurement catalog with admin panel, file uploads, JWT auth
**Researched:** 2026-03-03
**Confidence:** HIGH

## Executive Summary

This research covers the conversion of a university procurement catalog system to PHP/JavaScript. The system is a catalog/inventory management application with 15,000+ items, featuring a public browsing interface, administrative panel for catalog management, image uploads, CSV import/export, and JWT-based authentication. Based on industry analysis, expert consensus strongly favors Laravel 11.x LTS as the core framework paired with Filament 3.x for the admin panel—this combination provides rapid development, security best practices, and maintainability without the overhead of building admin interfaces from scratch.

The recommended approach is a **layered architecture** following PHP best practices: Controllers handle HTTP requests, Services encapsulate business logic, Repositories abstract data access, and Models represent domain entities. This pattern is well-documented and proven for catalog systems. Key architectural decisions include using eager loading to prevent N+1 queries, storing images on the filesystem (not database), implementing cursor-based pagination for performance at scale, and processing bulk imports via streaming to handle memory constraints.

The primary risks are **performance degradation** as the catalog scales (mitigated by proper indexing and query optimization) and **security vulnerabilities** in file uploads (mitigated by reprocessing images, storing outside web root, and strict MIME validation). The research identifies 6 critical pitfalls with clear prevention strategies, and recommends testing on the target shared hosting environment early to avoid deployment surprises.

## Key Findings

### Recommended Stack

The research strongly recommends **Laravel 11.x LTS** as the core framework with **Filament 3.x** for the admin panel. This pairing is purpose-built for this use case—Laravel provides routing, ORM, migrations, and queue support, while Filament auto-generates CRUD admin panels with built-in file upload handling and role-based access. PHP 8.3+ is the minimum version (8.4+ preferred for extended support through Dec 2028). MySQL 8.0+ is recommended for production database compatibility with university IT infrastructure.

**Core technologies:**
- **PHP 8.3+**: Server-side language — Active security support through Dec 2027; modern features required by Laravel 11
- **Laravel 11.x LTS**: Full-stack PHP framework — Standard for PHP web apps; LTS receives security fixes until 2028
- **Filament 3.2+**: Admin panel framework — Auto-generates CRUD panels, handles uploads/forms; open source alternative to paid Laravel Nova
- **MySQL 8.0+**: Primary database — JSON columns, window functions; compatible with university shared hosting
- **Laravel Sanctum 4.3+**: API authentication — Official Laravel package for SPA/API token auth; simpler than Passport
- **Intervention Image 3.11+**: Image processing — Modern PHP image manipulation; resize, crop, format conversion
- **League CSV 9.28+**: CSV import/export — Streaming support for memory-efficient large file processing
- **Vanilla JavaScript ES2022+**: Frontend interactivity — No build step required; sufficient for catalog search, pagination, lightbox

### Expected Features

The feature research identifies clear boundaries between table stakes (must-have), differentiators (competitive advantage), and anti-features (commonly requested but problematic).

**Must have (table stakes):**
- **Item Catalog Management** — Core CRUD operations, categories, SKUs, pricing, descriptions with image handling
- **Search & Filtering** — Full-text search, faceted filters (category, price, supplier), sorting; performance critical for 15,000+ items
- **Category Hierarchy** — Tree structure with parent/child relationships for browseability
- **User Authentication** — JWT or session-based auth with role-based access control (RBAC)
- **Pagination** — Server-side pagination essential for performance at scale
- **Image Display** — Gallery view, lightbox, thumbnail generation, lazy loading
- **Bulk Import/Export** — CSV import with validation, error reporting; essential for initial catalog population
- **Responsive UI** — Mobile-friendly grid/table views for multi-device access
- **Basic Admin Dashboard** — Item/category CRUD, user management, system settings

**Should have (differentiators):**
- **Smart Search (Fuzzy/Auto-complete)** — Typo tolerance, synonyms, search analytics
- **Saved Searches / Lists** — Persistent filters, personal item lists for frequent reordering
- **Comparison View** — Side-by-side item comparison for decision making
- **Recently Viewed** — Session or user-based history for quick return
- **Quick Add / Cart** — Streamlined requisitioning workflow

**Defer (v2+):**
- **PunchOut Catalogs** — Requires cXML/OCI protocol implementation; significant complexity
- **Budget Integration** — Requires ERP connectivity; complex and brittle
- **Approval Workflows** — High complexity; only if compliance requirements emerge
- **Barcode/QR Scanning** — Mobile use case not validated; hardware dependencies

### Architecture Approach

Modern PHP catalog systems follow a **Layered Architecture** with clear separation: Presentation (Views/Admin Panel), Application (Controllers), Service (Business Logic), Data (Repositories), and Database layers. This pattern enables testability, flexibility, and maintainability.

**Major components:**
1. **Controllers** — Handle HTTP requests, validate input, delegate to services; kept thin (no business logic)
2. **Services** — Encapsulate business logic (ItemService, ImageService, ImportService); reusable across controllers
3. **Repositories** — Abstract data access behind interfaces; allows swapping storage mechanisms and enables testing
4. **Models/Entities** — Domain objects (Item, Category, User, Image) with validation rules
5. **Middleware** — Cross-cutting concerns (Auth, CORS, logging) via PSR-15 compatible pipeline

**Build order implications:** Database Layer (migrations, connection) → Models → Repositories → Services → Middleware → Controllers → Frontend. This order respects dependencies and allows incremental testing.

### Critical Pitfalls

The research identifies 6 critical pitfalls with specific prevention strategies:

1. **N+1 Query Death Spiral** — Catalog pages loading item data then making additional queries per item causes thousands of DB queries. **Prevention:** Use eager loading (JOINs), implement query logging, set max 10 queries per page limit.

2. **File Upload Security Cascade Failure** — PHP shells disguised as images lead to server compromise. **Prevention:** Use `finfo_file()` for MIME detection, store uploads outside web root, rename files to random hashes, reprocess images with GD/Imagick.

3. **CSV Import Memory Exhaustion** — Loading 15,000+ row CSVs into memory causes exhaustion. **Prevention:** Use `fgetcsv()` with generators for streaming, batch INSERTs (1000-5000 rows), process large files in background queue.

4. **JWT Authentication State Confusion** — Algorithm confusion, weak secrets, or treating JWTs like sessions creates security holes. **Prevention:** Whitelist algorithms (HS256 only), use 256+ bit secrets, store only user ID in payload, implement refresh token rotation.

5. **Pagination OFFSET Performance Cliff** — `LIMIT offset, count` becomes unusably slow on page 1000+. **Prevention:** Use cursor-based pagination (WHERE id > last_id), separate COUNT query with caching, limit max page depth.

6. **Shared Hosting Resource Limits** — Features work locally but fail on shared hosting due to `max_execution_time`, `memory_limit`, upload limits. **Prevention:** Design for lowest common denominator, test on actual hosting early, implement chunked uploads.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation & Core Backend
**Rationale:** Database schema and core domain models are prerequisites for all other features. Authentication and basic item management must exist before any catalog functionality.
**Delivers:** Database migrations, Item/Category/User models, JWT authentication, basic CRUD API endpoints
**Addresses:** Item Catalog Management (core), Category Hierarchy, User Authentication (table stakes)
**Avoids:** N+1 Query Death Spiral (via eager loading), JWT State Confusion (via algorithm whitelisting), Shared Hosting Limits (via early deployment testing)

### Phase 2: Public Catalog & Image System
**Rationale:** Public-facing catalog requires the core backend. Image handling is complex enough to warrant its own phase for security and performance.
**Delivers:** Public catalog views, search and filtering, pagination, image upload/processing/display, responsive UI
**Uses:** Intervention Image for processing, Vanilla JS for frontend interactivity
**Implements:** Repository pattern for data access, Service layer for image operations
**Avoids:** File Upload Security Cascade Failure (via reprocessing and secure storage), Pagination OFFSET Cliff (via cursor-based pagination)

### Phase 3: Admin Panel & Bulk Operations
**Rationale:** Filament admin panel depends on models from Phase 1. Bulk import/export is medium complexity and depends on stable item management.
**Delivers:** Filament-based admin dashboard, CSV import with validation, CSV export, bulk operations UI
**Uses:** Filament 3.x for admin UI, League CSV for streaming processing
**Implements:** ImportService with chunked processing
**Avoids:** CSV Memory Exhaustion (via streaming and batching)

### Phase 4: Enhanced Features (Post-MVP)
**Rationale:** Differentiator features add user value but are not required for launch. Can be added incrementally once core is stable.
**Delivers:** Smart search (fuzzy/auto-complete), saved searches/lists, comparison view, recently viewed
**Uses:** May require Meilisearch or similar for advanced search; otherwise vanilla JS enhancements

### Phase Ordering Rationale

- **Backend before Frontend:** All UI features depend on API endpoints; database schema must be stable
- **Core before Enhancement:** Table stakes features (search, pagination) must work before adding smart search
- **Security-critical features isolated:** Image uploads and bulk imports are high-risk; separated to allow focused security review
- **Shared hosting validation early:** Phase 1 should include deployment to target environment to catch resource limit issues

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 4 (Smart Search):** May need dedicated research on search indexing (Meilisearch vs MySQL FULLTEXT vs Elasticsearch) based on performance requirements
- **Phase 2 (Image System):** If image volume is high (>10K images), may need research on CDN integration and image optimization strategies

Phases with standard patterns (skip research-phase):
- **Phase 1 (Foundation):** Laravel + Filament patterns are well-documented with extensive tutorials
- **Phase 3 (Bulk Operations):** CSV streaming patterns established; League CSV documentation comprehensive

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Official Laravel, PHP.net, Packagist sources verified; industry standard choices |
| Features | HIGH | Industry research, competitor analysis, and procurement software best practices converge |
| Architecture | HIGH | Well-documented layered architecture pattern; multiple authoritative PHP sources |
| Pitfalls | HIGH | Specific technical pitfalls documented with prevention strategies from security and performance sources |

**Overall confidence:** HIGH

### Gaps to Address

- **Shared hosting specifics:** Research covers general patterns but specific host limitations (exact PHP version, extensions available) need validation during Phase 0/1
- **Filament customization limits:** While Filament is recommended, complex custom admin workflows may hit framework limits; prototype early
- **Image volume assumptions:** Research assumes moderate image volume; if catalog requires >50K images, CDN and storage architecture needs re-evaluation

## Sources

### Primary (HIGH confidence)
- https://www.php.net/supported-versions.php — PHP version support status
- https://laravel.com/docs/11.x/releases — Laravel release cycle and requirements
- https://packagist.org/packages/filament/filament — Admin panel package verification
- https://packagist.org/packages/laravel/sanctum — Auth library verification
- https://filamentphp.com/docs — Filament documentation
- [PHP: The Right Way - Design Patterns](https://phptherightway.com/pages/Design-Patterns.html) — Architecture patterns
- [Refactoring Guru - Design Patterns in PHP](https://refactoring.guru/design-patterns/php) — Pattern implementations

### Secondary (MEDIUM confidence)
- JAGGAER Higher Education Procurement Solutions — Industry feature benchmarks
- UC Davis Aggie Enterprise — Higher ed procurement case study
- Procurement Trends 2025/2026 — Feature prioritization insights
- Amazon Business Enterprise Procurement — Competitive feature analysis

### Tertiary (LOW confidence)
- Shared hosting-specific limitations — Varies by provider; needs validation
- Exact performance thresholds for pagination — Depends on actual data distribution

---
*Research completed: 2026-03-03*
*Ready for roadmap: yes*
