# University Procurement Catalog (PHP/JavaScript Conversion)

## What This Is

A full-featured web-based procurement catalog system for university operations, converted from Node.js/React to PHP and JavaScript. The system provides comprehensive item management, bulk import/export capabilities, image handling, and secure admin authentication.

## Core Value

University staff can efficiently browse, search, and manage procurement items through an intuitive web interface with powerful admin tools for catalog maintenance.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **Item Management**: Create, read, update, delete catalog items with categories
- [ ] **Category Management**: Organize items into hierarchical categories
- [ ] **Bulk Import**: CSV/Excel import with validation for mass item creation
- [ ] **Bulk Export**: Export items to CSV/Excel formats
- [ ] **Image Uploads**: Single and bulk image upload for items with processing
- [ ] **Authentication**: JWT-based admin authentication with secure login
- [ ] **Search & Filter**: Real-time search by name/SKU, category filtering
- [ ] **Pagination**: Server-side pagination for large catalogs (15,000+ items)
- [ ] **Catalog Views**: Grid and table view modes for items
- [ ] **Image Gallery**: Lightbox/image viewer for item photos
- [ ] **Responsive Design**: Mobile and desktop compatible interface
- [ ] **Admin Dashboard**: Secure admin panel for catalog management

### Out of Scope

- Real-time chat — Not core to catalog functionality
- Video uploads — Focus on product images only
- Multi-language support — English only for v1
- Advanced analytics — Basic usage only
- Payment processing — Catalog is browse-only, no transactions

## Context

This is a conversion project from an existing Node.js/React application to PHP/JavaScript. The original application uses:
- Frontend: React 19 + Vite + React Router
- Backend: Express + better-sqlite3
- Features: JWT auth, Multer uploads, Sharp image processing, ExcelJS

The conversion should preserve all existing functionality while migrating to:
- Backend: PHP (native or lightweight framework)
- Frontend: Vanilla JavaScript or minimal framework
- Database: MySQL or SQLite
- Same feature parity with original application

## Constraints

- **Tech Stack**: PHP backend, JavaScript frontend — no Node.js runtime in production
- **Database**: Must work with standard shared hosting (MySQL preferred)
- **PHP Version**: Compatible with PHP 8.1+
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)
- **File Uploads**: Max 10MB per file, support JPG/PNG/WebP
- **Performance**: Page load under 2s, search results under 500ms

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| PHP backend vs Node.js | Shared hosting compatibility, university IT standards | — Pending |
| Vanilla JS vs framework | Simpler deployment, less build complexity | — Pending |
| MySQL vs SQLite | Better concurrency, standard for PHP hosting | — Pending |

---
*Last updated: 2026-03-03 after initialization*
