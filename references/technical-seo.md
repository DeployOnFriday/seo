# Technical SEO Reference

## Crawlability & Indexation

### robots.txt
- Located at `yourdomain.com/robots.txt`
- Controls which pages Googlebot can crawl (NOT index — separate concept)
- Never block CSS/JS files — Google needs them to render pages
- Never block pages you want indexed
- Always include sitemap URL at bottom

```
User-agent: *
Disallow: /admin/
Disallow: /cart/
Disallow: /checkout/
Disallow: /search?
Disallow: /?sort=
Allow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

**Common robots.txt mistakes:**
- `Disallow: /` blocks entire site — catastrophic
- Blocking `/wp-admin/` but forgetting `/wp-login.php`
- Blocking faceted navigation URLs inconsistently
- Disallowing resources (CSS/JS) Google needs for rendering

### XML Sitemaps
Requirements for a valid sitemap:
- All URLs must return 200 status
- All URLs must be canonical (point to themselves)
- All URLs must NOT have `noindex` meta tag
- Max 50,000 URLs per sitemap file (use sitemap index for larger sites)
- Include `<lastmod>` for pages that change regularly

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yourdomain.com/page/</loc>
    <lastmod>2024-03-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

Submit to Google Search Console: Settings → Sitemaps → Add sitemap URL.

**What to exclude from sitemaps:**
- Paginated pages (page 2, page 3...) — only include page 1
- Filtered/faceted URLs
- Admin, login, cart, checkout pages
- noindex pages
- Redirected URLs (only final destination)

### Canonicalization
The canonical tag tells Google which URL is the "master" version when duplicates exist.

```html
<!-- Place in <head> of every indexable page — including self-referencing -->
<link rel="canonical" href="https://yourdomain.com/exact-preferred-url/" />
```

**When to use canonicals:**
- Same content accessible at multiple URLs (www vs non-www, HTTP vs HTTPS, trailing slash vs none)
- Product pages accessible from multiple categories
- Print-friendly versions
- UTM-tracked URLs that have identical content to the clean URL
- Syndicated content (point canonical to original source)

**Canonical pitfalls:**
- Canonical pointing to a redirect (must point to final URL)
- Canonical on a noindex page (contradictory signals)
- Canonical chain (A canonicals to B which canonicals to C)
- Wrong domain in canonical (https vs http mismatch)

### HTTP Status Codes
| Code | Meaning | SEO Impact |
|------|---------|-----------|
| 200 | OK | Positive — page can rank |
| 301 | Permanent redirect | Good — passes ~90% PageRank |
| 302 | Temporary redirect | Risky — Google may not pass equity |
| 404 | Not found | Neutral (expected for deleted) — fix if linked |
| 410 | Gone (permanent 404) | Tells Google faster the page is gone |
| 500 | Server error | Critical — fix immediately |
| 503 | Service unavailable | OK temporarily, bad if persistent |

**Redirect best practices:**
- Always use 301 for permanent moves
- No redirect chains — direct source to final destination
- Update internal links to point directly to new URLs (don't rely on redirects)
- Audit redirects monthly with Screaming Frog or similar

### Crawl Budget
Relevant for sites with 1,000+ pages. Google allocates limited crawl time per site.

**Pages that waste crawl budget (block or noindex):**
- Faceted navigation URLs: `/shoes?color=red&size=9&sort=price`
- Internal site search results: `/search?q=keyword`
- Session IDs in URLs: `/page?sessionid=abc123`
- Paginated pages beyond page 2-3 (unless content is truly unique)
- Tag/archive pages on blogs
- Admin and account pages

**How to control crawl budget:**
- `robots.txt Disallow` — prevents crawling entirely
- `noindex` meta tag — allows crawling but prevents indexing
- URL parameter handling in Google Search Console

---

## Site Architecture

### Ideal Site Structure
```
Homepage (most authority)
├── Category Page A
│   ├── Subcategory A1
│   │   ├── Product/Page 1
│   │   └── Product/Page 2
│   └── Subcategory A2
├── Category Page B
└── Blog
    ├── Post 1
    └── Post 2
```

Rules:
- Every page reachable within 3 clicks from homepage
- No orphan pages (pages with zero internal links pointing to them)
- Breadcrumbs on all interior pages
- Flat architecture preferred for small sites, silo structure for large

### Internal Linking for SEO
- Link from high-PageRank pages (homepage, popular blog posts) to pages you want to rank
- Use keyword-rich anchor text (descriptive, not "click here")
- Contextual links within content > navigational links in menus/footers
- Find internal link opportunities: pages ranking on page 2 that need a boost
- No more than ~100 links per page (guideline, not hard limit)

---

## Technical On-Page Elements

### Heading Hierarchy
```html
<h1>Primary Keyword — Main Topic of Page</h1>  <!-- Only ONE per page -->
  <h2>Major Subtopic 1</h2>
    <h3>Sub-point of Subtopic 1</h3>
    <h3>Another sub-point</h3>
  <h2>Major Subtopic 2</h2>
    <h3>Sub-point</h3>
  <h2>FAQ / Related Topics</h2>
```

### Meta Robots Tag
```html
<!-- Default — crawlable and indexable (no tag needed, but explicit is fine) -->
<meta name="robots" content="index, follow">

<!-- Prevent indexing this page -->
<meta name="robots" content="noindex, follow">

<!-- Don't follow links on this page -->
<meta name="robots" content="index, nofollow">

<!-- Prevent Google from showing a snippet in search results -->
<meta name="robots" content="index, follow, max-snippet:-1">
```

### Hreflang (Multilingual/Multiregional Sites)
```html
<!-- In <head> of every language variant -->
<link rel="alternate" hreflang="en"    href="https://example.com/page/" />
<link rel="alternate" hreflang="en-GB" href="https://example.co.uk/page/" />
<link rel="alternate" hreflang="hi"    href="https://example.com/hi/page/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page/" />
```
Rules:
- Every page must reference ALL its language variants (including itself)
- Must include `x-default` for fallback
- URLs must be absolute (with https://)
- Reciprocal — if en references hi, hi must reference en

---

## Google Search Console Audit Checklist

Work through these reports when auditing a site:

1. **Coverage report** — Check for Excluded, Error, Valid with warnings
   - Fix all "Excluded: noindex" pages that should be indexed
   - Fix "Crawled, not indexed" pages (thin content or quality issue)
   - Fix 404 errors on pages that should exist

2. **Core Web Vitals** — Fix all "Poor" URLs first, then "Needs improvement"

3. **Mobile Usability** — Fix all errors

4. **Manual Actions** — If any exist, address before anything else

5. **Links** — Check top linked pages, anchor text distribution

6. **Performance** — Identify pages with impressions but low CTR (fix title/description)

---

## Technical Audit Checklist

```
CRAWL & INDEX
[ ] robots.txt is not blocking key pages or resources
[ ] sitemap.xml exists, is submitted, has no errors
[ ] All key pages return 200 status
[ ] No redirect chains (3+ hops)
[ ] Canonical tags on all indexable pages (self-referencing)
[ ] No conflicting canonicals and noindex on same page
[ ] Duplicate URLs consolidated (www/non-www, trailing slash)

SECURITY
[ ] HTTPS on all pages with 301 redirect from HTTP
[ ] HSTS header implemented
[ ] No mixed content warnings

ARCHITECTURE
[ ] All pages reachable within 3 clicks from homepage
[ ] No orphan pages
[ ] Breadcrumbs implemented (with BreadcrumbList schema)
[ ] Internal links use descriptive anchor text

META TAGS
[ ] Unique title tag on every page (50-60 chars)
[ ] Unique meta description on every page (120-155 chars)
[ ] One H1 per page
[ ] No accidentally noindexed pages

IMAGES
[ ] All images have alt text
[ ] Images are appropriately sized (not oversized for display size)
[ ] Images served in WebP format where possible
[ ] Images have descriptive filenames (not IMG_2847.jpg)

INTERNATIONAL (if applicable)
[ ] hreflang implemented correctly
[ ] x-default specified
[ ] Reciprocal hreflang references
```
