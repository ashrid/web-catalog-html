# Requirements: University Procurement Catalog (PHP/JavaScript)

**Defined:** 2026-03-03
**Core Value:** University staff can efficiently browse, search, and manage procurement items through an intuitive web interface with powerful admin tools for catalog maintenance.

## v1 Requirements

### Authentication

- [ ] **AUTH-01**: Admin can log in with username and password
- [ ] **AUTH-02**: Admin receives JWT token valid for 24 hours
- [ ] **AUTH-03**: Token is validated on all protected API endpoints
- [ ] **AUTH-04**: Admin can log out (token invalidated client-side)
- [ ] **AUTH-05**: Passwords are hashed with bcrypt (cost factor 12+)

### Categories

- [ ] **CATEGORY-01**: Admin can create categories with name and description
- [ ] **CATEGORY-02**: Admin can edit existing categories
- [ ] **CATEGORY-03**: Admin can delete categories (with confirmation)
- [ ] **CATEGORY-04**: Categories are displayed in hierarchical tree structure
- [ ] **CATEGORY-05**: Public users can view all categories

### Items

- [ ] **ITEM-01**: Admin can create items with name, SKU, category, description, unit, and price
- [ ] **ITEM-02**: Admin can edit existing items
- [ ] **ITEM-03**: Admin can delete items (with confirmation)
- [ ] **ITEM-04**: Item descriptions support HTML formatting (WYSIWYG editor)
- [ ] **ITEM-05**: Public users can view paginated list of items
- [ ] **ITEM-06**: Public users can view single item details
- [ ] **ITEM-07**: Items display associated category
- [ ] **ITEM-08**: SKU is unique across all items

### Search & Filter

- [ ] **SEARCH-01**: Public users can search items by name (case-insensitive, partial match)
- [ ] **SEARCH-02**: Public users can search items by SKU
- [ ] **SEARCH-03**: Public users can filter items by category
- [ ] **SEARCH-04**: Search results display within 500ms for 15,000+ items
- [ ] **SEARCH-05**: Empty search state shows helpful message

### Pagination

- [ ] **PAGINATION-01**: Items display 50 per page by default
- [ ] **PAGINATION-02**: Users can navigate between pages
- [ ] **PAGINATION-03**: Pagination works with search and filter combinations
- [ ] **PAGINATION-04**: Page state is preserved in URL

### Images

- [ ] **IMAGE-01**: Admin can upload single image to item
- [ ] **IMAGE-02**: Admin can upload multiple images via bulk upload
- [ ] **IMAGE-03**: Images are validated (JPG, PNG, WebP only, max 10MB)
- [ ] **IMAGE-04**: Images are resized to thumbnail (150x150) and display (800x600) sizes
- [ ] **IMAGE-05**: Images display in gallery on item detail page
- [ ] **IMAGE-06**: Images open in lightbox when clicked
- [ ] **IMAGE-07**: Admin can delete individual images
- [ ] **IMAGE-08**: Image uploads are stored outside web root with PHP proxy

### Import/Export

- [ ] **IMPORT-01**: Admin can import items from CSV file
- [ ] **IMPORT-02**: Import validates required fields (name, SKU, category)
- [ ] **IMPORT-03**: Import reports errors with row numbers
- [ ] **IMPORT-04**: Import handles 15,000+ rows without memory exhaustion
- [ ] **IMPORT-05**: Admin can export all items to CSV
- [ ] **IMPORT-06**: Admin can export all items to Excel
- [ ] **IMPORT-07**: Export includes all item fields and image references

### UI/UX

- [ ] **UI-01**: Public catalog has responsive design (mobile + desktop)
- [ ] **UI-02**: Public catalog supports grid and table view toggle
- [ ] **UI-03**: Admin panel has clean, organized interface
- [ ] **UI-04**: All forms have validation feedback
- [ ] **UI-05**: Loading states are indicated during async operations
- [ ] **UI-06**: Success/error messages are displayed after actions

### Security

- [ ] **SECURITY-01**: All user inputs are sanitized before storage
- [ ] **SECURITY-02**: HTML descriptions are sanitized (allow safe tags only)
- [ ] **SECURITY-03**: API endpoints require authentication where appropriate
- [ ] **SECURITY-04**: File uploads are reprocessed to strip malicious content
- [ ] **SECURITY-05**: Database queries use prepared statements

## v2 Requirements

### Search Enhancements

- **SEARCH-V2-01**: Fuzzy search with typo tolerance
- **SEARCH-V2-02**: Auto-complete suggestions
- **SEARCH-V2-03**: Saved searches for logged-in users

### User Features

- **USER-V2-01**: Recently viewed items tracking
- **USER-V2-02**: Item comparison view (side-by-side)
- **USER-V2-03**: Quick add to cart functionality

### Admin Enhancements

- **ADMIN-V2-01**: Usage analytics dashboard
- **ADMIN-V2-02**: Bulk category reassignment
- **ADMIN-V2-03**: Image optimization reports

## Out of Scope

| Feature | Reason |
|---------|--------|
| Real-time inventory tracking | Requires ERP integration, data sync complexity |
| AI recommendations | Adds complexity, benefits unproven for B2B |
| Approval workflows | High complexity, defer until compliance need confirmed |
| Budget integration | Requires ERP connectivity, brittle integrations |
| PunchOut catalogs | cXML/OCI protocol complexity, v2+ consideration |
| Multi-language support | English sufficient for university context |
| Video uploads | Storage costs, most items don't need video |
| Supplier self-service portal | Data quality concerns, admin-managed for v1 |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| AUTH-05 | Phase 1 | Pending |
| CATEGORY-01 | Phase 1 | Pending |
| CATEGORY-02 | Phase 1 | Pending |
| CATEGORY-03 | Phase 1 | Pending |
| CATEGORY-04 | Phase 1 | Pending |
| CATEGORY-05 | Phase 1 | Pending |
| ITEM-01 | Phase 1 | Pending |
| ITEM-02 | Phase 1 | Pending |
| ITEM-03 | Phase 1 | Pending |
| ITEM-04 | Phase 2 | Pending |
| ITEM-05 | Phase 2 | Pending |
| ITEM-06 | Phase 2 | Pending |
| ITEM-07 | Phase 2 | Pending |
| ITEM-08 | Phase 1 | Pending |
| SEARCH-01 | Phase 2 | Pending |
| SEARCH-02 | Phase 2 | Pending |
| SEARCH-03 | Phase 2 | Pending |
| SEARCH-04 | Phase 2 | Pending |
| SEARCH-05 | Phase 2 | Pending |
| PAGINATION-01 | Phase 2 | Pending |
| PAGINATION-02 | Phase 2 | Pending |
| PAGINATION-03 | Phase 2 | Pending |
| PAGINATION-04 | Phase 2 | Pending |
| IMAGE-01 | Phase 2 | Pending |
| IMAGE-02 | Phase 3 | Pending |
| IMAGE-03 | Phase 2 | Pending |
| IMAGE-04 | Phase 2 | Pending |
| IMAGE-05 | Phase 2 | Pending |
| IMAGE-06 | Phase 2 | Pending |
| IMAGE-07 | Phase 2 | Pending |
| IMAGE-08 | Phase 2 | Pending |
| IMPORT-01 | Phase 3 | Pending |
| IMPORT-02 | Phase 3 | Pending |
| IMPORT-03 | Phase 3 | Pending |
| IMPORT-04 | Phase 3 | Pending |
| IMPORT-05 | Phase 3 | Pending |
| IMPORT-06 | Phase 3 | Pending |
| IMPORT-07 | Phase 3 | Pending |
| UI-01 | Phase 2 | Pending |
| UI-02 | Phase 2 | Pending |
| UI-03 | Phase 1 | Pending |
| UI-04 | Phase 1 | Pending |
| UI-05 | Phase 2 | Pending |
| UI-06 | Phase 1 | Pending |
| SECURITY-01 | Phase 1 | Pending |
| SECURITY-02 | Phase 2 | Pending |
| SECURITY-03 | Phase 1 | Pending |
| SECURITY-04 | Phase 2 | Pending |
| SECURITY-05 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 48 total
- Mapped to phases: 48
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-03*
*Last updated: 2026-03-03 after initial definition*
