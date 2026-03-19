# Core Web Vitals & Page Speed Reference

## The Three Core Web Vitals

Google uses Core Web Vitals as ranking signals. They measure real-world user experience.

| Metric | Measures | Good | Needs Work | Poor |
|--------|----------|------|-----------|------|
| **LCP** (Largest Contentful Paint) | Loading speed | ≤2.5s | 2.5-4.0s | >4.0s |
| **INP** (Interaction to Next Paint) | Responsiveness | ≤200ms | 200-500ms | >500ms |
| **CLS** (Cumulative Layout Shift) | Visual stability | ≤0.1 | 0.1-0.25 | >0.25 |

**Replaced FID (First Input Delay) in March 2024:** INP replaced FID as the interactivity metric. If your site was optimized for FID, re-check INP.

---

## LCP (Largest Contentful Paint) — Most Common Problem

LCP measures how long the largest visible element (usually hero image or H1) takes to load.

### Diagnosing LCP
Use Chrome DevTools → Performance tab → Look for LCP marker.
Or PageSpeed Insights: https://pagespeed.web.dev/

**Common LCP elements:**
- Hero/banner images
- Large text blocks (H1 on text-heavy pages)
- Video poster images

### Fixing LCP

**1. Optimize the LCP image (biggest impact)**
```html
<!-- WRONG: LCP image is lazy-loaded -->
<img src="hero.jpg" loading="lazy" alt="Hero">

<!-- RIGHT: LCP image preloaded with fetchpriority -->
<link rel="preload" as="image" href="hero.webp" fetchpriority="high">
<img src="hero.webp" loading="eager" fetchpriority="high" alt="Hero">
```

**2. Convert images to WebP**
WebP is 30-50% smaller than JPEG/PNG with same quality.
```html
<picture>
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description">
</picture>
```

**3. Correctly size images**
Never serve a 2000px image in a 400px container.
```html
<!-- Provide multiple sizes for responsive loading -->
<img 
  src="hero-800.webp"
  srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w"
  sizes="(max-width: 768px) 100vw, 800px"
  alt="Hero image"
>
```

**4. Eliminate render-blocking resources**
```html
<!-- WRONG: Render-blocking CSS in head -->
<link rel="stylesheet" href="non-critical.css">

<!-- RIGHT: Preload critical CSS, defer non-critical -->
<style>/* inline critical CSS */</style>
<link rel="preload" href="critical.css" as="style">
<link rel="stylesheet" href="non-critical.css" media="print" onload="this.media='all'">
```

**5. Use a CDN**
Serve static assets from a CDN geographically close to users.
For India: Cloudflare, AWS CloudFront with Indian edge nodes.

**6. Enable compression**
```nginx
# Nginx config
gzip on;
gzip_types text/css application/javascript image/svg+xml;
brotli on; # Even better than gzip if available
```

**7. Leverage browser caching**
```nginx
location ~* \.(jpg|jpeg|png|gif|webp|css|js|ico)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

---

## CLS (Cumulative Layout Shift) — Most Annoying for Users

CLS measures unexpected layout shifts — content jumping around while the page loads.

### Common CLS Causes and Fixes

**1. Images without dimensions**
```html
<!-- WRONG: No dimensions — image loads and pushes content down -->
<img src="product.jpg" alt="Product">

<!-- RIGHT: Reserve space before image loads -->
<img src="product.jpg" alt="Product" width="400" height="300">
```

**2. Ads or embeds without reserved space**
```css
/* Reserve space for ad slot */
.ad-container {
  min-height: 250px; /* expected ad height */
  width: 100%;
}
```

**3. Fonts causing layout shift (FOUT/FOIT)**
```css
/* Use font-display: swap to prevent invisible text */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* Show fallback font while custom font loads */
}
```

**4. Dynamically injected content above existing content**
- Never inject banners, cookie notices, or chat widgets above existing content after page load
- Use `position: fixed` or `position: sticky` for banners
- Reserve space for dynamic content in the initial layout

---

## INP (Interaction to Next Paint) — Replacing FID

INP measures how quickly the page responds to ALL user interactions (clicks, taps, keystrokes).

### Fixing Poor INP

**1. Break up long tasks**
JavaScript tasks over 50ms block the main thread. Break them up:
```javascript
// WRONG: One long blocking task
function processLargeArray(items) {
  items.forEach(item => expensiveOperation(item));
}

// RIGHT: Yield to browser between chunks
async function processLargeArray(items) {
  for (let i = 0; i < items.length; i++) {
    expensiveOperation(items[i]);
    if (i % 100 === 0) {
      await new Promise(resolve => setTimeout(resolve, 0)); // yield
    }
  }
}
```

**2. Defer non-critical JavaScript**
```html
<!-- Defer non-critical scripts -->
<script src="analytics.js" defer></script>
<script src="chat-widget.js" defer></script>

<!-- Or load after user interaction -->
<script>
window.addEventListener('scroll', () => {
  // Load chat widget only after user starts scrolling
  import('./chat-widget.js');
}, { once: true });
</script>
```

**3. Avoid excessive DOM size**
- Target: under 1,500 total DOM nodes
- Max depth: 32 elements
- No parent with more than 60 children
- Paginate or virtualize long lists

---

## PageSpeed Optimization Checklist

```
IMAGES
[ ] All images in WebP format
[ ] Images sized correctly for display dimensions
[ ] Responsive images with srcset
[ ] LCP image is preloaded, not lazy-loaded
[ ] All other images below fold use loading="lazy"
[ ] Images served from CDN

JAVASCRIPT
[ ] No render-blocking JavaScript in <head>
[ ] Third-party scripts deferred (analytics, chat, social)
[ ] Unused JavaScript removed or tree-shaken
[ ] Code splitting implemented for large apps
[ ] Long tasks (>50ms) broken up

CSS
[ ] Critical CSS inlined in <head>
[ ] Non-critical CSS deferred
[ ] Unused CSS removed
[ ] Minified

CACHING & DELIVERY
[ ] Browser caching headers set (1 year for static assets)
[ ] GZIP or Brotli compression enabled
[ ] CDN serving static assets
[ ] HTTP/2 or HTTP/3 enabled

FONTS
[ ] System fonts used OR web fonts preloaded
[ ] font-display: swap set
[ ] Subset fonts to required characters
[ ] WOFF2 format used

SERVER
[ ] TTFB (Time to First Byte) under 800ms
[ ] Server response time optimized (database queries, caching)
[ ] Redis/Memcached for dynamic pages

CLS PREVENTION
[ ] All images have explicit width/height attributes
[ ] Ad slots have reserved minimum height
[ ] No content injected above fold after load
[ ] font-display: swap prevents invisible text
```

---

## Tools for Measuring Core Web Vitals

| Tool | Use For |
|------|---------|
| **PageSpeed Insights** (pagespeed.web.dev) | Quick audit, field + lab data |
| **Google Search Console** → Core Web Vitals | Real user data across whole site |
| **Chrome DevTools** → Performance | Deep diagnosis, trace analysis |
| **WebPageTest** (webpagetest.org) | Detailed waterfall, filmstrip |
| **Lighthouse** (built into Chrome) | Comprehensive audit with opportunities |
| **Chrome User Experience Report (CrUX)** | 28-day real user data by URL |

**Priority**: Fix issues shown in Google Search Console first — that's real user data, not lab data.

---

## Quick Win Priorities

For most sites, these changes have the highest CWV impact per effort:

1. **Convert hero image to WebP and add preload** — drops LCP by 0.5-2s for most sites
2. **Add width/height to all images** — eliminates most CLS
3. **Defer third-party scripts** (Google Tag Manager, Facebook Pixel, live chat) — biggest INP win
4. **Enable server-side caching** (W3 Total Cache, WP Super Cache for WordPress) — reduces TTFB
5. **Serve fonts from your own server with font-display: swap** — eliminates font CLS
