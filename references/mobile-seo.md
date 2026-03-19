# Mobile SEO Reference

## Why Mobile SEO is Critical

Since 2019, Google uses **mobile-first indexing** — it crawls and indexes the mobile version of your site first. If your mobile experience is poor, your rankings suffer for ALL users, including desktop.

**India-specific reality**: Over 75% of Indian internet users browse on mobile. Mobile SEO is not optional.

---

## Mobile-First Indexing Requirements

Google's mobile crawler (Googlebot Smartphone) must be able to:
- Access all content (text, images, video)
- Render all CSS and JavaScript
- See the same primary content as desktop users

**Common failures:**
- Content hidden behind "tap to expand" on mobile but visible on desktop — Google may not count it
- Images served only via JavaScript that Googlebot can't render
- Different content served to mobile vs desktop (cloaking risk)
- Mobile version showing less content than desktop version

**Verify mobile indexing:**
Google Search Console → Settings → Crawl Stats → confirm "Googlebot Smartphone" is the primary crawler.

---

## Responsive Design (Required)

Use CSS media queries so one URL serves all devices:

```css
/* Mobile first approach */
.container { width: 100%; padding: 16px; }

/* Tablet */
@media (min-width: 768px) {
  .container { max-width: 768px; margin: 0 auto; }
}

/* Desktop */
@media (min-width: 1200px) {
  .container { max-width: 1200px; }
}
```

**Viewport meta tag** — required on every page:
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
Without this, mobile browsers render at desktop width and shrink it — terrible UX.

**Never use separate mobile subdomain** (m.yoursite.com) unless absolutely necessary — it creates duplicate content, splits link equity, and is harder to maintain. Responsive is always preferred.

---

## Mobile Usability Requirements

Google's Mobile Usability report (Search Console → Experience → Mobile Usability) checks:

### 1. Font Size
Minimum 16px for body text on mobile. Anything smaller forces users to pinch-zoom.
```css
body { font-size: 16px; line-height: 1.6; }
```

### 2. Tap Target Size
Buttons, links, and interactive elements must be at least 48×48px with 8px gap between targets.
```css
button, a, input[type="submit"] {
  min-height: 48px;
  min-width: 48px;
  padding: 12px 16px;
}
```

### 3. No Horizontal Scrolling
Content must not exceed screen width:
```css
*, *::before, *::after { box-sizing: border-box; }
img, video, iframe { max-width: 100%; height: auto; }
```

### 4. No Flash or Unsupported Plugins
Flash is dead. Never use it.

### 5. Interstitials
Avoid full-page interstitials (popups) on mobile that cover content immediately after clicking from search results. Google penalizes this.
- ✅ Allowed: Cookie consent banners, age verification, login walls for private content
- ❌ Not allowed: Promotional popups that cover main content before user has read it

---

## Mobile Page Speed

Mobile users are often on slower connections. Target:
- LCP (Largest Contentful Paint): under 2.5s on 4G
- Total page weight: under 1MB for mobile
- First Contentful Paint: under 1.8s

**Mobile-specific speed optimizations:**

### Serve smaller images on mobile
```html
<picture>
  <source media="(max-width: 768px)" srcset="image-mobile.webp">
  <source media="(min-width: 769px)" srcset="image-desktop.webp">
  <img src="image-desktop.webp" alt="Description">
</picture>
```

### Defer non-critical resources
```html
<!-- Fonts: preload only what's used above fold -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>

<!-- Non-critical CSS: load after render -->
<link rel="stylesheet" href="non-critical.css" media="print" onload="this.media='all'">
```

### AMP (Accelerated Mobile Pages)
AMP is now less critical after Core Web Vitals replaced the AMP carousel requirement. Only consider AMP for news publishers. For most sites, optimized responsive HTML outperforms AMP and is far easier to maintain.

---

## Mobile Content Considerations

### Content parity
Mobile content = Desktop content. Don't hide content in collapsed sections just to save space — Google may not weight it fully.

### Navigation
- Hamburger menu is fine but ensure it's accessible via keyboard
- Keep mobile navigation shallow (max 2 levels)
- Sticky header with logo + key CTA recommended

### Forms on mobile
```html
<!-- Use correct input types for better mobile keyboard -->
<input type="email" ...>    <!-- shows email keyboard -->
<input type="tel" ...>      <!-- shows number keyboard -->
<input type="number" ...>   <!-- shows number keyboard -->
<input type="search" ...>   <!-- shows search keyboard with 'Go' button -->

<!-- Autocomplete helps mobile users -->
<input type="text" autocomplete="name">
<input type="email" autocomplete="email">
<input type="tel" autocomplete="tel">
```

### Click-to-call
For local businesses, make phone numbers tappable:
```html
<a href="tel:+911414XXXXXX">+91 141 4XXXXXX</a>
```

---

## Mobile SEO Audit Checklist

```
RENDERING
[ ] Viewport meta tag on every page
[ ] Responsive design (no m.subdomain)
[ ] Same primary content on mobile and desktop
[ ] No mobile-only redirect issues

USABILITY (check in GSC Mobile Usability)
[ ] Font size minimum 16px
[ ] Tap targets minimum 48x48px
[ ] No horizontal scrolling
[ ] No intrusive interstitials
[ ] No Flash content

SPEED
[ ] LCP under 2.5s on mobile (test in PageSpeed Insights)
[ ] Images served in correct size for mobile viewport
[ ] Critical CSS inlined or preloaded
[ ] Non-critical JS deferred
[ ] Total page weight under 1MB for mobile

CONTENT
[ ] No content hidden exclusively for mobile
[ ] Forms use correct input types
[ ] Phone numbers are tappable links
[ ] Navigation accessible on small screens

TESTING TOOLS
[ ] Google Mobile-Friendly Test (search.google.com/test/mobile-friendly)
[ ] PageSpeed Insights mobile score (pagespeed.web.dev)
[ ] GSC Mobile Usability report — zero errors
[ ] Real device testing on Android + iOS
```
