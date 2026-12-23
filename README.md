# Lumière & Botanica — Haute Botanicals
### Complete Full-Stack Skincare E-Commerce & Atelier Management System

An editorial-grade, full-stack skincare boutique e-commerce web application crafted with **Next.js 14 (App Router)**, **TypeScript**, **PostgreSQL**, **Prisma ORM**, and **Tailwind CSS**.

---

## 🌸 Brand Identity & Design System

The application strictly adheres to the French botanical atelier aesthetic:
- **Primary Pink:** `#FFCED8` (Brand accents, buttons, highlights)
- **Secondary Blush:** `#FFDDDD` (Soft cards, promotional ribbons)
- **Cream Background:** `#FFF4DE` (Main atmospheric background)
- **Peach Beige:** `#FFE8C4` (Product cards, subtle surfaces)
- **Dark Umber Text:** `#493B38` (High-contrast typography)
- **Subtle Muted Text:** `#81736D` (Secondary annotations)
- **Neutral Border:** `#EADFD5` (Thin, crisp editorial dividing lines)
- **Typography:** Cormorant Garamond (headlines) + Plus Jakarta Sans (body)

---

## 🏗️ Architecture & Subsystems

### 1. Customer-Facing Boutique Storefront
- **Homepage (`/`)**: Announcement bar with free shipping meter, sticky navigation header, brand hero banner, category circles, best-selling formulations, promotional French Rosewater banner, new botanical arrivals, 4-step ritual cards, customer testimonials, and newsletter subscription.
- **Formulations Catalog (`/shop`)**: Multi-facet catalog with real-time filtering (categories, brands, skin type, skin concern, stock status), sorting (newest, bestsellers, price low-to-high, price high-to-low, highest rated), search query matching, and server-side pagination.
- **Product Details (`/product/[slug]`)**: Dynamic formulation showcase with multi-angle image gallery, pricing, stock indicators, botanical ingredient breakdown, ritual usage guide, quantity selector, add to bag, wishlist toggle, customer reviews tab with verified purchase badge, and related formulations.
- **Curated Wishlist (`/wishlist`)**: Dedicated client archive to save favorite rituals, view stock alerts, and move items individually or in bulk to the shopping bag.
- **Shopping Bag (`/cart`)**: Interactive slide-over cart drawer and dedicated full-page cart with persistent session storage, live subtotal, promo code application, and free shipping progress tracker ($50 threshold).
- **Checkout Experience (`/checkout`)**: 4-step atomic checkout with contact information, shipping address validation, payment selection (Cash on Delivery, Wire Transfer, Online Gateway architecture), and server-side stock deduction via PostgreSQL database transactions.
- **Client Account Portal (`/account`)**: Patron dashboard with profile management, order history tracking (PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELLED), order cancellation with automatic stock restoration, and password management.
- **Editorial Pages (`/about`, `/contact`)**: Brand heritage, botanical philosophy, and customer concierge contact form.

### 2. Atelier Management Dashboard (`/admin`)
- **Executive Overview (`/admin`)**: Real-time business metrics (Gross Revenue, Total Orders, Patrons, Active SKUs, Low Stock count, Pending Orders), interactive 12-month revenue chart, recent customer orders, and low-stock alerts.
- **Product Management (`/admin/products`, `/new`, `/[id]/edit`)**: Complete SKU lifecycle management (title, slug, pricing, stock, description, application rituals, INCI ingredients, skin concerns, category/brand relations, publishing toggle).
- **Inventory Ledger (`/admin/inventory`)**: Stock level monitoring, audit trail with `StockMovement` transactions, and manual adjustments with required audit reason.
- **Order Processing (`/admin/orders`)**: Complete lifecycle order management with line item inspector, internal notes, customer info, and status progression (Pending → Processing → Shipped → Delivered / Cancelled).
- **Client Directory (`/admin/customers`)**: Patron list, total spend aggregates, order count, and account activation/suspension toggles.
- **Promotions & Coupons (`/admin/coupons`)**: Creation and control of percentage and fixed discount codes with minimum spend thresholds, usage limits, and date validity.
- **Review Moderation (`/admin/reviews`)**: Content moderation queue to approve, hide, or delete customer reviews with dynamic star rating recalculation.
- **Analytics & Exports (`/admin/reports`)**: Sales and inventory analytics reports with one-click CSV export.
- **Storefront Settings (`/admin/settings`)**: Configurable store parameters (store name, support email, free shipping threshold, flat shipping rate, currency).

### 3. Secure Backend & Data Layer
- **PostgreSQL Database** managed via **Prisma ORM**.
- **JWT Authentication** stored in secure `HttpOnly`, `SameSite=Lax` cookies (`lb_auth_token`).
- **Role-Based Access Control (RBAC)**: Strict separation of `CUSTOMER` and `ADMIN` privileges.
- **Atomic Transactions (`prisma.$transaction`)**: Guarantees zero double-spending, accurate stock reservations, and race condition prevention during checkout and cancellation.
- **Dual-Mode Cart**: Works seamlessly for unauthenticated guests via session cookie (`lb_cart_session`) and syncs upon patron login.

---

## 🔑 Demo Access Credentials

The database is pre-seeded with ready-to-test accounts:

| Role | Email | Password | Access Privileges |
|------|-------|----------|-------------------|
| **Administrator** | `admin@lumierebotanica.com` | `AdminPassword123!` | Complete `/admin` access, inventory, orders, settings |
| **Customer 1** | `claire.dupont@example.com` | `Customer123!` | Storefront, cart, wishlist, orders, reviews |
| **Customer 2** | `sophia.chen@example.com` | `Customer123!` | Storefront, cart, wishlist, orders |

**Active Promotional Codes:**
- `WELCOME10`: 10% off any order over $40.00
- `GLOW20`: 20% off orders over $75.00

---

## 🚀 Quickstart & Installation

### Prerequisites
- **Node.js** (v18.17+ or v20+)
- **PostgreSQL** (v14+ running on port 5432)

### 1. Environment Configuration
Ensure `.env` contains your database connection string and secret keys:
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/skincare_db?schema=public"
JWT_SECRET="lumiere-botanica-super-secret-jwt-key-2024"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 2. Database Migration & Seeding
```bash
# Push Prisma schema to PostgreSQL
npm run db:push

# Seed the database with 24 skincare products, categories, brands, customers, orders, and reviews
npm run db:seed
```

### 3. Run Development Server
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 4. Run Automated QA Test Suite
The project includes an end-to-end automated testing suite covering all 24 critical paths:
```bash
npm test
```
**Test Coverage Includes:**
- Storefront catalog retrieval, search, category & brand endpoints
- Authentication & RBAC (bad password rejection, admin login, registration, session checks, customer admin blocking)
- Cart persistence & live totals calculation
- Coupon validation (percentage calculations, invalid code rejection)
- Wishlist operations (add, remove, patron association)
- Atomic checkout transactions (stock deduction, order number generation, patron order tracking)
- Atelier Admin operations (orders list, inventory audit, analytics reports, status mutations)

### 5. Production Build
```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
skincare_website/
├── prisma/
│   ├── schema.prisma        # Prisma data model (12 entities)
│   └── seed.js              # Comprehensive botanical seed data
├── public/
│   └── uploads/             # Local image upload destination
├── src/
│   ├── app/
│   │   ├── (auth)/          # Authentication route group (login, register)
│   │   ├── (store)/         # Storefront route group (home, shop, product, cart, checkout, account, wishlist, about, contact)
│   │   ├── admin/           # Atelier management dashboard (11 sub-panels)
│   │   ├── api/             # REST API layer (28 route handlers)
│   │   ├── globals.css      # Custom brand CSS and typography
│   │   └── layout.tsx       # Root layout with context providers
│   ├── components/
│   │   ├── cart/            # Cart drawer and line item components
│   │   ├── layout/          # Announcement bar, header, search modal, footer
│   │   └── product/         # Product cards, badges, and review widgets
│   ├── context/
│   │   ├── AuthContext.tsx  # JWT authentication provider
│   │   ├── CartContext.tsx  # Persistent shopping cart provider
│   │   ├── ToastContext.tsx # Boutique toast notifications
│   │   └── WishlistContext.tsx # Wishlist state provider
│   └── lib/
│       ├── auth.ts          # Password hashing & JWT verification
│       ├── prisma.ts        # Singleton Prisma client instance
│       └── utils.ts         # Formatting helpers (currencies, dates, slugs)
├── tests/
│   └── run-all-tests.js     # 24-step automated QA test runner
├── next.config.mjs          # Next.js configuration (remote image patterns)
├── tailwind.config.ts       # Custom skincare color palette & fonts
└── package.json
```

---

## 🛡️ Security & Reliability Features

1. **HttpOnly Cookie Authentication**: Prevents XSS attacks from intercepting patron session tokens.
2. **Server-Side Price Validation**: Never trusts prices sent from the client; all checkout totals are computed live from database records.
3. **Database Concurrency Protection**: Deducts inventory inside atomic Prisma transactions to prevent overselling.
4. **Input Sanitization**: Strictly validated with **Zod** schemas on every mutation endpoint.
5. **Role-Based Guards**: Staff-only endpoints strictly verified with `requireAdmin(req)`.

---
© 2024 Lumière & Botanica. Haute Botanicals. All rights reserved.
