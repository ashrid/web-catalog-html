# Domain Pitfalls: PHP Catalog Systems

**Domain:** University Procurement Catalog (PHP/JavaScript Conversion)
**Researched:** 2026-03-03
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: N+1 Query Death Spiral in Catalog Listings

**What goes wrong:**
Catalog pages load item data, then for each item make additional queries to fetch categories, images, or related data. With 15,000+ items and pagination, this creates thousands of database queries per page load, causing timeouts and server crashes.

**Why it happens:**
- Using ORM lazy loading without realizing the query cost
- Fetching items in a loop without JOINs
- Not understanding how pagination interacts with related data

**Consequences:**
- Page load times exceed 30+ seconds
- MySQL connection pool exhaustion
- Server 500 errors under moderate load
- Database CPU pegged at 100%

**Prevention:**
- Use eager loading (JOINs) for all related data in catalog queries
- Implement query logging in development to catch N+1 patterns
- Use `EXPLAIN` on all catalog listing queries
- Set a hard limit: max 10 queries per page request

**Warning signs:**
- Query count increases linearly with items per page
- MySQL slow query log shows repeated similar queries
- Page loads get slower as catalog grows

**Phase to address:** Phase 1 (Database & Core Backend)

---

### Pitfall 2: File Upload Security Cascade Failure

**What goes wrong:**
Image uploads for catalog items become an attack vector. Attackers upload PHP shells disguised as images, leading to complete server compromise.

**Why it happens:**
- Trusting `$_FILES['type']` which browsers can forge
- Using `getimagesize()` alone (does not prevent embedded PHP code)
- Storing uploads in web-accessible directories
- Not renaming files (preserving .php extensions)

**Consequences:**
- Remote code execution
- Database compromise
- Complete server takeover
- Data exfiltration

**Prevention:**
- Use `finfo_file()` for MIME detection, never trust client
- Store uploads outside web root, serve via PHP proxy
- Rename all files to random names (SHA256 hash), strip extensions
- Use GD/Imagick to reprocess images (destroys embedded code)
- Upload directory: no execute permissions, .htaccess to deny PHP

**Warning signs:**
- Files with double extensions (shell.php.jpg)
- Uploads containing `<?php` strings
- Unexpected files in upload directories

**Phase to address:** Phase 2 (Image Upload System)

---

### Pitfall 3: CSV Import Memory Exhaustion

**What goes wrong:**
Bulk import of 15,000+ items via CSV causes PHP memory limit exhaustion or script timeout. The naive approach loads the entire file into memory.

**Why it happens:**
- Using `file_get_contents()` or `file()` on large CSVs
- Processing one row = one database INSERT (too slow)
- No transaction batching
- PHP default memory limit (128M) insufficient

**Consequences:**
- Import fails mid-process with "memory exhausted" error
- Partial data imports leaving database in inconsistent state
- Users cannot bulk import large catalogs
- Manual workarounds required

**Prevention:**
- Use `fgetcsv()` with generators for streaming reads
- Batch INSERTs (1000-5000 rows per transaction)
- Use `set_time_limit(0)` for CLI imports
- Process in background queue for large files
- Validate file size before processing (>50MB = queue it)

**Warning signs:**
- Memory usage grows linearly with file size
- Script timeouts on files > 10MB
- Import works locally but fails on shared hosting

**Phase to address:** Phase 3 (Bulk Import/Export)

---

### Pitfall 4: JWT Authentication State Confusion

**What goes wrong:**
JWT implementation creates security holes through algorithm confusion, weak secrets, or treating JWTs like sessions.

**Why it happens:**
- Accepting `alg: none` in JWT header
- Using weak secrets that can be brute-forced
- Storing sensitive data in JWT payload (it's only Base64)
- No token revocation mechanism for admin logout

**Consequences:**
- Authentication bypass
- Privilege escalation
- Admin impersonation
- Cannot force logout compromised accounts

**Prevention:**
- Explicitly whitelist allowed algorithms (HS256 only)
- Use cryptographically strong secrets (256+ bits)
- Store only user ID in payload, fetch permissions from DB
- Implement refresh token rotation
- Short expiry (15-30 min) with refresh tokens

**Warning signs:**
- JWTs never expire
- Payload contains passwords or roles
- No distinction between access and refresh tokens

**Phase to address:** Phase 1 (Authentication System)

---

### Pitfall 5: Pagination OFFSET Performance Cliff

**What goes wrong:**
Catalog pagination using `LIMIT offset, count` becomes unusably slow as users navigate to later pages. Page 1000+ takes 10+ seconds.

**Why it happens:**
- MySQL must scan and discard `offset` rows before returning results
- No index on sort column
- Using `SQL_CALC_FOUND_ROWS` (20x slower than separate COUNT)

**Consequences:**
- Deep pagination unusable
- Database CPU spikes on page navigation
- Users cannot browse full catalog
- Search results limited to first pages

**Prevention:**
- Use cursor-based pagination (WHERE id > last_id)
- Separate COUNT query, cache result for 60 seconds
- Add composite indexes on (sort_column, id)
- Limit max page depth (show "refine search" after page 100)

**Warning signs:**
- Query time increases with page number
- EXPLAIN shows "using filesort" or scanning many rows
- Page 1 = 50ms, Page 100 = 5 seconds

**Phase to address:** Phase 1 (Catalog Views & Pagination)

---

### Pitfall 6: Shared Hosting Resource Limits

**What goes wrong:**
Application works on local development but fails on shared hosting due to resource constraints and configuration differences.

**Why it happens:**
- Exceeding `max_execution_time` (30s default)
- Hitting `memory_limit` (128M default)
- File upload limits (`upload_max_filesize` = 2M)
- No SSH access for debugging
- Different PHP versions or missing extensions

**Consequences:**
- Features work locally but fail in production
- Cannot upload product images
- Bulk imports fail
- Difficult to debug without error logs

**Prevention:**
- Design for lowest common denominator (PHP 8.1+)
- Test on actual hosting environment early
- Implement chunked uploads for large files
- Use client-side processing where possible
- Have VPS fallback plan

**Warning signs:**
- "Maximum execution time exceeded" errors
- White screens with no error message
- File uploads silently fail

**Phase to address:** Phase 0 (Setup & Architecture)

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Skip input validation | Faster development | Security vulnerabilities, data corruption | Never |
| Store images as BLOBs | Simple schema | Database bloat, backup issues, slow queries | Never |
| Use `SELECT *` | Less typing | Memory waste, breaking changes when schema changes | Never |
| Skip database indexes | Faster writes | Query slowdown as data grows | Only for < 1000 rows |
| Client-side pagination | Simple backend | Memory issues, slow initial load | Only for < 500 items |
| Direct SQL in controllers | Quick feature | Unmaintainable, untestable, injection risk | Never |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| MySQL | Using MyISAM for concurrent writes | Use InnoDB with proper transaction handling |
| Excel Export | Loading all data into memory | Stream write with PHPExcel/Spout |
| Image Processing | Using GD for large images | Use Imagick with memory limits, or queue |
| Search | `LIKE '%term%'` queries | Use FULLTEXT index or dedicated search (Meilisearch) |
| Session Storage | File sessions on shared hosting | Use database sessions |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| No query caching | Same queries repeated | Implement Redis/Memcached query cache | > 100 concurrent users |
| Synchronous image processing | Upload timeout | Queue image processing, return immediately | > 5MB images |
| Unindexed foreign keys | Slow category filtering | Index all FK columns, query with EXPLAIN | > 10,000 items |
| Count(*) on large tables | Slow pagination | Cache counts, use approximate counts | > 100,000 items |
| Session in database per request | DB connection exhaustion | Use Redis for sessions | > 50 concurrent users |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| SQL injection via search | Database compromise | Use PDO prepared statements exclusively |
| XSS in item descriptions | Session hijacking | Output encode with `htmlspecialchars()` |
| CSRF on delete operations | Unauthorized deletions | Implement CSRF tokens on all state-changing ops |
| IDOR (Insecure Direct Object Reference) | Access others' data | Validate user owns resource before operations |
| Exposed .env file | Credential theft | Block web access to config files, use .htaccess |
| Weak admin passwords | Admin account takeover | Enforce strong passwords, implement rate limiting |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| No upload progress | Users think upload failed | Implement progress bar with XMLHttpRequest |
| No validation feedback | Confusion about errors | Inline validation with clear error messages |
| Bulk import with no preview | Bad data imported | Show preview of first 10 rows before import |
| No search debounce | Server overload, slow UI | 300ms debounce on search input |
| Lost form data on error | User frustration | Preserve form state, highlight errors |
| No bulk operations | Tedious single-item edits | Implement multi-select with bulk actions |

## "Looks Done But Isn't" Checklist

- [ ] **File Upload:** Often missing virus scanning, file type verification beyond extension, and size limits enforced server-side
- [ ] **Search:** Often missing result highlighting, empty state handling, and search analytics
- [ ] **Pagination:** Often missing proper URL state (back button broken), and deep link support
- [ ] **CSV Export:** Often missing proper encoding (UTF-8 BOM), large dataset streaming, and column selection
- [ ] **Image Gallery:** Often missing lazy loading, touch gestures on mobile, and keyboard navigation
- [ ] **Admin Panel:** Often missing audit logs, role-based access control, and activity monitoring

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| N+1 queries discovered | LOW | Add eager loading, deploy hotfix |
| Upload vulnerability exploited | HIGH | Audit all uploads, reprocess images, rotate secrets, notify users |
| Database corruption from import | MEDIUM | Restore from backup, re-run import with fixes |
| JWT secret compromised | MEDIUM | Rotate secret, force all users re-login, review logs |
| Pagination performance | LOW | Add indexes, switch to cursor pagination |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| N+1 Query Death Spiral | Phase 1 | Query counter in dev, < 10 queries/page |
| File Upload Security | Phase 2 | Security audit, penetration test |
| CSV Memory Exhaustion | Phase 3 | Test with 50MB+ files, monitor memory |
| JWT State Confusion | Phase 1 | Security review, algorithm whitelist test |
| Pagination OFFSET Cliff | Phase 1 | Load test page 100+, < 500ms response |
| Shared Hosting Limits | Phase 0 | Deploy to target hosting, verify all features |

## Sources

- PHP CSV Processing Best Practices: https://zhidao.baidu.com/question/1317079547156551899.html
- PHP File Upload Security: https://m.php.cn/faq/2004330.html
- JWT Security Vulnerabilities: https://www.freebuf.com/news/423415.html
- MySQL Pagination Optimization: https://zhidao.baidu.com/question/1638168991108516420.html
- PHP Performance with Large Datasets: https://m.blog.csdn.net/kfashfasf/article/details/153821546
- Shared Hosting Limitations: https://m.blog.csdn.net/weixin_27012835/article/details/114355327
- PHP E-commerce Pitfalls: https://m.blog.csdn.net/2501_93348384/article/details/151430041

---
*Pitfalls research for: University Procurement Catalog System*
*Researched: 2026-03-03*
