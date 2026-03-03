# Feature Research: University Procurement Catalog

**Domain:** University/Enterprise Procurement Catalog System
**Researched:** 2026-03-03
**Confidence:** HIGH (based on industry research, competitor analysis, and procurement software best practices)

---

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Item Catalog Management** | Core purpose of the system; users need to browse available items | MEDIUM | CRUD operations, categories, SKUs, pricing, descriptions. Requires image handling and variant support. |
| **Search & Filtering** | Finding items in large catalogs (15,000+ items) is essential | MEDIUM | Full-text search, faceted filters (category, price, supplier), sorting. Performance critical. |
| **Category Hierarchy** | Organizing items into logical groups for browsing | LOW | Tree structure, parent/child relationships, category metadata. |
| **User Authentication** | Secure access control for admin vs public users | LOW | JWT or session-based auth, role-based access control (RBAC). |
| **Pagination** | Large catalogs cannot load all items at once | LOW | Server-side pagination, cursor or offset-based. Essential for performance. |
| **Image Display** | Visual identification of items is non-negotiable | LOW | Gallery view, lightbox, thumbnail generation, lazy loading. |
| **Bulk Import/Export** | Managing large catalogs requires batch operations | MEDIUM | CSV/Excel import with validation, error reporting, export to standard formats. |
| **Responsive UI** | Users access from desktop and mobile devices | LOW | Mobile-friendly grid/table views, touch-friendly controls. |
| **Basic Admin Dashboard** | Managing the catalog requires an administrative interface | MEDIUM | Item/category CRUD, user management, system settings. |

#### Table Stakes Justification

These features represent the minimum viable procurement catalog. Without them:
- Users cannot find items (search, categories)
- Admins cannot maintain the catalog (CRUD, bulk import)
- The system is unusable at scale (pagination)
- Security is compromised (authentication)

**Sources:** Industry standard for eProcurement platforms [1][4][12]; UC Davis Aggie Enterprise case study [3]; JAGGAER higher ed solutions [1].

---

### Differentiators (Competitive Advantage)

Features that set the product apart. Not required, but valuable.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Smart Search (Fuzzy/Auto-complete)** | Reduces time-to-find; handles typos and partial matches | MEDIUM | Elasticsearch or similar, typo tolerance, synonyms, search analytics. |
| **Advanced Filtering (Multi-facet)** | Power users can narrow results precisely | MEDIUM | Combined filters, price ranges, availability, supplier filters. |
| **Saved Searches / Lists** | Users can bookmark frequently needed items | LOW | Persistent filters, personal item lists, quick reorder. |
| **Comparison View** | Side-by-side item comparison for decision making | LOW | Select multiple items, compare attributes, pricing. |
| **Recently Viewed** | Quick return to previously browsed items | LOW | Session or user-based history, privacy considerations. |
| **Quick Add / Cart** | Streamlined requisitioning workflow | MEDIUM | Cart functionality, quantity selection, quick order by SKU. |
| **Supplier Information Pages** | Transparency about vendors and their catalogs | LOW | Supplier profiles, contact info, catalog scope. |
| **Usage Analytics (Admin)** | Insights into catalog performance | MEDIUM | Popular items, search terms, dead stock identification. |
| **Approval Workflows** | Route requisitions through proper channels | HIGH | Configurable rules, multi-level approval, notifications, delegation. |
| **Budget Integration** | Show budget availability during requisition | HIGH | ERP integration, real-time budget checks, encumbrance. |
| **PunchOut Catalogs** | Connect to external supplier catalogs (Amazon, etc.) | HIGH | cXML/OCI protocols, session management, cart transfer. |
| **Contract Pricing Display** | Show negotiated pricing vs standard pricing | MEDIUM | Contract management, price tier display, savings calculation. |
| **Substitute Recommendations** | Suggest alternatives when items unavailable | MEDIUM | Attribute matching, cross-reference database, AI recommendations. |
| **Barcode/QR Scanning** | Mobile stock check and reordering | MEDIUM | Camera integration, barcode lookup, inventory sync. |
| **Custom Fields/Attributes** | Flexible schema for different item types | MEDIUM | Dynamic fields, attribute templates, filtering on custom fields. |

#### Differentiator Strategy

Focus on **search excellence** and **workflow efficiency** as primary differentiators for a university context:

1. **Smart Search + Saved Lists** — Differentiate on findability
2. **Quick Add + Comparison** — Differentiate on purchasing efficiency
3. **Approval Workflows** — Differentiate on compliance (if requisitioning included)

**Avoid competing on:** PunchOut catalogs (requires heavy integration), Budget integration (requires ERP connectivity), Advanced analytics (niche need for basic catalog).

**Sources:** Procurement trends 2025/2026 [8][18][21]; eProcurement platform features [28]; Amazon Business enterprise features [9].

---

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem good but create problems.

| Anti-Feature | Why Requested | Why Problematic | Alternative |
|--------------|---------------|-----------------|-------------|
| **Real-time Inventory Tracking** | "We need to know stock levels" | Requires integration with warehouse/ERP systems; data sync issues create mistrust; adds significant complexity | Show "In Stock / Low Stock / Out of Stock" status only; integrate with procurement system for actual availability |
| **Advanced AI Recommendations** | "AI will help users find items" | Requires clean, structured data (rare); recommendations often irrelevant; adds "verification tax" where users must check AI suggestions | Simple "Frequently Bought Together" or "Related Items" based on purchase history; manual curation of substitutes |
| **Complex Approval Matrix Builder** | "We need flexible approval rules" | Over-engineering for most universities; creates bottlenecks; users bypass complex workflows; high maintenance | Simple threshold-based approvals (e.g., >$1000 needs manager); manual escalation path |
| **Multi-language Support** | "We have international users" | Significant translation burden; catalog content rarely translated; adds UI complexity | English only for v1; consider if actual user demand exists |
| **Advanced Spend Analytics Dashboard** | "We want procurement insights" | Requires clean historical data; overlaps with ERP reporting; complex to build well | Export data for analysis in Excel/BI tools; focus on operational metrics (popular items, search terms) |
| **Supplier Self-Service Portal** | "Suppliers should maintain their own catalogs" | Data quality issues; inconsistent formatting; requires supplier onboarding/training | Admin-managed catalog with supplier submission forms; manual review process |
| **Chat/Real-time Support** | "Users need help finding items" | High operational burden; most questions are "where is X" which search should solve | Comprehensive search + clear categorization; help documentation; contact form for catalog issues |
| **Social Features (Reviews, Ratings)** | "Amazon has reviews" | Low engagement in B2B procurement; gaming/abuse concerns; adds moderation burden | Internal notes field for buyer comments; supplier performance tracking separate from catalog |
| **Video Uploads** | "Rich media helps decisions" | Storage costs; processing complexity; most items don't need video | High-quality images (multiple angles); PDF datasheets for technical items |
| **Custom Themes/Branding** | "Each department wants their look" | Maintenance nightmare; inconsistent UX; CSS complexity | Single clean, neutral design; department filtering/organization instead |

#### Anti-Feature Rationale

These anti-features represent common traps in procurement software:

1. **Integration Traps** — Features requiring ERP/integration often fail due to data quality issues
2. **Over-Automation** — AI and complex workflows add opacity and maintenance burden
3. **Consumer Patterns in B2B** — Social features and reviews don't translate well to institutional procurement
4. **Scope Creep Magnets** — Analytics, multi-language, and portals expand scope without proportional value

**Sources:** Anti-patterns research [see PITFALLS.md]; procurement software failure analysis [1][7][10]; "mile wide, inch deep" problem [8].

---

## Feature Dependencies

```
[Item Catalog Management]
    ├──requires──> [Category Hierarchy]
    ├──requires──> [Image Display]
    ├──requires──> [Pagination]
    └──enhances──> [Bulk Import/Export]

[Search & Filtering]
    ├──requires──> [Item Catalog Management]
    ├──enhances──> [Category Hierarchy]
    └──requires──> [Pagination] (for result sets)

[Smart Search]
    ├──requires──> [Search & Filtering]
    └──requires──> [Clean Data] (anti-dependency: poor data = poor search)

[Approval Workflows]
    ├──requires──> [User Authentication]
    ├──requires──> [Quick Add / Cart] (what gets approved)
    └──conflicts──> [Complex Approval Matrix] (keep it simple)

[Budget Integration]
    ├──requires──> [Approval Workflows]
    └──requires──> [ERP Integration] (high complexity)

[PunchOut Catalogs]
    ├──requires──> [User Authentication]
    ├──requires──> [Quick Add / Cart]
    └──conflicts──> [Simple Architecture] (adds significant complexity)

[Usage Analytics]
    ├──requires──> [Search & Filtering] (search term tracking)
    └──requires──> [Quick Add / Cart] (conversion tracking)

[Saved Searches]
    ├──requires──> [Search & Filtering]
    └──requires──> [User Authentication]
```

### Dependency Notes

- **Search requires Pagination:** Large result sets must be paginated for performance
- **Smart Search requires Clean Data:** Poor catalog data produces poor search results
- **Approval Workflows require Cart:** Cannot approve without something to approve
- **Budget Integration requires ERP:** Cannot show budget without financial system connection
- **PunchOut conflicts with Simplicity:** Adds protocol complexity (cXML/OCI), session management

---

## MVP Definition

### Launch With (v1)

Minimum viable product — what is needed to validate the concept.

| Priority | Feature | Why Essential |
|----------|---------|---------------|
| P1 | Item Catalog Management | Core purpose; without items, no catalog |
| P1 | Category Hierarchy | Essential for organization and browseability |
| P1 | Search & Filtering | Finding items is the primary user task |
| P1 | Pagination | Required for performance at scale (15,000+ items) |
| P1 | Image Display | Visual identification is non-negotiable |
| P1 | User Authentication | Secure admin access for catalog management |
| P1 | Basic Admin Dashboard | Manage items, categories, users |
| P1 | Bulk Import/Export | Essential for initial catalog population and maintenance |
| P1 | Responsive UI | Users access from multiple device types |
| P2 | Saved Searches / Lists | Significant UX improvement with low complexity |
| P2 | Recently Viewed | Low complexity, improves navigation efficiency |
| P2 | Comparison View | Helps users make purchasing decisions |

### Add After Validation (v1.x)

Features to add once core is working and validated with users.

| Feature | Trigger for Adding |
|---------|-------------------|
| Smart Search (fuzzy/auto-complete) | Users report difficulty finding items; search logs show typos |
| Advanced Filtering | Users need more precise filtering than basic categories |
| Quick Add / Cart | Users need to create requisitions from the catalog |
| Approval Workflows | Compliance requirements emerge; need for purchase control |
| Supplier Information Pages | Multiple suppliers need differentiation |
| Usage Analytics | Admins need insights into catalog performance |
| Contract Pricing Display | Negotiated pricing agreements in place |

### Future Consideration (v2+)

Features to defer until product-market fit is established.

| Feature | Why Defer |
|---------|-----------|
| PunchOut Catalogs | Requires significant integration complexity; validate basic catalog first |
| Budget Integration | Requires ERP connectivity; complex and brittle |
| Barcode/QR Scanning | Mobile use case not validated; adds hardware dependencies |
| Substitute Recommendations | Requires AI/ML infrastructure; data quality must be excellent first |
| Custom Fields/Attributes | Schema flexibility adds complexity; standard fields likely sufficient |
| Advanced Analytics Dashboard | Export to Excel sufficient initially; build if demand proven |

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Item Catalog Management | HIGH | MEDIUM | P1 |
| Search & Filtering | HIGH | MEDIUM | P1 |
| Category Hierarchy | HIGH | LOW | P1 |
| Pagination | HIGH | LOW | P1 |
| Image Display | HIGH | LOW | P1 |
| User Authentication | HIGH | LOW | P1 |
| Bulk Import/Export | HIGH | MEDIUM | P1 |
| Responsive UI | MEDIUM | LOW | P1 |
| Basic Admin Dashboard | HIGH | MEDIUM | P1 |
| Saved Searches | MEDIUM | LOW | P2 |
| Recently Viewed | LOW | LOW | P2 |
| Comparison View | MEDIUM | LOW | P2 |
| Smart Search | HIGH | MEDIUM | P2 |
| Advanced Filtering | MEDIUM | MEDIUM | P2 |
| Quick Add / Cart | HIGH | MEDIUM | P2 |
| Approval Workflows | HIGH | HIGH | P2/P3 |
| Supplier Information | MEDIUM | LOW | P2 |
| Usage Analytics | MEDIUM | MEDIUM | P2 |
| Contract Pricing | MEDIUM | MEDIUM | P3 |
| PunchOut Catalogs | HIGH | HIGH | P3 |
| Budget Integration | HIGH | HIGH | P3 |
| Barcode/QR Scanning | LOW | MEDIUM | P3 |
| Substitute Recommendations | MEDIUM | HIGH | P3 |

**Priority Key:**
- P1: Must have for launch
- P2: Should have, add when core is stable
- P3: Nice to have, future consideration

---

## Competitor Feature Analysis

| Feature | Amazon Business | JAGGAER (Higher Ed) | Coupa | Our Approach |
|---------|-----------------|---------------------|-------|--------------|
| Catalog Management | Advanced | Advanced | Advanced | Focus on simplicity and speed |
| Search | AI-powered, faceted | Advanced | Advanced | Smart search without AI complexity |
| PunchOut | Extensive | Extensive | Extensive | Defer to v2+ |
| Approval Workflows | Basic | Advanced | Advanced | Simple threshold-based |
| Budget Integration | Yes | Yes | Yes | Defer to v2+ |
| Analytics | Advanced | Advanced | Advanced | Basic operational metrics only |
| Mobile App | Yes | Yes | Yes | Responsive web only |
| Supplier Portal | Yes | Yes | Yes | Admin-managed only |

**Strategic Positioning:**
- **Not competing with:** Full P2P (Procure-to-Pay) suites like Coupa/JAGGAER
- **Differentiating on:** Simplicity, speed, ease of maintenance
- **Target user:** Small-to-medium university procurement teams who need a catalog, not a full ERP

---

## Implementation Complexity Notes

### Low Complexity (1-2 weeks)
- Category Hierarchy (tree structure)
- Pagination (offset/limit)
- Image Display (basic gallery)
- User Authentication (JWT)
- Responsive UI (CSS framework)
- Recently Viewed (localStorage or simple DB)
- Saved Searches (DB persistence)
- Comparison View (UI only)

### Medium Complexity (2-4 weeks)
- Item Catalog Management (full CRUD, validation)
- Search & Filtering (full-text search, faceted)
- Bulk Import/Export (CSV parsing, validation, error handling)
- Basic Admin Dashboard (UI components, data tables)
- Smart Search (fuzzy matching, synonyms)
- Advanced Filtering (combined filters)
- Quick Add / Cart (session management)
- Supplier Information (CRUD, profiles)
- Usage Analytics (aggregation queries)

### High Complexity (4+ weeks)
- Approval Workflows (state machines, notifications, delegation)
- PunchOut Catalogs (cXML/OCI protocol implementation)
- Budget Integration (ERP API, real-time checks)
- Substitute Recommendations (ML/AI infrastructure)
- Barcode/QR Scanning (camera integration, mobile app)
- Custom Fields (dynamic schema, flexible filtering)

---

## Sources

- [1] JAGGAER Higher Education Procurement Solutions — https://www.jaggaer.com/industries/higher-education/
- [3] UC Davis Aggie Enterprise — https://aggieenterprise.ucdavis.edu/purchases
- [4] Tradogram — Procurement in Education Sector — https://www.tradogram.com/industries/education
- [5] Zycus — Catalog Management — https://www.zycus.com/solutions/catalog-management.html
- [6] PunchOut Catalogs Guide — https://www.punchoutcatalogs.com/
- [7] Spend Analysis Best Practices — https://www.spendmatters.com/
- [8] Procurement Trends 2025 — https://www.proqsmart.com/blog/procurement-trends-2025
- [9] Amazon Business — Enterprise Procurement — https://business.amazon.com/
- [10] Art of Procurement — Technology Complexity Kills Adoption — https://artofprocurement.com/blog/podcast-why-technology-complexity-kills-user-adoption
- [12] Best Procurement Software 2026 — https://www.selectsoftwarereviews.com/buying-guide/best-procurement-software
- [14] Procurement Reporting and Dashboards — https://www.procurify.com/blog/procurement-reporting-dashboards/
- [18] Procurement Trends 2026 — https://www.ivalua.com/blog/procurement-trends-2026
- [20] Higher Education Procurement Software — https://www.jaggaer.com/blog/higher-education-procurement-software/
- [21] Procurement Trends 2025 — https://www.zycus.com/blog/procurement-trends-2025.html
- [28] eProcurement Platform Features — https://www.berkeley.edu/
- [38] Top Features for eSourcing — https://www.proqsmart.com/blog/strategic-features-of-esourcing-tools-for-effective-procurement-management/

---

*Feature research for: University Procurement Catalog System*
*Researched: 2026-03-03*
*Confidence: HIGH*
