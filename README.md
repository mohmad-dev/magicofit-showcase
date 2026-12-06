# MagicOFit — Bilingual Sports E-Commerce Platform (Engineering Showcase)

> **Note:** This repository is a public **engineering & architecture showcase** documenting the platform design, multi-channel order workflows, and visual previews.

**Status:** Live Storefront Deployed (`www.magicofit.shop`) with Per-Size Inventory, Branch Pickup, and WhatsApp Order Confirmation Suite in final pre-release rollout  
**Live Storefront:** [magicofit.shop](https://www.magicofit.shop/en)

---

## Business Problem
A regional sports apparel and equipment retailer in Beni Suef, Egypt previously managed orders manually across social DMs and WhatsApp—resulting in:
- Frequent overselling caused by the lack of **per-size real-time inventory tracking**.
- Manual calculation errors across **27 Egyptian governorate shipping rates**, free local Beni Suef delivery & inspection, and physical store pickup.
- High Cash-on-Delivery (COD) cancellation rates without a structured way to verify **prepaid shipping deposits** (InstaPay / Vodafone Cash) inside the order dashboard.

---

## System Architecture

```mermaid
flowchart TB
  C["Storefront Visitors (Next.js 16 RTL/LTR)"] -->|"Store APIs + x-publishable-api-key"| M["Medusa v2 Backend (2.14.1)"]
  A["Store Owner (Medusa Admin Widget)"] --> M
  M --> INV["Inventory & Stock Location Modules"]
  M --> ORD["Orders & HMAC Confirmation Service"]
  ORD -->|"WHATSAPP_PROVIDER=cloud | evolution"| WA["WhatsApp (Meta Cloud / Evolution API)"]
  WA -->|"Interactive Button Webhook"| M
  M --> DB[("PostgreSQL 16 & S3/R2 Storage")]
```

> View all 6 detailed Mermaid diagrams (Architecture, User Flow, Order Confirmation Sequence, Shipping Decision Tree, State Machine, and ER Data Model) in [docs/ARCHITECTURE_DIAGRAMS.md](docs/ARCHITECTURE_DIAGRAMS.md).

---

## Key Engineering Highlights
- **Per-Size Real Inventory (`Inventory + Stock Location`):** Connected storefront variant selectors (`SizeSelector`) directly to Medusa v2 `inventory_quantity`, auto-selecting the first in-stock size, disabling zero-stock sizes, and clamping cart quantities to actual warehouse counts.
- **Regional Shipping & Free Beni Suef Fulfillment:** Configured dynamic shipping across Egyptian governorates alongside **0 EGP Store Pickup** (`store-pickup`) and **0 EGP Free Delivery & Inspection inside Beni Suef** (`beni-suef`).
- **HMAC-Signed Order Confirmation & Receipt Proof Flow:** Generated tamper-proof `/orders/confirm/[token]` links (`HMAC-SHA256` with `timingSafeEqual`) allowing customers to confirm orders immediately after checkout or from WhatsApp, view exact shipping fees, copy InstaPay/Vodafone Cash details, and upload transfer receipt images (`<= 5MB`).
- **Dual WhatsApp Provider Architecture (`cloud` | `evolution`):** Built an adapter supporting both **Meta WhatsApp Cloud API** (with approved templates, interactive `confirm`/`cancel` reply buttons, and `/webhooks/whatsapp` verification/handling) and **Evolution API**, switchable via a single environment variable.
- **Custom Medusa Admin Order Widget:** Built a native admin panel widget (`order.details.side.before`) displaying confirmation badges, shipping fee proof, uploaded receipt previews, 1-click customer `wa.me` chat links, and manual status overrides.
- **Bilingual Storefront Identity (Arabic RTL / English LTR):** Engineered a responsive Next.js 16 + Tailwind CSS v4 storefront with pure white canvas, `#F5F5F5` studio product cards, hover image swaps, and full RTL/LTR parity.

---

## Visual Previews (Desktop & Mobile)

### 01 // Athletic Storefront & Homepage
![MagicOFit Homepage Showcase](docs/images/showcase_01_homepage_en.png)

### 02 // Sportswear Catalog & Filtering Hub
![MagicOFit Catalog Showcase](docs/images/showcase_02_catalog_en.png)

### 03 // Live Per-Size Inventory & Product Experience
![MagicOFit Product Inventory Showcase](docs/images/showcase_03_product_inventory_en.png)

### 04 // Mobile Commerce & Order Confirmation Flow
![MagicOFit Mobile Commerce & Confirmation](docs/images/showcase_04_mobile_en.png)

---

## Tech Stack
`Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS v4` · `Zustand` · `next-intl` · `Medusa v2` · `Medusa Admin SDK` · `PostgreSQL 16` · `Redis 7` · `Meta WhatsApp Cloud API` · `Evolution API` · `Docker` · `S3 / Cloudflare R2` · `Vercel`
