# Content Analysis Reference

## What is Content Analysis

Content analysis is a systematic evaluation of your existing content to determine:
- What's performing well (double down)
- What's underperforming (improve or remove)
- What's missing (create)
- What's cannibalizing each other (consolidate)

Run a full content audit every 6 months. Run a targeted audit whenever rankings drop.

---

## Step 1 — Content Inventory

Build a master spreadsheet of every page on your site.

**Columns to track:**
```
URL | Page Title | Target Keyword | Word Count | Last Updated |
Monthly Clicks (GSC) | Avg Position (GSC) | Impressions (GSC) |
Backlinks | Action
```

**How to get the data:**
- URLs: export from sitemap.xml or crawl with Screaming Frog
- Clicks/Position/Impressions: Google Search Console → Performance → Pages
- Backlinks: Ahrefs or GSC → Links → Top Linked Pages
- Word count: Screaming Frog or manually check

---

## Step 2 — Categorize Every Page

After inventory, assign each page to one of four categories:

### 🟢 Keep & Optimize
- Gets traffic (>50 clicks/month)
- Ranks in top 20 for target keyword
- Content is accurate and up to date
- Action: Minor improvements, keep publishing

### 🟡 Improve
- Gets impressions but low CTR (fix title/description)
- Ranks position 11-30 (just off page 1 — high potential)
- Content is thin or outdated
- Action: Expand, update, add schema, build links

### 🔴 Consolidate or Redirect
- Gets zero traffic for 6+ months
- Keyword cannibalization with another page
- Duplicate or near-duplicate content
- Action: 301 redirect to stronger related page OR merge content into that page

### ⚫ Remove
- Zero traffic, zero backlinks, zero business value
- Outdated pages (events from 3 years ago, discontinued products)
- Action: 410 Gone or 301 to homepage/category

---

## Step 3 — Content Quality Scoring

Score each important page (1-5) on these factors:

| Factor | Score 1 (Poor) | Score 5 (Excellent) |
|--------|---------------|-------------------|
| Search intent match | Completely wrong format | Perfectly matches intent |
| Comprehensiveness | Misses key subtopics | Covers everything searcher needs |
| Accuracy & freshness | Outdated/wrong info | Current, fact-checked |
| Readability | Dense, hard to read | Scannable, clear, engaging |
| E-E-A-T signals | No author, no sources | Expert author, cited sources |
| Internal links | Orphan page | Well-linked within topic cluster |
| Media quality | No images/video | Rich media, original visuals |
| Schema markup | None | Full relevant schema |

**Total score out of 40**:
- 32-40: Strong page, minor tweaks only
- 20-31: Needs improvement — schedule update
- Below 20: Major rewrite or consolidate

---

## Step 4 — Content Freshness Audit

Google favors fresh content for many query types, especially:
- "Best X in [year]" queries
- News and trending topics
- Product comparisons
- Health, finance, legal content (YMYL)

**Freshness signals to update:**
- Year references ("in 2022" → update to current year)
- Statistics and data (find current sources)
- Product/tool recommendations (check if still best options)
- Pricing information (often goes stale quickly)
- Screenshots of UIs (change frequently)

**How to signal freshness to Google:**
1. Update the `dateModified` in your Article schema
2. Add "Last Updated: [Month Year]" visibly on the page
3. Make substantive changes — don't just change the date
4. Re-submit the URL in Google Search Console → URL Inspection → Request Indexing

---

## Step 5 — Thin Content Detection

**Thin content = pages with little to no value for the searcher.**

Types of thin content:
- Pages under 300 words with no unique insight
- Auto-generated content (category + location pages with no real content)
- Affiliate pages that just restate product descriptions
- Pages that completely duplicate other pages

**Finding thin pages:**
- Screaming Frog → "Word Count" column → sort ascending
- GSC → Coverage → "Crawled, currently not indexed" (Google already thinks they're thin)

**Fixing thin content:**
1. Under 300 words + no traffic + no backlinks → **Delete or redirect**
2. Under 500 words + some value → **Expand** with real information
3. Multiple thin pages on same topic → **Merge** into one comprehensive page

---

## Step 6 — Keyword Cannibalization Audit

Cannibalization = two or more pages targeting the same keyword, competing against each other.

**Detection:**
```
Search in Google: site:yourdomain.com "target keyword"
```
If 2+ pages show up → potential cannibalization.

**Diagnosis:**
- Check GSC: which page is getting impressions for the keyword?
- Which page ranks higher?
- Are they getting different impressions on different days? (keyword confusion)

**Fix:**
| Situation | Solution |
|-----------|---------|
| One page clearly stronger | 301 redirect weaker → stronger |
| Both pages have value | Differentiate (change one to a different keyword) |
| One page is thin | Merge thin into comprehensive, redirect |
| Similar but different intent | Keep both, add canonical to preferred |

---

## Step 7 — Content Gap Identification

Beyond competitors — what does your own content miss?

**Methods:**
1. **PAA (People Also Ask) mining**: Google your main keyword → collect all PAA questions → check if you answer them
2. **GSC query mining**: Filter queries you get impressions for but aren't targeting → create dedicated content
3. **Customer questions**: What do customers ask your sales/support team? → Create content for each
4. **Forum/Reddit research**: r/[your niche] → common questions that need good answers

---

## Content Analysis Checklist

```
INVENTORY
[ ] All pages exported from sitemap or crawler
[ ] GSC data pulled (clicks, impressions, position per page)
[ ] Each page assigned target keyword
[ ] Each page categorized (Keep/Improve/Consolidate/Remove)

QUALITY
[ ] Pages scored on 8-factor quality rubric
[ ] Thin pages identified (under 300 words, no traffic)
[ ] Duplicate/near-duplicate pages flagged
[ ] Outdated content flagged for refresh

CANNIBALIZATION
[ ] Keyword map checked for duplicate targets
[ ] GSC checked for pages competing on same queries
[ ] Consolidation plan created for cannibalized pairs

FRESHNESS
[ ] Year references updated
[ ] Statistics refreshed with current sources
[ ] dateModified updated in schema
[ ] High-priority pages re-submitted to GSC

ACTION PLAN
[ ] Prioritized list of pages to improve (by traffic potential)
[ ] 30/60/90-day content update schedule
[ ] Redirect map for pages being removed/merged
```
