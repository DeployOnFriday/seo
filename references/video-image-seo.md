# Video & Image SEO Reference

## Why Visual SEO Matters

- Google Images drives **22.6% of all web searches**
- YouTube is the **2nd largest search engine** in the world
- Videos appear in ~20% of Google search results
- Pages with video get **53x more chance** of appearing on Google's first page (Forrester)
- Image packs appear in ~23% of all SERPs

---

## Image SEO

### File Naming
Rename every image before uploading. Descriptive filenames with hyphens:
```
❌ IMG_2847.jpg
❌ photo1.jpg
✅ nike-air-max-270-blue-mens-running-shoe.webp
✅ jaipur-pink-city-hawa-mahal-sunset.webp
```

### Format: Use WebP
WebP is 30-50% smaller than JPEG/PNG with equal or better quality.
```html
<picture>
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Descriptive alt text here">
</picture>
```
If your CMS doesn't auto-convert, use Squoosh (squoosh.app) or Cloudflare Image Optimization.

### Alt Text
Written for screen readers and Google. Describe what the image shows:
```html
<!-- Bad -->
<img src="wallet.webp" alt="wallet">
<img src="wallet.webp" alt="buy wallet online cheap">
<img src="wallet.webp" alt="">

<!-- Good -->
<img src="leather-bifold-wallet-brown.webp" 
     alt="Brown genuine leather bifold wallet open showing 6 card slots">
```

**Alt text formula**: [What it shows] + [Context if relevant] + [Keyword if genuinely applicable]

### Image Dimensions & Responsive Images
Always serve images at the correct display size:
```html
<img 
  src="hero-800.webp"
  srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w"
  sizes="(max-width: 600px) 400px, (max-width: 1000px) 800px, 1200px"
  alt="Hero image description"
  width="800" 
  height="500"
  loading="lazy"
>
```
- `srcset`: tells browser which image file to use at each screen width
- `sizes`: tells browser how wide the image will be displayed
- `width` + `height`: prevents layout shift (CLS)
- `loading="lazy"`: defer loading for below-fold images

### Image Sitemaps
For image-heavy sites (photography, e-commerce), add image data to your XML sitemap:
```xml
<url>
  <loc>https://yourdomain.com/products/leather-wallet/</loc>
  <image:image>
    <image:loc>https://yourdomain.com/images/leather-wallet-front.webp</image:loc>
    <image:title>Brown Leather Bifold Wallet</image:title>
    <image:caption>Handcrafted brown leather bifold wallet with RFID blocking</image:caption>
  </image:image>
</url>
```

### Google Image Search Optimization
To rank in Google Images:
1. Descriptive filename ✓
2. Good alt text ✓
3. Surrounding text is topically relevant ✓
4. Page is indexed and has good authority ✓
5. Image is original (not stock) — bonus points
6. Structured data: `ImageObject` schema where relevant

---

## YouTube SEO

YouTube videos rank in both YouTube and Google. It's worth treating YouTube as a separate search engine.

### YouTube Keyword Research
Find what people search on YouTube:
- YouTube autocomplete: type your topic and note suggestions
- TubeBuddy or VidIQ: show search volume within YouTube
- Google: many YouTube videos rank on Google — search your keyword and see if videos appear

### Video Title Optimization
```
[Primary Keyword] — [Compelling Benefit/Hook] | [Brand]
```
Examples:
- "How to Do Keyword Research in 2024 — Step by Step Guide | DeployOnFriday"
- "Best Running Shoes Under ₹5000 — Complete Honest Review"

Rules:
- 60-70 characters maximum
- Primary keyword first
- No clickbait (YouTube penalizes high click/low retention)

### Video Description
YouTube shows only 2-3 lines before "Show More" — put the most important content first:
```
[Brief summary of video — 2 sentences, include primary keyword]

In this video you'll learn:
• [Key point 1]
• [Key point 2]
• [Key point 3]

TIMESTAMPS
0:00 Introduction
1:30 [Topic 1]
3:45 [Topic 2]
7:20 [Conclusion]

LINKS
🔗 [Related article on your site]
🔗 [Free resource mentioned]

[Secondary keywords used naturally in longer description]
```

### Video Tags
Add 10-15 tags per video:
- Exact match: your primary keyword
- Phrase variants: related phrases
- Broad: category-level terms
- Brand: your channel name

### Thumbnails
Custom thumbnails dramatically increase CTR:
- 1280 × 720px (16:9 ratio)
- High contrast, readable text (max 5-6 words)
- Human face looking at camera (if relevant) — higher CTR
- Consistent visual style = brand recognition

### Chapters / Timestamps
Adding timestamps creates chapter markers in YouTube and helps Google extract video answers for search results:
```
0:00 Introduction
0:45 What is keyword research
2:30 Tools you need
5:00 Step-by-step process
...
```
Add in description AND as video chapters.

### Closed Captions
Upload an accurate transcript as a .srt file. YouTube's auto-captions are often inaccurate. Accurate captions:
- Improve accessibility
- Give YouTube more text to understand your video
- Can be indexed by Google

### Cards and End Screens
- **Cards**: Add links to related videos/playlists mid-video
- **End Screens**: Last 20 seconds — promote subscribe, related video, website

### Embeds on Your Website
Embed your YouTube videos in relevant blog posts:
```html
<iframe 
  width="100%" 
  style="aspect-ratio: 16/9"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Video title here"
  loading="lazy"
  allowfullscreen>
</iframe>
```
- Embeds send engagement signals to YouTube (watch time)
- Video on page can rank in Google's video carousel
- Add VideoObject schema (see schema-markup.md)

---

## Video Schema Markup

Add to any page with a video:
```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How to Do Keyword Research in 2024",
  "description": "Step-by-step guide to finding keywords your audience searches for",
  "thumbnailUrl": "https://yourdomain.com/thumbnail.jpg",
  "uploadDate": "2024-03-15T08:00:00+05:30",
  "duration": "PT12M30S",
  "contentUrl": "https://www.youtube.com/watch?v=VIDEO_ID",
  "embedUrl": "https://www.youtube.com/embed/VIDEO_ID",
  "publisher": {
    "@type": "Organization",
    "name": "Your Brand Name",
    "logo": {
      "@type": "ImageObject",
      "url": "https://yourdomain.com/logo.png"
    }
  }
}
</script>
```

---

## Visual SEO Audit Checklist

```
IMAGE SEO
[ ] All images have descriptive filenames (hyphen-separated, no spaces)
[ ] All images have descriptive alt text
[ ] Images in WebP format (or JPEG/PNG with fallback)
[ ] Images sized correctly for display (no oversized images)
[ ] Responsive images using srcset and sizes
[ ] width and height attributes on all images
[ ] Hero/LCP image NOT lazy-loaded (loading="eager")
[ ] All below-fold images lazy-loaded (loading="lazy")
[ ] Image sitemap for image-heavy sites

YOUTUBE
[ ] Keyword research done for video topics
[ ] Title: keyword first, 60-70 chars
[ ] Description: keyword in first 2 lines, timestamps added
[ ] Custom thumbnail (1280×720)
[ ] Tags: 10-15 relevant tags
[ ] Chapters/timestamps in description
[ ] Accurate captions uploaded
[ ] Videos embedded on relevant site pages
[ ] VideoObject schema on pages with embedded videos
```
