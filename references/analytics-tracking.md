# Analytics & Tracking Reference

## Why Analytics is Part of SEO

You cannot improve what you cannot measure. Analytics tells you:
- Which pages are earning traffic
- Which keywords drive conversions (not just clicks)
- Where users drop off
- What content resonates
- Whether SEO changes are working

Every SEO action must be measurable. If you can't measure it, you can't prove ROI.

---

## Google Search Console (GSC) — Essential

GSC is free and directly from Google. Set it up before anything else.

### Setup
1. Go to search.google.com/search-console
2. Add property → Domain (preferred) or URL prefix
3. Verify ownership via DNS record (for domain property) or HTML tag/file
4. Submit sitemap: Sitemaps → Enter sitemap URL → Submit

### Key Reports to Check Weekly

**Performance Report**
- Clicks, Impressions, CTR, Average Position
- Filter by Page: see which pages get traffic
- Filter by Query: see which keywords trigger your pages
- **Key insight**: High impressions + low CTR = title/description needs fixing

**Coverage Report**
- Valid pages: currently indexed
- Excluded: pages Google chose not to index (investigate why)
- Errors: pages with indexing issues (fix immediately)
- **Key insight**: "Crawled, currently not indexed" = quality issue on those pages

**Core Web Vitals Report**
- Poor / Needs Improvement / Good — for both mobile and desktop
- Prioritize fixing "Poor" URLs first

**Links Report**
- Top linked pages: see which pages have most authority
- Top linking sites: who links to you
- Top anchor texts: check for over-optimization

### GSC Tips
- Compare date ranges: current 3 months vs previous 3 months → see trend
- Use the URL Inspection tool to check any single page's index status
- Set up email alerts for manual actions (rare but critical)

---

## Google Analytics 4 (GA4) — Essential

GA4 replaced Universal Analytics in 2023. If you're still on UA, migrate immediately.

### Setup
1. analytics.google.com → Create account → Create property
2. Choose GA4
3. Add your data stream (Web → enter URL)
4. Install the GA4 tag via:
   - Google Tag Manager (recommended)
   - Direct code in `<head>`:
```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Key GA4 Reports for SEO

**Acquisition → Traffic Acquisition**
- See Organic Search traffic vs other channels
- Track if organic traffic is growing or declining

**Engagement → Pages and Screens**
- Average engagement time per page
- Views per session
- Low engagement time + high traffic = content not satisfying intent

**Conversions**
- Set up key events as conversions: form submissions, purchases, phone clicks, PDF downloads
- Track which organic keywords drive conversions (link GA4 with GSC)

**Exploration Reports**
- Path exploration: see how users navigate after landing on SEO pages
- Funnel exploration: see where users drop off in conversion funnel

### Linking GA4 + GSC
GA4 → Admin → Property Settings → Search Console Links → Add
→ Now see keyword data alongside GA4 behavior data in one place.

---

## Google Tag Manager (GTM)

GTM lets you add/manage all tracking tags without editing code.

### Why use GTM for SEO
- Deploy GA4, GSC verification, schema, heatmaps without developer
- Track custom events (scroll depth, clicks, video views)
- A/B test tracking changes quickly

### Essential GTM triggers to set up

**Scroll depth tracking**
- Trigger: Scroll Depth (25%, 50%, 75%, 100%)
- Use to measure if users actually read long-form content

**Outbound link clicks**
- Trigger: Click → Just Links → Click URL contains external domain
- Use to see if users are leaving to competitor sites

**Form submissions**
- Trigger: Form Submission
- Tag: GA4 Event → `form_submit` with form name parameter

**Time on page**
- Trigger: Timer → every 30 seconds
- Use to measure true engagement on key pages

---

## Rank Tracking

Track keyword positions weekly to measure SEO progress.

### What to track
- Your 20-50 most important keywords
- Branded keywords (your brand name + variants)
- Competitor keywords you're targeting
- Location-modified keywords (for local SEO)

### Tools
| Tool | Cost | Best For |
|------|------|---------|
| Google Search Console | Free | Position data for all ranking queries |
| Ahrefs Rank Tracker | Paid | Daily updates, competitor tracking |
| Semrush Position Tracking | Paid | SERP features tracking |
| SerpRobot / SerpWatcher | Low cost | Basic rank tracking |
| Manual Google search | Free | Quick spot checks (use incognito) |

### Rank tracking setup
```
Project: [Your Site]
Location: India / [City if local]
Device: Mobile + Desktop (track both)
Update frequency: Weekly

Keywords to track:
- [Primary keyword 1] | Current rank: [X] | Target: Top 5
- [Primary keyword 2] | Current rank: [X] | Target: Top 10
...
```

---

## SEO KPI Dashboard

Track these metrics monthly:

```
Month: [Month Year]

TRAFFIC
Organic Sessions:    [X]  vs last month: [+X%]  vs last year: [+X%]
Organic Users:       [X]  vs last month: [+X%]
Organic New Users:   [X]

RANKINGS
Keywords Top 3:      [X]  vs last month: [+X]
Keywords Top 10:     [X]  vs last month: [+X]
Keywords Top 30:     [X]
Average Position:    [X]  (lower is better)

VISIBILITY
Total Impressions:   [X]  vs last month: [+X%]
Overall CTR:         [X%] vs last month: [+/-X%]

AUTHORITY
Total Backlinks:     [X]  vs last month: [+X]
Referring Domains:   [X]  vs last month: [+X]
Domain Authority:    [X]

TECHNICAL HEALTH
Indexed Pages:       [X]
Coverage Errors:     [X]  (target: 0)
CWV Pass Rate:       [X%] (target: 100%)

CONVERSIONS
Organic Conversions: [X]  vs last month: [+X%]
Organic Revenue:     [X]  vs last month: [+X%]
Conversion Rate:     [X%]
```

---

## Analytics Checklist

```
SETUP
[ ] Google Search Console verified and sitemap submitted
[ ] GA4 property created and tag installed
[ ] GA4 + GSC linked
[ ] Google Tag Manager installed (optional but recommended)
[ ] Key conversion events configured in GA4

ONGOING MONITORING (Weekly)
[ ] GSC Performance: any traffic drops this week?
[ ] GSC Coverage: any new errors?
[ ] Rank tracking: position changes on target keywords
[ ] Core Web Vitals: any new Poor URLs?

MONTHLY REPORTING
[ ] KPI dashboard updated
[ ] Month-over-month organic traffic change
[ ] Rankings report (positions gained/lost)
[ ] Backlink profile update (new links, lost links)
[ ] Conversion attribution from organic

ALERTS TO SET UP
[ ] GSC email alerts (automatic for manual actions)
[ ] GA4 Intelligence alerts: organic traffic drops > 20%
[ ] Uptime monitoring (Uptime Robot — free)
```
