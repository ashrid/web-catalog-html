# Project Roadmap: University Procurement Catalog

**Project:** University Procurement Catalog (PHP/JavaScript Conversion)
**Core Value:** University staff can efficiently browse, search, and manage procurement items through an intuitive web interface with powerful admin tools for catalog maintenance.
**Created:** 2026-03-03
**Depth:** Quick

---

## Phases

- [ ] **Phase 1: Foundation** - Database, authentication, and core item/category management
- [ ] **Phase 2: Public Catalog** - Search, pagination, image display, and responsive UI
- [ ] **Phase 3: Bulk Operations** - CSV import/export with validation and error handling
- [ ] **Phase 4: Polish** - Security hardening, performance optimization, and edge cases

---

## Phase Details

### Phase 1: Foundation

**Goal:** Core backend infrastructure and admin CRUD operations functional

**Depends on:** Nothing (first phase)

**Requirements:** AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, CATEGORY-01, CATEGORY-02, CATEGORY-03, CATEGORY-04, CATEGORY-05, ITEM-01, ITEM-02, ITEM-03, ITEM-08, UI-03, UI-04, UI-06, SECURITY-01, SECURITY-03, SECURITY-05

**Success Criteria** (what must be TRUE):
1. Admin can log in with username/password and receive JWT token
2. Admin can create, edit, delete categories with hierarchical display
3. Admin can create, edit, delete items with name, SKU, category, description, unit, and price
4. SKU uniqueness is enforced at database level
5. All form inputs show validation feedback
6. Success/error messages display after all CRUD operations
7. All database queries use prepared statements

**Plans:** TBD

---

### Phase 2: Public Catalog

**Goal:** Public-facing catalog with search, pagination, images, and responsive design

**Depends on:** Phase 1

**Requirements:** ITEM-04, ITEM-05, ITEM-06, ITEM-07, SEARCH-01, SEARCH-02, SEARCH-03, SEARCH-04, SEARCH-05, PAGINATION-01, PAGINATION-02, PAGINATION-03, PAGINATION-04, IMAGE-01, IMAGE-03, IMAGE-04, IMAGE-05, IMAGE-06, IMAGE-07, IMAGE-08, UI-01, UI-02, UI-05, SECURITY-02, SECURITY-04

**Success Criteria** (what must be TRUE):
1. Public users can view paginated list of items (50 per page) with grid/table toggle
2. Users can search items by name (case-insensitive partial match) and SKU
3. Users can filter items by category with results displaying within 500ms
4. Users can view single item details with HTML description rendering
5. Images display in gallery on item detail page and open in lightbox when clicked
6. Images are validated (JPG/PNG/WebP only, max 10MB) and resized to thumbnail/display sizes
7. Admin can upload single images to items and delete individual images
8. Image uploads are stored outside web root with PHP proxy serving
9. HTML descriptions are sanitized to allow only safe tags
10. Interface is responsive on mobile and desktop devices

**Plans:** TBD

---

### Phase 3: Bulk Operations

**Goal:** CSV/Excel import and export for mass item management

**Depends on:** Phase 2

**Requirements:** IMAGE-02, IMPORT-01, IMPORT-02, IMPORT-03, IMPORT-04, IMPORT-05, IMPORT-06, IMPORT-07

**Success Criteria** (what must be TRUE):
1. Admin can upload multiple images via bulk upload interface
2. Admin can import items from CSV file with validation of required fields
3. Import reports errors with specific row numbers for correction
4. Import handles 15,000+ rows without memory exhaustion
5. Admin can export all items to CSV format with all fields
6. Admin can export all items to Excel format with all fields
7. Export includes all item fields and image references

**Plans:** TBD

---

### Phase 4: Polish

**Goal:** Security hardening, performance optimization, and production readiness

**Depends on:** Phase 3

**Requirements:** (None remaining - this phase addresses cross-cutting concerns and edge cases)

**Success Criteria** (what must be TRUE):
1. All user inputs are sanitized before storage
2. File uploads are reprocessed to strip malicious content
3. Token invalidation works correctly on logout
4. Page loads complete in under 2 seconds
5. Search results return in under 500ms for 15,000+ items
6. Application passes security review (no injection vulnerabilities)
7. Application deploys successfully to shared hosting environment

**Plans:** TBD

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/0 | Not started | - |
| 2. Public Catalog | 0/0 | Not started | - |
| 3. Bulk Operations | 0/0 | Not started | - |
| 4. Polish | 0/0 | Not started | - |

---

## Coverage Validation

**v1 Requirements:** 48 total

| Phase | Requirements | Count |
|-------|--------------|-------|
| Phase 1: Foundation | AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, CATEGORY-01, CATEGORY-02, CATEGORY-03, CATEGORY-04, CATEGORY-05, ITEM-01, ITEM-02, ITEM-03, ITEM-08, UI-03, UI-04, UI-06, SECURITY-01, SECURITY-03, SECURITY-05 | 20 |
| Phase 2: Public Catalog | ITEM-04, ITEM-05, ITEM-06, ITEM-07, SEARCH-01, SEARCH-02, SEARCH-03, SEARCH-04, SEARCH-05, PAGINATION-01, PAGINATION-02, PAGINATION-03, PAGINATION-04, IMAGE-01, IMAGE-03, IMAGE-04, IMAGE-05, IMAGE-06, IMAGE-07, IMAGE-08, UI-01, UI-02, UI-05, SECURITY-02, SECURITY-04 | 25 |
| Phase 3: Bulk Operations | IMAGE-02, IMPORT-01, IMPORT-02, IMPORT-03, IMPORT-04, IMPORT-05, IMPORT-06, IMPORT-07 | 8 |
| Phase 4: Polish | (Cross-cutting concerns) | 0 |
| **Total Mapped** | | **48** |

**Coverage:** 48/48 requirements mapped ✓

---

## Phase Dependencies

```
Phase 1: Foundation
    |
    v
Phase 2: Public Catalog
    |
    v
Phase 3: Bulk Operations
    |
    v
Phase 4: Polish
```

---

## Notes

- Phase 4 (Polish) has no dedicated requirements but addresses cross-cutting concerns from all previous phases
- Research recommends Laravel 11.x + Filament 3.x for implementation
- Critical pitfalls to avoid: N+1 queries, file upload security, CSV memory exhaustion, JWT state confusion, pagination OFFSET cliff
- Shared hosting validation should occur during Phase 1 to catch resource limit issues early

---
*Last updated: 2026-03-03*
