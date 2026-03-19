# AI Search & Next-Gen SEO Reference

## The New Search Landscape

Search is no longer just Google's 10 blue links. Traffic now comes from:
- **Google SGE (Search Generative Experience)** — AI answers appearing above organic results
- **ChatGPT / Bing Copilot** — users ask AI instead of searching Google
- **Perplexity AI** — growing fast, cites sources directly
- **Voice search** — Google Assistant, Siri, Alexa
- **Google's featured snippets and People Also Ask** — position zero
- **Google Discover** — interest-based content feed (no search required)

**Key insight**: Optimizing for these new surfaces often means the same thing — be the clearest, most authoritative, most structured answer to a question. Good E-E-A-T + structured content ranks everywhere.

---

## Google SGE (AI Overviews) Optimization

Google's AI Overviews appear above organic results for many informational queries. Being cited in AI Overviews drives visibility even if the user doesn't click through.

### How to get cited in AI Overviews

**1. Structured, direct answers**
AI pulls content that answers questions clearly and concisely. Format answers as:
- Short definition (1-2 sentences)
- Followed by explanation
- Followed by examples or steps

```
What is [topic]?

[Topic] is [concise definition in 1-2 sentences].

[Explanation paragraph — 50-100 words]

Key points:
• [Point 1]
• [Point 2]
• [Point 3]
```

**2. FAQ schema**
AI Overviews frequently pull from FAQ schema. Add FAQ schema to every page that answers questions (see schema-markup.md).

**3. Topical authority**
Cover your topic cluster exhaustively. AI preferentially cites sites that have deep coverage of a topic, not just one article.

**4. E-E-A-T signals**
AI systems favor authoritative, trustworthy sources. Author credentials, citations, and institutional authority matter.

**5. Be cited on other authoritative sites**
If major publications quote your data or link to your content, AI systems learn to trust your domain as a source.

---

## ChatGPT / Perplexity Optimization

These AI tools cite web sources when giving answers. To be cited:

**1. Create citable content**
- Original data, research, or statistics
- Expert opinions and quotes
- Comprehensive how-to guides
- Up-to-date factual content

**2. Be indexed and accessible**
Ensure your `robots.txt` doesn't block common AI crawlers:
```
# Don't block these (they bring referral traffic)
# GPTBot (ChatGPT)
# PerplexityBot
# ClaudeBot (Anthropic)
# Bingbot (Copilot)
```

If you WANT to block AI training crawlers (but still be cited in answers):
```
# Block training, allow retrieval
User-agent: GPTBot
Disallow: /  # Only if you don't want training usage
```
Note: Blocking GPTBot prevents ChatGPT from training on your content but may also prevent citations. Leave unblocked if citations are valuable to you.

**3. Structured data and clear headings**
AI parsers love clear structure. H2/H3 headings, bullet lists, numbered steps, definition formats.

**4. Bing SEO**
Perplexity and Copilot use Bing's index. Submit your sitemap to Bing Webmaster Tools:
bingwebmaster.com → Add your site → Submit sitemap.

---

## Voice Search Optimization

**Stats**: ~27% of global searches are voice-based. Voice searches are:
- Longer (conversational phrases)
- More question-based ("how do I...", "what is the best...", "where can I find...")
- More local ("near me", "open now")
- Often targeting featured snippets (voice reads out the snippet)

### Voice Search Content Strategy

**Target conversational, question-based keywords:**
- "What is the best way to [do X]"
- "How do I [solve problem]"
- "Where can I find [product] in [city]"
- "What is [term]"

**Use natural language in content:**
Write as you'd speak. Compare:
- ❌ "Running shoes, best, 2024, India, buy" (keyword stuffing)
- ✅ "What are the best running shoes to buy in India in 2024? Here's what we recommend based on testing 20 pairs..."

**Answer questions directly after headings:**
Voice assistants read the direct answer to a question. Structure content so the answer comes immediately after the question:

```
H2: How long does SEO take to work?

Most websites start seeing measurable results from SEO in 3-6 months. 
New sites may take 6-12 months. Established sites with strong authority 
can see results in 4-8 weeks for less competitive keywords.
```

### FAQ Pages for Voice
FAQ pages are voice search goldmines. Structure each Q&A:
- Question: Use natural, conversational phrasing
- Answer: 40-60 words, direct, complete sentence
- Add FAQPage schema (see schema-markup.md)

### Local Voice Search
"[Service] near me" and "open now" searches are almost always voice. Optimize:
- Google Business Profile hours must be accurate
- Include "near [neighborhood/city]" naturally in content
- Add LocalBusiness schema with accurate address/hours/phone

---

## Featured Snippets (Position Zero)

Featured snippets appear above position #1, getting ~8% of all clicks. Worth targeting aggressively.

### Types of Featured Snippets

**Paragraph snippets** (most common — for "what is" and "how" queries)
- Target: 40-60 word answer immediately after an H2 heading
- Format: "[Term] is [definition]. [Additional context]."

**List snippets** (for "how to" and "best" queries)
- Use H3 subheadings for each step/item (Google extracts them as list items)
- Or use actual `<ol>` or `<ul>` HTML lists
- 5-9 items is the sweet spot

**Table snippets** (for comparison queries)
- Use actual HTML `<table>` with `<th>` headers
- Google extracts clean comparison tables well

**Video snippets**
- YouTube video with clear timestamps
- Google extracts timestamp chapters as snippet answers

### How to Claim a Featured Snippet

1. Find a keyword where a competitor has the snippet (Google the query, see who has position zero)
2. Create a better answer: more concise, more accurate, better formatted
3. Use the exact question as an H2 heading
4. Write a 40-60 word answer immediately below the H2
5. Add FAQPage schema if it's a question
6. Build links to that page to increase its authority

**Track snippet wins**: GSC → Performance → filter by query → check "Position" — if average position is 0.x, you have or are close to a snippet.

---

## Google Discover Optimization

Google Discover shows content to users based on their interests, without them searching. Drives significant traffic for content-heavy sites.

### Eligibility Requirements
- Page must be indexed by Google
- Must meet Google News content policies
- Must have high-quality images (1200px minimum width)
- Must have `max-image-preview:large` robots meta tag:
```html
<meta name="robots" content="index, follow, max-image-preview:large">
```

### What Gets Featured in Discover
- Timely content (published within days of a trending topic)
- Evergreen content on topics Google knows a user is interested in
- High-quality, long-form content from authoritative sites
- Content with great images (Discover is very visual)
- High E-E-A-T content

### Discover Optimization Checklist
```
[ ] High-quality image (1200px min) on every post
[ ] max-image-preview:large in robots meta tag
[ ] Article schema with datePublished
[ ] Content genuinely useful (not clickbait)
[ ] Site has established topical authority
[ ] Fast mobile experience
```

---

## Next-Gen SEO Checklist

```
AI SEARCH
[ ] FAQ schema on all Q&A content
[ ] Concise, direct answers after each question heading
[ ] robots.txt allows AI crawlers (GPTBot, PerplexityBot, ClaudeBot)
[ ] Sitemap submitted to Bing Webmaster Tools
[ ] Topical authority established (full topic cluster coverage)

VOICE SEARCH
[ ] FAQ page with conversational question phrasing
[ ] Each answer is 40-60 words, starts with direct answer
[ ] Local voice: GBP hours/address accurate
[ ] "near me" intent covered in local content

FEATURED SNIPPETS
[ ] Question-format H2 headings on key content
[ ] 40-60 word paragraph answer immediately after question H2
[ ] Numbered lists for "how to" content
[ ] Tables for comparison content
[ ] FAQPage schema added

GOOGLE DISCOVER
[ ] 1200px+ hero image on every post
[ ] max-image-preview:large meta tag
[ ] Article schema with datePublished/dateModified
[ ] Publishing cadence consistent
```
