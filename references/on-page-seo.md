# On-Page SEO Reference

## Title Tags

The single most important on-page SEO element. Controls SERP click-through and sends strong relevance signals.

**Formula:**
```
Primary Keyword — Secondary Benefit | Brand Name
```

**Rules:**
- 50–60 characters (Google truncates at ~580px width, roughly 60 chars)
- Primary keyword as early in the title as possible
- Every page has a UNIQUE title — no exceptions
- Don't keyword-stuff: "Blue Shoes, Buy Blue Shoes, Cheap Blue Shoes" → penalized
- Include a differentiator: year, "Free Shipping", "Expert Guide", numbers

**Examples by page type:**

| Page Type | Bad Title | Good Title |
|-----------|-----------|------------|
| Homepage | "Welcome to Our Site" | "Custom Leather Bags | Handcrafted in India – BrandName" |
| Category | "Shoes" | "Men's Running Shoes – Lightweight & Durable | BrandName" |
| Product | "Blue Sneaker" | "Nike Air Max 270 – Men's Blue Running Shoe | BrandName" |
| Blog post | "SEO Tips" | "17 Technical SEO Fixes That Boost Rankings in 2024" |
| Service | "Our Services" | "Digital Marketing Services for Small Business | CityName" |

---

## Meta Descriptions

Don't directly affect rankings, but dramatically affect CTR (click-through rate from search results).

**Formula:**
```
[Primary benefit/answer] + [Secondary detail] + [CTA]. ~120-155 characters.
```

**Rules:**
- 120–155 characters (Google truncates longer descriptions)
- Include the primary keyword naturally (Google bolds matching words)
- Every page has a UNIQUE description
- Write for humans: clear value proposition + call to action
- Don't make it a keyword list

**Examples:**

```
Bad:  "Buy shoes. Best shoes. Cheap shoes. Men's shoes. Women's shoes. Shoes online."

Good: "Shop 200+ handcrafted leather shoes with free shipping across India. 
       30-day returns guaranteed. Find your fit today." (153 chars)
```

---

## Heading Structure

Headings create document structure that Google uses to understand topics and subtopics.

**H1 Rules:**
- Exactly ONE per page
- Must contain the primary keyword
- Can be slightly different from the title tag but covers the same topic
- Don't use H1 as decorative text ("Welcome!" on homepage)

**H2 Rules:**
- Major subtopics of the page
- Include secondary keywords naturally
- Each H2 should stand alone as a meaningful section title
- Think of H2s as chapters in a book

**H3+ Rules:**
- Sub-points within H2 sections
- FAQ answers are excellent H3 candidates
- Never skip heading levels (H1 → H3 without H2)

**Example structure for "Best Running Shoes for Men":**
```
H1: Best Men's Running Shoes: Expert Picks for 2024

H2: Top 10 Men's Running Shoes
  H3: 1. Nike Air Zoom Pegasus 40 – Best Overall
  H3: 2. Brooks Ghost 15 – Best for Overpronation
  H3: 3. ASICS Gel-Nimbus – Best Cushioning

H2: How to Choose Running Shoes for Men
  H3: Understanding Your Foot Type
  H3: Road vs Trail Running Shoes
  H3: Cushioning Levels Explained

H2: Frequently Asked Questions
  H3: How Often Should You Replace Running Shoes?
  H3: Do Running Shoes Run True to Size?
```

---

## Content Optimization

### Keyword Placement
Place the primary keyword in:
1. Title tag ✓
2. H1 ✓
3. First 100 words of content ✓
4. 2-3 H2 subheadings (naturally) ✓
5. Meta description ✓
6. URL slug ✓
7. Alt text of at least one image ✓

Natural density: 1–2% of total word count. For a 1,500-word page, that's 15-30 appearances of the primary keyword or close variants.

### Semantic Keywords (LSI)
Google understands topic relationships. Use semantically related terms:

For "running shoes":
- Footwear, sneakers, trainers, athletic shoes
- Cushioning, support, arch, heel drop
- Breathable, lightweight, durable
- Road running, trail running, track
- Nike, Adidas, Brooks, ASICS (brand names in category)

### Content Length Guidelines
| Page Type | Minimum | Ideal |
|-----------|---------|-------|
| Product page | 300 words | 500-800 words |
| Category page | 300 words | 500-1000 words |
| Blog post (general) | 800 words | 1500-2500 words |
| Pillar/guide page | 2000 words | 3000-5000 words |
| Local service page | 400 words | 600-1000 words |

**Note:** Length is not a ranking factor by itself. A comprehensive 800-word article beats a padded 3,000-word article. Write until you've fully satisfied the searcher's intent — no more, no less.

### Content Freshness
- Add `datePublished` and `dateModified` schema to articles
- Update content annually at minimum for competitive keywords
- Update the page's title to reflect the year: "Best Laptops for 2024 → 2025"
- Refreshing stale content that slipped in rankings is one of the highest-ROI SEO activities

---

## Image Optimization

### Alt Text Formula
```
[What the image shows] + [context if relevant] + [keyword if natural]
```

Examples:
```html
<!-- Bad -->
<img src="img1.jpg" alt="image">
<img src="photo.jpg" alt="">
<img src="shoe.jpg" alt="buy shoes online cheap shoes discount">

<!-- Good -->
<img src="nike-air-max-270-blue.jpg" alt="Nike Air Max 270 in blue colorway, side profile view">
<img src="team-meeting.jpg" alt="Marketing team reviewing quarterly SEO performance report">
```

**For decorative images** (purely visual, no informational value):
```html
<img src="divider.png" alt="" role="presentation">
```

### Image Technical Optimization
- **Format**: Use WebP for all images (30-50% smaller than JPEG/PNG, same quality)
- **Dimensions**: Serve images at their actual display size (don't serve 2000px images in 400px containers)
- **Compression**: Use tools like Squoosh, TinyPNG, or server-side image optimization
- **Filename**: Descriptive with hyphens: `mens-blue-leather-wallet.webp` not `IMG_2847.jpg`
- **Lazy loading**: `loading="lazy"` on all images below the fold
- **Priority loading**: `loading="eager"` or `fetchpriority="high"` on LCP image (hero/first visible image)

---

## Internal Linking Strategy

### Anchor Text Types
| Type | Example | Use When |
|------|---------|---------|
| Exact match | "running shoes" | Use sparingly — can look manipulative |
| Partial match | "best running shoes for men" | Good for blog posts |
| Branded | "Nike's collection" | Safe, natural |
| Natural | "according to this study" | Blog citations |
| Generic | "click here", "read more" | Avoid — no keyword signal |

### Finding Internal Link Opportunities
1. In Google: `site:yourdomain.com "target keyword"` — find pages mentioning a keyword but not linking to your target page
2. In GSC: Find pages with high impressions / low CTR on page 2-3 → find internal links from page-1 pages to pass equity

### Pillar-Cluster Linking Model
```
Pillar Page: "Complete Guide to Running"
   ↕ links both ways ↕
Cluster Posts:
- "How to Choose Running Shoes"
- "Beginner Running Training Plan"  
- "Running Nutrition Guide"
- "Common Running Injuries and Prevention"
```
All cluster posts link back to the pillar, and the pillar links to all cluster posts. This concentrates authority on the pillar page.

---

## Page Experience Signals

Beyond traditional SEO, Google uses behavioral signals:
- **Click-through rate** from search results (title/description quality)
- **Dwell time** (how long users stay on page)
- **Bounce behavior** (do users immediately return to search results?)
- **Page experience** (Core Web Vitals, HTTPS, mobile-friendly)

To improve dwell time and reduce pogo-sticking:
- Answer the question in the opening paragraph (don't make users scroll to find the answer)
- Use a table of contents with anchor links for long articles
- Add multimedia: images, videos, tables, infographics
- Make content scannable: short paragraphs, bullet points, subheadings every 300 words
- Include FAQ section at the bottom (also great for featured snippets)

---

## Featured Snippet Optimization

Featured snippets appear above position #1. To target them:

**For definition snippets** (for "what is X" queries):
```
Answer the question in the first sentence after the H2.
Format: "[Keyword] is [concise definition in 40-60 words]."
```

**For list snippets** (for "how to" or "best X" queries):
Use H3 headings or a numbered/bulleted list with 5-9 items.

**For table snippets** (for comparison queries):
Use an actual HTML `<table>` with clear headers.

---

## On-Page Audit Checklist

```
TITLE & META
[ ] Title tag exists and is unique (50-60 chars)
[ ] Title includes primary keyword near start
[ ] Meta description exists and is unique (120-155 chars)
[ ] Meta description includes primary keyword and a CTA

HEADINGS
[ ] Exactly one H1 on the page
[ ] H1 contains primary keyword
[ ] H2s cover major subtopics
[ ] Heading hierarchy is logical (no skipped levels)

CONTENT
[ ] Primary keyword in first 100 words
[ ] Keyword density is natural (1-2%)
[ ] Semantic/related keywords used throughout
[ ] Content matches the search intent of the target keyword
[ ] Content is comprehensive (covers topic fully)
[ ] Reading level appropriate for audience
[ ] Content is up to date

IMAGES
[ ] All images have descriptive alt text
[ ] Images have descriptive filenames
[ ] LCP image loads fast (not lazy-loaded, optimized size)
[ ] Images in WebP format

LINKS
[ ] 2-5 internal links to related pages
[ ] Anchor text is descriptive
[ ] External links to authoritative sources (open in same tab for same-domain, new tab for external)
[ ] No broken internal links

URL
[ ] URL is short, descriptive, lowercase, hyphenated
[ ] URL contains primary keyword
[ ] No unnecessary parameters or numbers
```
