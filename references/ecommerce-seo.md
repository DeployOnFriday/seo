# E-commerce SEO Reference

## E-commerce SEO Priorities

E-commerce sites face unique SEO challenges: thousands of pages, duplicate content from filters, thin product descriptions, pagination, and faceted navigation. Addressing these systematically is the difference between ranking and not ranking.

**Priority order for e-commerce SEO:**
1. Technical foundation (crawlability, no duplicate content, faceted nav)
2. Category page optimization (highest traffic potential)
3. Product page optimization (conversion + long-tail keywords)
4. Content/blog strategy (informational keywords, link building)
5. Schema markup (product + review rich results)

---

## Category Page Optimization

Category pages are your most valuable SEO assets — they rank for high-volume commercial keywords.

### Category Page Structure
```
H1: Men's Running Shoes (primary keyword)
[150-300 word introductory description with secondary keywords]
[Product grid]
[Optional: Bottom description 200-400 words for SEO value on large categories]
```

### Category Page Title & Description
```
Title: Men's Running Shoes – Shop [count]+ Styles | Free Shipping | BrandName
Meta: Shop men's running shoes at [Brand]. 200+ styles including road runners, 
      trail shoes & more. Free delivery above ₹999. Easy returns.
```

### Category Page Content
- Write 150-300 words at the top of the page (intro text, visible above the product grid)
- Include the primary keyword, secondary keywords, and buyer-intent phrases naturally
- Don't bury SEO text in an expandable "Read More" — keep it visible
- Large categories (100+ products): also add a bottom description with supporting keywords
- Include FAQ schema at the bottom targeting category-specific questions

### Faceted Navigation — Biggest E-commerce Technical Issue

Faceted navigation (filters like color, size, price) creates thousands of near-duplicate URLs:
- `/shoes/mens/running/` (canonical, index)
- `/shoes/mens/running/?color=blue` (filter — noindex or canonical)
- `/shoes/mens/running/?size=10&color=blue&sort=price` (noindex/canonical)

**The decision: which filter URLs to index?**

**Index** (when the combination has clear search demand):
- `/shoes/mens/running/blue/` — "blue men's running shoes" has real search volume
- `/shoes/womens/formal/heels/` — "women's formal heels" has real search volume

**Noindex + canonical to parent** (when no real search demand):
- `/shoes/?sort=price-asc` (sorting parameters)
- `/shoes/?page=3` (pagination beyond page 1)
- `/shoes/?session_id=abc123` (session IDs)

**Implementation (preferred):**
```html
<!-- On /shoes/mens/running/?color=blue — if indexing: -->
<link rel="canonical" href="/shoes/mens/running/blue/">

<!-- On /shoes/mens/running/?sort=price-asc — noindex: -->
<meta name="robots" content="noindex, follow">

<!-- In robots.txt for crawl budget: -->
Disallow: /*?sort=
Disallow: /*?session_id=
```

---

## Product Page Optimization

### Product Title Tag
```
[Brand] [Product Name] – [Key Differentiator] | [Site Name]
```
Examples:
- "Nike Air Max 270 Men's Shoes – Breathable Mesh | BrandName" (60 chars)
- "Organic Kashmiri Honey 500g – Raw & Unprocessed | NaturalKart" (61 chars)

### Product Description
Thin product descriptions = thin content = poor rankings. Minimum 300 words.

**Include:**
- Primary keyword in first sentence
- Materials, dimensions, specifications
- Use cases ("perfect for trail running on rocky terrain")
- Who it's designed for
- Care instructions (if applicable)
- What makes this product different from alternatives

**Don't:**
- Copy manufacturer descriptions (duplicate content with thousands of other sites)
- List only bullet points with no prose
- Keyword-stuff ("buy red shoes, cheap red shoes, red shoes India")

### Product Schema
Always add Product schema with offers and aggregateRating (see schema-markup.md).

### Product Images
- File names: `nike-air-max-270-blue-mens-side-view.webp`
- Alt text: "Nike Air Max 270 in blue — men's running shoe side view"
- Multiple images: front, back, side, in-use, detail/zoom
- 1:1 ratio for most e-commerce (fits grid layouts cleanly)

---

## Handling Duplicate Content in E-commerce

### Product Variants
Same product in different colors/sizes creates near-duplicate pages.

**Option A: Single page with variants** (recommended for most sites)
One URL with color/size selection via dropdowns. Canonical to itself.

**Option B: Separate pages with canonical**
Keep separate pages for each variant (better for SEO if variants have real search demand).
```html
<!-- On /shoes/nike-am270-blue/ -->
<link rel="canonical" href="/shoes/nike-am270/"> <!-- canonical to main variant -->
<!-- OR: -->
<link rel="canonical" href="/shoes/nike-am270-blue/"> <!-- self-canonical if indexing this variant -->
```

### Pagination
```html
<!-- On /shoes/mens/running/?page=2 -->
<link rel="canonical" href="/shoes/mens/running/"> <!-- canonical to page 1 -->
<!-- OR noindex the paginated pages (both approaches are acceptable) -->
```

Don't use `rel="prev"` and `rel="next"` — Google dropped support for these.

### Products in Multiple Categories
If a product appears in 3 categories:
- `/shoes/mens/running/nike-am270/`
- `/shoes/mens/sport/nike-am270/`
- `/shoes/nike/nike-am270/`

Pick ONE canonical URL (usually the most relevant category path) and add canonical on all others.

---

## Site Search

Block internal site search results from Google:
```
# robots.txt
Disallow: /search?
Disallow: /*?q=
Disallow: /*?search=
```

If not blocked: Google may index thousands of low-quality search result pages.

---

## Out-of-Stock Products

Don't delete or 404 out-of-stock product pages — you'll lose rankings.

**Best practices:**
- Keep the page live with "Out of Stock" indicator
- Add "Notify me when available" email capture
- Remove from sitemap temporarily if out of stock indefinitely
- If product discontinued permanently: 301 redirect to most relevant category

---

## E-commerce Content Strategy

**Buying guides** (commercial intent, excellent for internal linking to products):
- "How to Choose the Right Running Shoe for Your Foot Type"
- "Men's Wallet Buying Guide: Leather Types, Sizes, and Styles"
- "The Complete Guide to Home Gym Equipment for Beginners"

**Comparison articles** (bottom-funnel commercial intent):
- "Nike Air Max 270 vs Air Max 90: Which Is Better for Running?"
- "Leather vs Canvas Wallets: Durability, Style, and Value Compared"

**Product roundups** (commercial intent, linkable):
- "10 Best Running Shoes Under ₹5000 in India"
- "Top 7 Home Gym Sets for Small Apartments"

These content pieces attract links naturally and funnel readers to product pages.

---

## E-commerce SEO Audit Checklist

```
TECHNICAL
[ ] Faceted navigation URLs controlled (noindex or canonical)
[ ] Pagination handled (canonical to page 1 or noindex)
[ ] Site search results blocked in robots.txt
[ ] Product variants handled with canonical or single URL
[ ] Products in multiple categories have canonical set
[ ] Out-of-stock pages kept live (not 404'd)
[ ] XML sitemap includes category + product pages, excludes filtered URLs

ON-PAGE
[ ] Category pages have unique H1 and 150-300 word intro
[ ] Product pages have 300+ word unique descriptions
[ ] No copied manufacturer descriptions
[ ] All product images have descriptive alt text and filenames
[ ] Title tags unique for every category and product

SCHEMA
[ ] Product schema on all product pages
[ ] aggregateRating in Product schema (if reviews exist)
[ ] BreadcrumbList schema on all interior pages
[ ] FAQPage schema on category pages and buying guides

PERFORMANCE
[ ] Product images optimized (WebP, correct dimensions)
[ ] LCP on category/product pages under 2.5s
[ ] No CLS from lazy-loading images without dimensions
```
