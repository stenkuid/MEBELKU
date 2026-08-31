# PRD — Website #10: MEBELKU

**Premium Furniture Store Website**
**Architecture:** Astro + Cloudflare Pages
**Deployment:** Static-first, lightweight, visual-first, catalog + lead generation

---

# 1. Product Overview

### Brand

**MEBELKU**

### Industry

Furniture / Home Interior

### Website Type

**Furniture Catalog + Room Inspiration + Custom Inquiry**

Website berfungsi sebagai:
* furniture catalog
* room inspiration
* product discovery
* furniture specification showcase
* custom furniture inquiry
* store discovery
* WhatsApp sales channel
* local SEO platform

MVP **tidak menggunakan checkout/e-commerce penuh**.

---

# 2. Product Positioning

MEBELKU diposisikan sebagai brand furniture yang membantu pelanggan menciptakan rumah yang nyaman, fungsional, dan memiliki karakter.

### Brand Promise

> **FURNITURE FOR THE WAY YOU LIVE.**

### Main Message

> Furniture yang membuat rumah terasa lebih nyaman, fungsional, dan personal.

### Supporting Message

> Temukan furniture untuk ruang tamu, kamar, ruang makan, dan berbagai kebutuhan rumah Anda.

### Brand Personality

* warm
* modern
* elegant
* practical
* trustworthy
* approachable

---

# 3. Target Audience

## Primary — Homeowners

Mencari:
* sofa
* meja
* kursi
* lemari
* tempat tidur
* furniture ruang keluarga

## Secondary — New Home Buyers

Membutuhkan furniture untuk:
* rumah baru
* apartment
* kos premium
* villa

## Tertiary — Interior Enthusiasts

Mencari:
* desain furniture
* inspiration
* custom furniture
* matching pieces

---

# 4. Business Objectives

1. Meningkatkan product discovery.
2. Meningkatkan showroom visits.
3. Menghasilkan WhatsApp leads.
4. Menampilkan furniture secara premium.
5. Meningkatkan custom furniture inquiries.
6. Membangun brand trust.
7. Meningkatkan local SEO.

---

# 5. Primary Conversion

**Ask About Furniture**

Secondary:
* Explore Collection
* View Product
* Custom Request
* Visit Showroom
* Get Directions

---

# 6. Architecture Decision

Gunakan:
**Astro Static + Cloudflare Pages**

Data:
```text
src/data/
├── products.ts
├── categories.ts
├── collections.ts
├── inspirations.ts
├── locations.ts
└── faqs.ts
```

Tidak menggunakan D1 pada MVP.

---

# 7. Sitemap

```text
/
├── /products
├── /products/[slug]
├── /collections
├── /collections/[slug]
├── /inspiration
├── /custom
├── /showrooms
├── /about
├── /faq
├── /contact
└── /privacy
```

### P0
```text
/
├── /products
├── /products/[slug]
└── /contact
```

### P1
```text
/collections
/inspiration
/custom
/showrooms
```

---

# 8. Homepage Funnel
```text
Hero
↓
Featured Collection
↓
Shop by Room
↓
Featured Products
↓
Interior Inspiration
↓
Craftsmanship
↓
Custom Furniture
↓
Showroom
↓
Testimonials
↓
Final CTA
↓
Footer
```

---

# 9. Announcement Bar
Contoh:
> **NEW COLLECTION — DESIGNED FOR EVERYDAY LIVING**

CTA:
**Explore Collection**

---

# 10. Navbar
Desktop:
```text
MEBELKU

Products
Collections
Inspiration
Custom
Showrooms
About

                  Contact Us
```

Mobile:
```text
MEBELKU            ☰
```

Primary CTA:
**Contact Us**

---

# 11. Hero Section
### Headline
> **MAKE ROOM
> FOR BETTER LIVING.**

### Supporting Copy
> Thoughtfully designed furniture for spaces that feel comfortable, personal, and made to live in.

CTA:
**Explore Furniture**

Secondary:
**View Collection**

---

# 12. Hero Visual
Visual:
* elegant living room
* sofa
* coffee table
* natural materials
* warm lighting
* modern interior

Style:
**premium editorial interior photography**

Tidak menggunakan render 3D generik jika photography tersedia.

---

# 13. Featured Collection
Headline:
> **DESIGNED TO LIVE WITH**

Featured collection:
```text
Living Room
Dining
Bedroom
Workspace
```

Collection card:
```text
[IMAGE]

Living Collection

Comfort-focused pieces
for everyday spaces.

[Explore]
```

---

# 14. Shop by Room
Headline:
> **FURNITURE FOR EVERY ROOM**

Rooms:
```text
Living Room
Bedroom
Dining Room
Home Office
Outdoor
Storage
```

Card menggunakan large image.

---

# 15. Product Listing
URL:
```text
/products
```

Header:
> **FIND YOUR PIECE**

Filter:
```text
Room
Category
Material
Color
Price
Availability
```

---

# 16. Product Card
```text
[IMAGE]

Oak Dining Table

Solid wood
180 cm

Rp X.XXX.XXX

[View Product]
```

Product card:
* image
* name
* short descriptor
* dimensions
* price
* badge
* availability

---

# 17. Product Detail
URL:
```text
/products/[slug]
```

Layout:
```text
Gallery
↓
Product Name
↓
Price
↓
Description
↓
Dimensions
↓
Materials
↓
Colors / Finishes
↓
Features
↓
Availability
↓
Delivery
↓
Inquiry CTA
```

---

# 18. Product Gallery
Foto:
* front
* side
* detail
* material
* room context
* dimensions jika tersedia

Desktop:
```text
Thumbnail rail
+
Large image
```

Mobile:
Large image + thumbnails.

Gunakan lightweight implementation.

---

# 19. Product Information
Contoh:
> **Oak Dining Table**

```text
Price
Rp X.XXX.XXX

Material
Oak Wood

Dimensions
180 × 90 × 75 cm

Color
Natural Oak

Availability
Available
```

---

# 20. Specifications
Format:

| Specification | Value |
| --- | --- |
| Material | Oak Wood |
| Width | 180 cm |
| Depth | 90 cm |
| Height | 75 cm |
| Finish | Natural |
| Seating | 6 persons |

Data harus sesuai produk aktual.

---

# 21. Material Story
Headline:
> **MADE WITH MATERIALS THAT MATTER**

Jika material tersedia:
* solid wood
* veneer
* fabric
* leather
* metal
* engineered wood

Jelaskan karakter material secara sederhana.

Hindari klaim sustainability tanpa bukti.

---

# 22. Color & Finish
Headline:
> **CHOOSE YOUR FINISH**

Contoh:
```text
Natural Oak
Walnut
Dark Brown
Black
Cream
```

Jika produk memiliki variasi, setiap opsi harus jelas.

Jika variasi tidak tersedia, jangan membuat selector palsu.

---

# 23. Product Inquiry
Headline:
> **INTERESTED IN THIS PIECE?**

CTA:
**Ask About This Furniture**

WhatsApp:
> Halo MEBELKU, saya tertarik dengan [Product Name]. Mohon informasi harga, ketersediaan, dan detail produk.

---

# 24. Delivery Information
Section:
> **DELIVERY & SERVICE**

Informasi:
* delivery area
* delivery estimate
* installation
* showroom pickup jika tersedia

Jangan menampilkan estimasi waktu jika belum memiliki policy operasional.

---

# 25. Featured Products
Headline:
> **CUSTOMER FAVORITES**

Tampilkan:
4–8 products.

Prioritas:
* best sellers
* popular products
* signature pieces

Hanya gunakan label berdasarkan data aktual.

---

# 26. Interior Inspiration
Headline:
> **SEE IT IN A SPACE**

Room categories:
```text
Warm Minimal
Modern
Japandi
Contemporary
Classic
Industrial
```

Card:
```text
[ROOM IMAGE]

Warm Minimal Living Room

[Explore Space]
```

---

# 27. Inspiration Detail
URL:
```text
/inspiration/[slug]
```

Isi:
* hero room image
* design concept
* featured colors
* featured furniture
* styling tips
* related products

Tujuan:
```text
Inspiration
↓
Product
↓
Inquiry
```

---

# 28. Collection System
Headline:
> **EXPLORE OUR COLLECTIONS**

Contoh:
### Everyday Living
Furniture untuk penggunaan sehari-hari.

### Modern Comfort
Bentuk modern dengan focus kenyamanan.

### Natural Home
Material dan warna natural.

### Small Space
Furniture untuk ruang terbatas.

---

# 29. Collection Detail
URL:
```text
/collections/[slug]
```

Isi:
* collection hero
* story
* design principles
* product grid
* related inspiration

---

# 30. Custom Furniture
MEBELKU memiliki opportunity untuk custom furniture.

Headline:
> **HAVE SOMETHING ELSE IN MIND?**

Copy:
> Tell us what you need. Our team can discuss dimensions, materials, finishes, and design possibilities.

CTA:
**Request Custom Furniture**

---

# 31. Custom Inquiry Flow
MVP:
```text
Custom Page
↓
Customer describes project
↓
WhatsApp
↓
MEBELKU Team
↓
Discussion
↓
Quotation
```

Tidak membangun quotation engine.

---

# 32. Custom Request Information
Pre-filled WhatsApp message:
> Halo MEBELKU, saya ingin konsultasi custom furniture. Saya membutuhkan [jenis furniture] dengan ukuran sekitar [ukuran] untuk [ruangan].

Customer dapat melanjutkan detail melalui WhatsApp.

---

# 33. Craftsmanship Section
Headline:
> **DETAILS MAKE THE DIFFERENCE**

Process:
```text
DESIGN
↓
MATERIAL
↓
CRAFT
↓
FINISH
↓
DELIVER
```

Tujuan:
Meningkatkan perceived value.

---

# 34. Quality Section
Headline:
> **BUILT FOR REAL LIFE**

Benefits:
### Thoughtful Design
Furniture dirancang dengan mempertimbangkan fungsi.

### Quality Materials
Material dijelaskan secara transparan.

### Careful Finishing
Detail finishing menjadi bagian dari proses.

### Service Support
Tim membantu pelanggan sebelum dan sesudah pembelian.

---

# 35. Showroom Section
Headline:
> **COME SEE IT FOR YOURSELF**

Card:
```text
MEBELKU SHOWROOM

Jl. Example No. 123
Pekanbaru

Open Today
09:00 – 21:00

[Get Directions]
[Contact]
```

---

# 36. Showroom Locator
Jika multi-location:
```text
Pekanbaru
Dumai
Padang
Medan
```

Search/filter sederhana.

Map embed tidak wajib.

Prioritas:
**Get Directions**

---

# 37. Testimonials
Headline:
> **MADE FOR HOMES. LOVED BY PEOPLE.**

3 testimonials.

Contoh:
```text
★★★★★

"Furniturenya bagus dan
sesuai dengan foto."

— Customer
```

Production menggunakan review aktual.

---

# 38. FAQ

Headline:
> **FURNITURE SHOPPING FAQ**

Pertanyaan:
* **Apakah bisa kustomisasi ukuran?** Ya, sebagian besar furniture kami dapat dipesan custom.
* **Bagaimana dengan pengiriman?** Kami menyediakan pengiriman dan instalasi ke area jangkauan kami.
* **Apakah ada garansi?** Informasi garansi tertera di masing-masing produk atau tanyakan langsung ke tim sales.
* **Apakah bisa melihat produk langsung?** Ya, silakan kunjungi showroom MEBELKU terdekat.
* **Berapa lama proses pengerjaan custom?** Biasanya memakan waktu 2–4 minggu tergantung kerumitan.

---

# 39. Final CTA

Headline:
> **READY TO BUILD YOUR SPACE?**

Copy:
> Explore our collections, consult custom requests, or visit our showroom.

CTA:
**Contact MEBELKU**

Secondary:
**Explore Products**

---

# 40. Footer

```text
MEBELKU

Furniture for the way you live.

PRODUCTS
All Products
Living Room
Dining Room
Bedroom
Home Office

DISCOVER
Collections
Inspiration
Custom Furniture

COMPANY
About
Showrooms
FAQ
Contact

FOLLOW
Instagram
Facebook
Pinterest

CONTACT
WhatsApp
Phone
Email

© 2026 MEBELKU
Privacy Policy | Terms
```

---

# 41. Visual Design Direction

MEBELKU harus terasa seperti **premium interior design & furniture brand**.

### Style
* warm
* modern
* editorial
* sophisticated
* inspiring
* clean

Visual hierarchy:
**Interior photography > Material story > Specifications > Technical info**

Avoid:
* corporate SaaS template
* neon colors
* excessive shadows
* flash sales appearance
* glassmorphism

---

# 42. Color System

Recommended:

```text
Warm Charcoal
#1C1A17

Muted Sand
#E5DDD3

Bone White
#F9F6F0

Soft Terracotta
#B86B53

Forest Green
#3E4E42

White
#FFFFFF
```

Primary background:
**Bone White / Muted Sand**

Accent:
**Soft Terracotta / Forest Green**

Typography:
**Warm Charcoal**

---

# 43. Typography

### Display
**Cormorant Garamond / Playfair Display**

Elegant serif display character.

### Body
**Inter / Manrope**

### Scale
Hero:
```text
64–88px desktop
42–52px mobile
```

H2:
```text
42–56px desktop
30–38px mobile
```

Body:
```text
16–18px
```

---

# 44. UI Components

```text
AnnouncementBar
Navbar
MobileMenu
Button
Hero
CollectionCard
ProductCard
ProductGrid
ProductFilter
ProductGallery
ProductSpecs
InspirationCard
CraftsmanshipSteps
StoreCard
TestimonialCard
FAQ
Footer
```

---

# 45. Product Data Model

```typescript
{
  id: string,
  slug: string,
  name: string,
  category: string,
  collection?: string,
  description: string,
  price: number,
  currency: "IDR",
  material: string,
  dimensions: {
    width: number,
    depth: number,
    height: number,
    unit: "cm"
  },
  colors: string[],
  features: string[],
  images: string[],
  availability: "available" | "backorder" | "discontinued",
  featured: boolean,
  publishedAt: string
}
```

---

# 46. Category Data Model

```typescript
{
  id: string,
  slug: string,
  name: string,
  description: string,
  image: string
}
```

---

# 47. Search Strategy

Static client-side search.

Fields:
* name
* category
* material
* description

---

# 48. Filter Strategy

Filter:
* category
* material
* color
* price
* availability

---

# 49. Local SEO

Keywords:
```text
toko mebel [city]
toko furniture [city]
furniture minimalis [city]
sofa minimalis [city]
meja makan kayu [city]
custom furniture [city]
showroom mebel terdekat
```

---

# 50. Product SEO

Title:
> Oak Dining Table Minimalis — Harga & Spesifikasi | MEBELKU

Description:
> Lihat detail Oak Dining Table minimalis dari bahan solid wood. Hubungi MEBELKU untuk ketersediaan dan pengiriman.

---

# 51. Structured Data

Implement:
* Organization
* LocalBusiness
* Product
* BreadcrumbList

---

# 52. Technical SEO

Wajib:
* sitemap
* robots
* canonical
* Open Graph
* metadata
* breadcrumbs
* semantic HTML
* image alt text

---

# 53. Image Strategy

High-quality interior images.

Rules:
* AVIF/WebP
* responsive image loading
* explicit width/height
* lazy loading below fold
* preload hero

---

# 54. Performance

Target:
* Lighthouse Performance: 90+
* Core Web Vitals optimized

---

# 55. JavaScript Policy

Minimal JavaScript:
* mobile menu
* search
* filtering
* gallery

---

# 56. Custom Furniture Order Flow / WhatsApp CTA

Customer journey:
```text
Custom Furniture Page
       ↓
WhatsApp Pre-filled message
       ↓
MEBELKU Custom Specialist
```

---

# 57. Analytics

Cloudflare Web Analytics.

Track:
* Product View
* Custom Inquiry Click
* Showroom Location Click
* WhatsApp Click

---

# 58. Accessibility

Wajib:
* WCAG 2.2 AA compliant
* keyboard navigation
* focus states
* color contrast
* image alt tags

---

# 59. Security

Rules:
* HTTPS only
* validate external URLs
* dependency audit

---

# 60. Cloudflare Architecture

```text
Visitor
   ↓
Cloudflare CDN
   ↓
Cloudflare Pages
   ↓
Astro Static
```

No database/workers required on MVP.

---

# 61. Bundle Requirement

* target bundle size under 3 MiB compressed.
* static generation focus.

---

# 62. Multilingual

* Indonesian + English
* Dictionary translation.

---

# 63. Out of Scope

* e-commerce payment
* custom shopping cart
* client accounts
* inventory management database
* D1 integration

---

# 64. Future Expansion

* custom quotation calculators
* AR visualizers
* checkout pipeline

---

# 65. Definition of Done

* [ ] Premium furniture branding visual
* [ ] Product catalog operational
* [ ] Custom request WhatsApp generator tested
* [ ] SEO schemas configured
* [ ] Performance audits passed
* [ ] Bundle within target limits
* [ ] Deployment confirmed

---

# 66. Implementation Priority

* Phase 1: Astro configuration
* Phase 2: Catalog setup
* Phase 3: Custom request system
* Phase 4: SEO metadata & Schema
* Phase 5: Build optimization

---

# 67. Final Product Direction

MEBELKU didesain sebagai **digital storefront premium** yang mempertemukan keindahan furnitur dengan kebutuhan fungsional rumah secara visual-first.

**PRD Website #10 — MEBELKU selesai.**
