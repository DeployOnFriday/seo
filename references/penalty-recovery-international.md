# Penalty Recovery & International SEO Reference

---

# PART 1: Penalty Recovery

## Types of Google Penalties

### Manual Actions (Most Serious)
Issued by a human Google reviewer. You'll see it in:
**Google Search Console → Security & Manual Actions → Manual Actions**

If there's an active manual action, fix it before doing anything else.

| Manual Action Type | Cause | Fix |
|-------------------|-------|-----|
| Unnatural links TO site | Paid/manipulative links pointing to you | Disavow file |
| Unnatural links FROM site | You've been buying/selling links | Remove outgoing paid links |
| Thin content with little or no added value | Pages with no real content | Expand or remove thin pages |
| Cloaking / sneaky redirects | Different content shown to Google vs users | Fix or remove |
| Pure spam | Site created entirely to manipulate | Major overhaul |
| User-generated spam | Spam in comments/forums | Clean up UGC |
| Hacked site | Site has been compromised | Clean malware |

**After fixing:** GSC → Manual Actions → Request Review

### Algorithmic Penalties (More Common)
No notification — rankings just drop. Caused by Google algorithm updates.

**Major algorithms that cause traffic drops:**

| Algorithm | What it Targets | Fix |
|-----------|----------------|-----|
| **Panda** | Low-quality, thin, duplicate content | Improve/remove weak content |
| **Penguin** | Manipulative, spammy backlinks | Disavow toxic links |
| **Helpful Content** | "Search engine first" content with little value | Rewrite to serve reader, not algorithm |
| **Core Updates** | Broad quality signals (E-E-A-T) | Improve overall site quality |
| **Page Experience** | CWV, mobile, HTTPS | Fix technical UX issues |

---

## Diagnosing a Traffic Drop

**Step 1 — Confirm it's real**
GSC → Performance → Compare last 3 months vs previous 3 months. Is the drop significant (>20%) and sustained (not just a weekend dip)?

**Step 2 — Check the date**
Go to GSC Performance → find the date the drop started. Cross-reference with:
- Google algorithm update history: moz.com/google-algorithm-change-history
- Did it coincide with a known update? → Algorithmic issue
- Did it come with a manual action notification? → Manual action

**Step 3 — Identify what dropped**
- Did branded searches drop? → Brand issue or manual action
- Did all pages drop? → Site-wide algorithmic penalty
- Did specific pages drop? → Content quality issue on those pages
- Did specific keywords drop? → Competitor outranked you, or SERP feature changed

**Step 4 — Diagnose the specific issue**
Run through this checklist:

```
[ ] Is there a manual action in GSC? → Fix immediately
[ ] Did rankings drop after a known algorithm update?
    - Helpful Content → improve content quality
    - Core Update → E-E-A-T improvements needed
    - Penguin → backlink audit needed
[ ] Did a competitor gain a large number of backlinks recently?
[ ] Did the site change significantly before the drop? (redesign, migration, URL changes)
[ ] Are there any new technical issues? (GSC Coverage errors, CWV fails)
[ ] Was any content removed/deleted?
[ ] Were any 301 redirects changed or removed?
```

---

## Backlink Audit & Disavow

**When to do a backlink audit:**
- Manual action for unnatural links
- Significant ranking drop coinciding with Penguin update
- You know you (or a previous SEO) built manipulative links

**Step 1: Export all backlinks**
GSC → Links → Export all links (free)
Or Ahrefs/Semrush for more complete data.

**Step 2: Identify toxic links**
Red flags for toxic links:
- Links from sites with no relevance to your niche
- Links from sites with DA under 10 and no real traffic
- Links with exact-match keyword anchors (especially from many domains)
- Links from known PBNs (private blog networks)
- Links from link farms, directories with no editorial standards
- Links from hacked sites
- Links with irrelevant anchor text (gambling, pharma, adult if you're not in those niches)

**Step 3: Try manual removal first**
Email the webmaster of toxic linking sites → ask for removal. Document your attempts.

**Step 4: Create disavow file**
For links you can't remove, create a plain text file:
```
# Disavow file for yourdomain.com
# Created: [date]

# Domain-level disavow (disavow all links from this domain)
domain:spammy-links-site.com
domain:another-toxic-site.net

# Page-level disavow (only this specific page)
https://specific-bad-page.com/your-link-here
```

**Step 5: Submit disavow file**
search.google.com/search-console/disavow-links
→ Select property → Upload file

⚠️ Warning: Disavow is powerful. Only disavow links you're certain are harmful. Disavowing good links hurts your rankings.

---

## Recovery Timeframe

| Action | Typical Recovery Time |
|--------|----------------------|
| Fix manual action → resubmit review | 2-4 weeks after review approved |
| Fix toxic links via disavow | 2-4 months (next Penguin refresh) |
| Fix content quality (Helpful Content) | 1-6 months (often next core update) |
| Fix Core Update issues | Next core update (happens every 2-4 months) |
| Fix technical issues | 2-8 weeks for Googlebot to re-crawl |

---

# PART 2: International SEO

## When You Need International SEO

If you have audiences in:
- Different countries (India + UK + USA)
- Different languages (English + Hindi + Tamil)
- Different regions with different content needs

Without proper international SEO: Google shows the wrong language/country version to the wrong users.

---

## URL Structure Options

| Option | Example | Best For |
|--------|---------|---------|
| Country-code TLD (ccTLD) | `example.co.in` | Strong country signal, separate domain authority |
| Subdomain | `in.example.com` | Easy to set up, separate crawling |
| Subdirectory | `example.com/in/` | Shares domain authority (recommended for most) |
| URL parameters | `example.com?country=in` | Not recommended — hard for Google to handle |

**Recommended for most sites**: Subdirectory (`/in/`, `/uk/`, `/en/`, `/hi/`)

---

## hreflang Implementation

hreflang tells Google which page to show to which audience.

**Syntax:**
```html
<!-- In <head> of every page in every language/region -->
<link rel="alternate" hreflang="en"    href="https://example.com/page/">
<link rel="alternate" hreflang="en-GB" href="https://example.co.uk/page/">
<link rel="alternate" hreflang="en-IN" href="https://example.com/in/page/">
<link rel="alternate" hreflang="hi"    href="https://example.com/hi/page/">
<link rel="alternate" hreflang="x-default" href="https://example.com/page/">
```

**Rules:**
1. Every page must reference ALL language/region variants (including itself)
2. Must include `x-default` for the default/fallback language
3. URLs must be absolute (with https://)
4. Must be **reciprocal**: if English page references Hindi, Hindi page must reference English
5. Only on pages that actually have translated/localized equivalents

**Language codes:**
- `en` = English (any region)
- `en-GB` = English (UK)
- `en-IN` = English (India)
- `hi` = Hindi
- `hi-IN` = Hindi (India)
- `fr` = French
- `de` = German
- `es-MX` = Spanish (Mexico)

**Alternative: implement in sitemap**
For large sites, add hreflang to XML sitemap instead of every page's `<head>`:
```xml
<url>
  <loc>https://example.com/page/</loc>
  <xhtml:link rel="alternate" hreflang="en" href="https://example.com/page/"/>
  <xhtml:link rel="alternate" hreflang="hi" href="https://example.com/hi/page/"/>
  <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/page/"/>
</url>
```

---

## Content Localization

Translation ≠ Localization. Machine-translated content is thin content.

**Proper localization includes:**
- Translated by a native speaker
- Local examples, currencies, date formats
- Local idioms and phrasing
- Country-specific SEO keyword research (search behavior differs by country)
- Local regulations and disclaimers where needed
- Local phone numbers, addresses, support contacts

**SEO keyword research by market:**
People in different countries search differently:
- UK: "trainers" — India/USA: "sneakers"
- UK: "mobile" — USA: "cell phone"
- India: "price in rupees" — USA: "price in dollars"

Do keyword research separately for each target market. Don't just translate your English keywords.

---

## International Technical Checklist

```
URL STRUCTURE
[ ] Consistent URL structure across all language/region versions
[ ] No dynamic URL parameters for language/region
[ ] Each language/region version has unique URLs

HREFLANG
[ ] hreflang on every page (or in sitemap)
[ ] x-default specified
[ ] All language variants listed on all pages
[ ] Reciprocal — every version references all others
[ ] Absolute URLs used (not relative)
[ ] No hreflang on noindex pages

CONTENT
[ ] Human-translated (not just machine-translated)
[ ] Keyword research done for each target market
[ ] Local currency/date formats used
[ ] Local contact info for each region

TECHNICAL
[ ] Server/CDN serves content from geographically close location
[ ] Correct language declared in HTML tag: <html lang="hi">
[ ] Separate GSC properties for each domain/subdomain (or use domain property)
[ ] Sitemaps separate per language or include all in index sitemap
```
