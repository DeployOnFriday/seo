# Schema Markup / Structured Data Reference

## What is Schema and Why It Matters

Schema markup (structured data) is code you add to pages to help Google understand your content with precision. It enables **Rich Results** in SERPs — star ratings, FAQs, prices, breadcrumbs, event dates — which dramatically increase click-through rates.

Always use **JSON-LD format** (Google's preferred method). Place in `<head>` or just before `</body>`.

---

## Schema Types by Page

### Article / Blog Post

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Your Article Title Here",
  "description": "Brief description of the article in 150-160 characters.",
  "image": "https://yourdomain.com/images/article-image.jpg",
  "author": {
    "@type": "Person",
    "name": "Author Full Name",
    "url": "https://yourdomain.com/author/name/",
    "sameAs": ["https://linkedin.com/in/name", "https://twitter.com/name"]
  },
  "publisher": {
    "@type": "Organization",
    "name": "Your Brand Name",
    "logo": {
      "@type": "ImageObject",
      "url": "https://yourdomain.com/logo.png"
    }
  },
  "datePublished": "2024-01-15T08:00:00+05:30",
  "dateModified": "2024-03-01T10:00:00+05:30",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://yourdomain.com/your-article-slug/"
  }
}
</script>
```

### FAQ Page (Most High-Impact for Visibility)

FAQ schema can double the size of your search result. Add to any page with Q&A content.

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is the return policy?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We accept returns within 30 days of purchase. Items must be unused and in original packaging. Contact support@example.com to initiate a return."
      }
    },
    {
      "@type": "Question",
      "name": "Do you offer free shipping?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, we offer free shipping on all orders above ₹999 across India. Standard delivery takes 3-5 business days."
      }
    }
  ]
}
</script>
```

**Rules for FAQ schema:**
- Questions and answers must actually appear on the page (visible to users)
- Don't use for promotional content or redirect to other pages
- Google shows max 2-3 FAQs in search results even if you include more
- Answer length: 50-300 words per answer (too short = less useful, too long = Google may not show)

### Product Page

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Classic Leather Bifold Wallet – Brown",
  "image": [
    "https://yourdomain.com/images/wallet-front.jpg",
    "https://yourdomain.com/images/wallet-open.jpg"
  ],
  "description": "Handcrafted genuine leather bifold wallet with 6 card slots, 2 cash compartments, and RFID blocking.",
  "sku": "WALLET-BRN-001",
  "mpn": "WLT001",
  "brand": {
    "@type": "Brand",
    "name": "Your Brand Name"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://yourdomain.com/products/leather-bifold-wallet-brown/",
    "priceCurrency": "INR",
    "price": "1499",
    "priceValidUntil": "2024-12-31",
    "itemCondition": "https://schema.org/NewCondition",
    "availability": "https://schema.org/InStock",
    "seller": {
      "@type": "Organization",
      "name": "Your Brand Name"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.7",
    "reviewCount": "238"
  }
}
</script>
```

### Local Business

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Business Name",
  "image": "https://yourdomain.com/images/storefront.jpg",
  "@id": "https://yourdomain.com",
  "url": "https://yourdomain.com",
  "telephone": "+91-141-XXXXXXX",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main Street, Sector 4",
    "addressLocality": "Jaipur",
    "addressRegion": "Rajasthan",
    "postalCode": "302001",
    "addressCountry": "IN"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 26.9124,
    "longitude": 75.7873
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "09:00",
      "closes": "19:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Saturday",
      "opens": "10:00",
      "closes": "17:00"
    }
  ],
  "sameAs": [
    "https://www.facebook.com/yourbusiness",
    "https://www.instagram.com/yourbusiness",
    "https://g.page/yourbusiness"
  ]
}
</script>
```

### Breadcrumb (Add to ALL interior pages)

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://yourdomain.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Men's Shoes",
      "item": "https://yourdomain.com/mens-shoes/"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Running Shoes",
      "item": "https://yourdomain.com/mens-shoes/running/"
    }
  ]
}
</script>
```

### HowTo Schema

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to Change a Flat Tyre",
  "description": "Step-by-step guide to safely changing a flat tyre on the roadside.",
  "totalTime": "PT30M",
  "tool": [
    {"@type": "HowToTool", "name": "Spare tyre"},
    {"@type": "HowToTool", "name": "Lug wrench"},
    {"@type": "HowToTool", "name": "Car jack"}
  ],
  "step": [
    {
      "@type": "HowToStep",
      "position": "1",
      "name": "Loosen the lug nuts",
      "text": "Before jacking up the car, use the lug wrench to loosen each lug nut by turning counterclockwise. Don't remove them yet — just break the resistance."
    },
    {
      "@type": "HowToStep",
      "position": "2",
      "name": "Jack up the vehicle",
      "text": "Place the jack under the vehicle's jack point (check your manual) and raise it until the flat tyre is 15cm off the ground."
    }
  ]
}
</script>
```

### Organization (Add to Homepage)

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Your Company Name",
  "url": "https://yourdomain.com",
  "logo": "https://yourdomain.com/logo.png",
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+91-XXXXXXXXXX",
    "contactType": "customer service",
    "areaServed": "IN",
    "availableLanguage": ["English", "Hindi"]
  },
  "sameAs": [
    "https://www.facebook.com/yourbrand",
    "https://www.instagram.com/yourbrand",
    "https://www.linkedin.com/company/yourbrand",
    "https://twitter.com/yourbrand"
  ]
}
</script>
```

---

## Schema Validation

Always test schema before deploying:

1. **Google Rich Results Test**: https://search.google.com/test/rich-results
   - Tests if your page is eligible for rich results
   - Shows detected schema and any errors/warnings

2. **Schema.org Validator**: https://validator.schema.org/
   - Validates schema against official spec
   - More comprehensive than Google's tool

3. **Google Search Console** → Enhancements section
   - Shows rich result performance after deployment
   - Reports errors across entire site

---

## Common Schema Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Marking up content not visible on page | Manual penalty | Only mark up content that appears to users |
| Rating schema on your own reviews | Violates guidelines | Only aggregate third-party reviews |
| Missing required properties | No rich result | Check Google's docs for required vs recommended |
| Wrong datePublished format | Invalid | Use ISO 8601: "2024-01-15T08:00:00+05:30" |
| Wrong price currency | Invalid | Use ISO 4217 codes: "INR", "USD", "EUR" |
| Schema on 404/redirected pages | Wasted markup | Only add schema to 200-status pages |
| Duplicate schema types | Confusing | One schema block per type per page |
| Using Microdata instead of JSON-LD | Harder to maintain | Migrate to JSON-LD |

---

## Schema Priority by Site Type

**E-commerce**: Product + AggregateRating + BreadcrumbList + Organization on homepage
**Blog/Media**: Article + FAQPage + BreadcrumbList + Organization
**Local business**: LocalBusiness + FAQPage + BreadcrumbList
**SaaS/Software**: SoftwareApplication + FAQPage + Organization
**Restaurant**: Restaurant + Menu + FAQPage
**Event business**: Event + Organization
