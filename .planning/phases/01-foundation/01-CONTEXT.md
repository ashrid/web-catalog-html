# Phase 1: Foundation - Context

**Gathered:** 2026-03-03
**Status:** Ready for planning

<domain>
## Phase Boundary

Core backend infrastructure and admin CRUD operations functional. This phase establishes the Laravel application with Filament admin panel, database schema for items and categories, JWT authentication, and basic admin CRUD interfaces.

</domain>

<decisions>
## Implementation Decisions

### Tech Stack
- **Framework**: Laravel 11.x LTS with Filament 3.2+ admin panel
- **Database**: MySQL 8.0+ (JSON columns for extensibility)
- **Authentication**: Laravel Sanctum 4.3+ for JWT token-based auth
- **PHP Version**: 8.3+ (active support through Dec 2027)

### Admin Panel Approach
- Use Filament's auto-generated CRUD resources for rapid development
- Admin interface at `/admin` route
- Default Filament theming (customization in later phases)
- Form validation via Filament's built-in validation rules

### Database Schema
- **Categories**: id, name, description, parent_id (self-referential for hierarchy), timestamps
- **Items**: id, name, sku (unique), category_id, description (text), unit, price, timestamps
- **Users**: id, username, email, password_hash, role, timestamps
- **JWT Tokens**: Use Sanctum's default token table

### Authentication Flow
- Login endpoint: POST `/api/auth/login` returns JWT token
- Token validity: 24 hours
- Logout: Client-side token deletion
- Protected routes: Middleware validates token via Sanctum

### Validation Rules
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

</decisions>

<specifics>
## Specific Ideas

- Follow Laravel conventions for directory structure and naming
- Use Filament's relationship management for category hierarchy
- Implement eager loading by default to prevent N+1 queries
- Use Laravel's Form Request classes for validation

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- None yet — this is the foundation phase

### Established Patterns
- Will establish Laravel + Filament patterns for downstream phases

### Integration Points
- API routes will be consumed by public catalog (Phase 2)
- Image handling will extend Item model (Phase 2)
- Database schema must support import/export (Phase 3)

</code_context>

<deferred>
## Deferred Ideas

- Admin dashboard widgets/analytics — Phase 4
- Advanced user roles (super admin vs catalog manager) — v2
- API rate limiting — Phase 4

</deferred>

---

*Phase: 01-foundation*
*Context gathered: 2026-03-03*
