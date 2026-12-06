# MagicOFit — System Architecture & Design Diagrams

Full engineering diagrams covering system topology, storefront user journeys, WhatsApp & web order confirmation sequences, regional shipping rules, confirmation state transitions, and the domain data model.

---

## 1. System Architecture

```mermaid
flowchart TB
  subgraph Client["Client Layer (Desktop & Mobile RTL/LTR)"]
    CustomerBrowser["Customer Browser (Arabic RTL / English LTR)"]
    AdminBrowser["Admin Dashboard (/app)"]
  end

  subgraph Storefront["Storefront — Next.js 16 (App Router)"]
    NextPages["Storefront Pages (/shop, /products, /checkout, /orders/confirm)"]
    ZustandStore["Client State (Cart & Wishlist - Zustand)"]
    CheckoutAction["Server Action (actions/checkout.ts)"]
  end

  subgraph Backend["Backend — Medusa v2 (2.14.1)"]
    StoreAPI["Store APIs (/store/carts, /store/products, /store/order-confirmation/*)"]
    AdminAPI["Admin APIs & Custom Widget (/admin/orders/:id/confirmation-status)"]
    WebhookAPI["WhatsApp Webhook (/webhooks/whatsapp)"]
    OrderSubscriber["Order Subscriber (order-placed.ts)"]
    WhatsAppRouter["Dual WhatsApp Provider (cloud | evolution)"]
    MedusaModules["Medusa Core Modules (Order, Inventory, Stock Location, Fulfillment, File)"]
  end

  subgraph Storage["Persistence & Object Storage"]
    Postgres[("PostgreSQL 16")]
    Redis[("Redis 7 (Production Event Bus)")]
    ObjectStorage[("S3 / Cloudflare R2 / Local Static")]
  end

  subgraph External["External Integrations"]
    MetaCloud["Meta WhatsApp Cloud API (Graph API v21.0)"]
    EvolutionAPI["Evolution API (WhatsApp Web Gateway)"]
    GoogleAuth["Google OAuth"]
  end

  CustomerBrowser --> NextPages
  NextPages --> ZustandStore
  NextPages --> CheckoutAction
  CheckoutAction --> StoreAPI
  CustomerBrowser -->|"GET/POST + x-publishable-api-key"| StoreAPI
  AdminBrowser --> AdminAPI

  StoreAPI --> MedusaModules
  AdminAPI --> MedusaModules
  WebhookAPI --> MedusaModules
  MedusaModules --> OrderSubscriber
  OrderSubscriber --> WhatsAppRouter

  WhatsAppRouter -->|"WHATSAPP_PROVIDER=cloud"| MetaCloud
  WhatsAppRouter -->|"WHATSAPP_PROVIDER=evolution"| EvolutionAPI
  MetaCloud -->|"Interactive Replies (confirm / cancel)"| WebhookAPI
  StoreAPI --> GoogleAuth

  MedusaModules --> Postgres
  MedusaModules --> Redis
  MedusaModules --> ObjectStorage
```

---

## 2. Storefront Information Architecture & User Flow

```mermaid
flowchart LR
  Home["Home (/en | /ar)"] --> Shop["Shop Catalog (/shop)"]
  Home --> Categories["Categories (/categories)"]
  Home --> Collections["Collections (/collection/[handle])"]
  Home --> Search["Search (/search)"]
  Home --> StaticPages["About / Shipping / Returns / FAQ / Contact"]

  Shop --> Product["Product Detail (/products/[handle])"]
  Categories --> Product
  Collections --> Product
  Search --> Product

  Product -->|"Real-time Per-Size Inventory (SizeSelector)"| Cart["Cart (/cart)"]
  Product -->|"Buy It Now"| Checkout["Checkout (/checkout)"]
  Cart --> Checkout

  Checkout -->|"Beni Suef Branch Pickup (0 EGP)"| PlaceOrder["Create Order in Medusa"]
  Checkout -->|"Beni Suef Home Delivery & Inspection (0 EGP)"| PlaceOrder
  Checkout -->|"Other Governorates (Dynamic Rate)"| PlaceOrder

  PlaceOrder --> Success["Order Success (/checkout/success)"]
  Success -->|"Direct Confirm CTA (confirmToken)"| ConfirmPage["Order Confirmation & Receipt Upload (/orders/confirm/[token])"]
```

---

## 3. End-to-End Order, Shipping & Confirmation Sequence

```mermaid
sequenceDiagram
  autonumber
  actor Customer
  participant Next as Next.js Storefront
  participant Medusa as Medusa v2 Backend
  participant DB as PostgreSQL & File Storage
  participant WA as WhatsApp (Meta Cloud / Evolution)
  actor Owner as Store Owner (Admin)

  Customer->>Next: Select available size & submit checkout
  Next->>Medusa: POST /store/carts + line-items + shipping-methods + complete
  Medusa->>DB: Persist Order & reserve Inventory
  Medusa-->>Next: orderId

  Next->>Medusa: POST /store/order-confirmation/link (order_id + phone)
  Medusa-->>Next: Signed HMAC-SHA256 token
  Next-->>Customer: Render /checkout/success with "Confirm Order Now" CTA

  Medusa->>WA: order-placed subscriber sends order summary + confirmUrl (+ interactive buttons on Cloud)
  WA-->>Customer: WhatsApp confirmation message

  alt Web Confirmation Flow (/orders/confirm/[token])
    Customer->>Medusa: GET /store/order-confirmation/:token
    Customer->>Medusa: POST /store/order-confirmation/:token (confirm + transfer ref + receipt <= 5MB)
    Medusa->>DB: Upload receipt (Modules.FILE) & update order.metadata
  else WhatsApp Interactive Button Flow (Meta Cloud Webhook)
    Customer->>WA: Tap confirm:orderId or cancel:orderId
    WA->>Medusa: POST /webhooks/whatsapp (verify customer phone)
    Medusa->>DB: Update order.metadata.confirmation_status
  end

  Medusa->>WA: Send owner alert (owner_order_confirmed / cancelled + wa.me link)
  WA-->>Owner: Instant WhatsApp notification
  Owner->>Medusa: Inspect receipt & manage status via Admin Widget
```

---

## 4. Shipping Pricing & Confirmation Decision Tree

```mermaid
flowchart TD
  Start["New Order at Checkout"] --> CheckPickup{"Did customer choose Store Pickup?"}

  CheckPickup -->|"Yes (delivery_method = pickup)"| PickupFree["Free Branch Pickup: 0 EGP (code: store-pickup)"]
  CheckPickup -->|"No (delivery_method = delivery)"| CheckCity{"Is shipping city Beni Suef?"}

  CheckCity -->|"Yes (free_beni_suef_delivery = true)"| BeniSuefFree["Free Delivery & Inspection: 0 EGP (code: beni-suef)"]
  CheckCity -->|"No (Other Governorate)"| GovFee["Apply Governorate Shipping Fee (shippingAmount > 0)"]

  PickupFree --> ConfirmNoPay["Confirmation / WhatsApp: Direct confirmation without upfront transfer"]
  BeniSuefFree --> ConfirmNoPay
  GovFee --> ConfirmWithProof["Confirmation / WhatsApp: Show InstaPay & Vodafone Cash + Upload Receipt"]
```

---

## 5. Order Confirmation State Machine

```mermaid
stateDiagram-v2
  [*] --> pending : Order Created (order.placed)

  pending --> confirmed : Customer confirms via /orders/confirm/:token
  pending --> confirmed : Customer taps Confirm in WhatsApp (/webhooks/whatsapp)
  pending --> confirmed : Admin manually marks Confirmed (/admin/orders/:id/confirmation-status)

  pending --> cancelled : Customer cancels via web or WhatsApp button
  pending --> cancelled : Admin manually marks Cancelled

  confirmed --> pending : Admin resets status to Pending
  cancelled --> pending : Admin reopens order to Pending
  confirmed --> cancelled : Admin overrides to Cancelled
```

---

## 6. Domain Data & Module Relationships

```mermaid
erDiagram
  PRODUCT ||--o{ PRODUCT_VARIANT : "has sizes / variants"
  PRODUCT_VARIANT ||--|| INVENTORY_ITEM : "tracks inventory"
  INVENTORY_ITEM ||--o{ INVENTORY_LEVEL : "stocked at"
  STOCK_LOCATION ||--o{ INVENTORY_LEVEL : "holds stock"

  ORDER ||--|{ ORDER_LINE_ITEM : "contains"
  ORDER ||--o{ SHIPPING_METHOD : "uses"
  ORDER ||--o| ORDER_CONFIRMATION_META : "stores in metadata"
  ORDER_CONFIRMATION_META ||--o| FILE_RECEIPT : "links receipt_url"

  PRODUCT {
    string id
    string title
    string handle
    string status
  }
  PRODUCT_VARIANT {
    string id
    string sku
    boolean manage_inventory
    boolean allow_backorder
  }
  INVENTORY_LEVEL {
    string id
    string location_id
    number stocked_quantity
  }
  ORDER {
    string id
    number display_id
    string currency_code
    number shipping_total
    json metadata
  }
  ORDER_CONFIRMATION_META {
    string confirmation_status
    string delivery_method
    boolean free_beni_suef_delivery
    number shipping_deposit_amount
    string shipping_payment_method
    string transfer_reference
    string receipt_url
    string confirmed_at
  }
```
