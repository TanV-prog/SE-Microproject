# SE-Microproject
# Discount Management System (DMS)

**Live Demo:** [https://discount-management-system.onrender.com](https://discount-management-system-2.onrender.com)

An enterprise-grade **Discount Management System (DMS)** built with **Next.js 15 (App Router)**, **TypeScript**, **Tailwind CSS v4**, and **Motion**. Designed to centralize promotional rule governance, coupon lifecycle management, executive approvals, role-based access control (RBAC), real-time POS checkout evaluation, and financial analytics.

---

## 🌐 Live Deployment

- **Production URL:** https://discount-management-system.onrender.com

---

## ✨ Key Features

- **7-Guard Discount Calculation Engine**: Evaluates every coupon and cart basket sequentially through strict validation checks with transparent step-by-step pass/fail diagnostics.
- **7 Standardized Discount Categories**: Full support for `Seasonal`, `Quantity`, `Clearance`, `Cash`, `Rebate`, `Trade/Functional`, and `Special Offer` rules (percentage or flat-amount with optional max discount caps).
- **Role-Based Access Control (RBAC)**: Six stakeholder personas (`Administrator`, `Business Manager`, `Sales Staff`, `Marketing Team`, `Accountant`, `Customer`) with module-level authorization gates and access-denied barriers.
- **Checkout & POS Terminal**: Interactive product catalog, cart management, live coupon evaluation, guard-check breakdown, and printable/recorded order receipts.
- **Approval Queue & Rules Governance**: Marketing and Sales staff proposals enter a `pending_approval` queue for Business Manager or Administrator review before going live.
- **System Clock / Date Simulator**: Built-in simulated date controller (`YYYY-MM-DD`) to test premature, active, and expired promotional campaign windows on demand.
- **Reports & Financial Analytics**: Real-time KPIs (gross sales, total discounts granted, net revenue, category breakdown), transaction ledger, and one-click CSV export.
- **Interactive 3D UI & Responsive Navigation**: Smooth page transitions, 3D tilt cards with specular glare, floating 3D promo badge, desktop gliding nav indicator, and mobile slide-over + bottom navigation bar.

---

## 🛡️ 7-Guard Validation Sequence

Every checkout evaluation in `lib/discount-engine.ts` runs through the following deterministic checks:

1. **Coupon Code Presence** — Proceeds at full price if no coupon code is entered.
2. **Coupon Existence Check** — Verifies the code exists in the coupon registry.
3. **Coupon Status Check** — Blocks deactivated or paused coupons.
4. **Usage Quota Limit** — Rejects coupons that have reached their maximum redemption count.
5. **Campaign Validity & Approval Check** — Confirms the linked rule is approved, active, and within `[validFrom, validTo]` against the simulated system clock.
6. **Minimum Order Value Requirement** — Ensures cart subtotal meets the rule's minimum spend threshold.
7. **Minimum Quantity & Category Eligibility** — Checks minimum item count and eligible product category totals, then applies any `maxDiscountCap` ceiling.

---

## 🔐 Role-Based Access Control (RBAC)

| Module | Customer | Sales Staff | Marketing Team | Accountant | Business Manager | Administrator |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Offers & Coupons** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Checkout & POS Terminal** | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| **Discount Rules Governance** | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ |
| **Coupon Code Management** | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ |
| **Proposal Approval Queue** | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Reports & Financial Analytics** | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Access & User Directory** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## 🎟️ Built-in Demo Coupons

| Coupon Code | Category | Benefit | Guard Test Case |
| :--- | :--- | :--- | :--- |
| `FESTIVAL20` | Seasonal | 20% off Electronics (Min ₹5,000, Cap ₹4,000) | Active default campaign |
| `BULK1500` | Quantity | Flat ₹1,500 off (4+ items, Min ₹8,000) | Quantity & spend threshold |
| `CLEAR35` | Clearance | 35% off Fashion & Apparel (Cap ₹3,000) | Category-specific rule |
| `CASH400` | Cash | Flat ₹400 off (Min ₹2,000) | Instant cash incentive |
| `REBATE12` | Rebate | 12% off (Min ₹4,000, Cap ₹1,200) | Percentage with cap |
| `TRADE15` | Trade/Functional | 15% off B2B orders (3+ items, Min ₹15,000) | High-value trade order |
| `VIP800` | Special Offer | Flat ₹800 off (Min ₹2,500) | Welcome promo |
| `EXHAUSTED500` | Cash | Limit reached (10/10 uses) | Triggers Guard #4 |
| `DISABLED20` | Seasonal | Deactivated coupon | Triggers Guard #3 |
| `SUMMER25` | Seasonal | Expired (`2026-08-31`) | Triggers Guard #5 |

---

## 🛠️ Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript 5
- **UI & Styling:** React 19, Tailwind CSS v4, `lucide-react`
- **Animations & 3D Effects:** Motion (`motion/react`), custom `Tilt3DCard` & `Floating3DBadge`
- **Persistence:** Client-side state hydrated cleanly into `localStorage` with instant demo data reset

---

## 📁 Project Structure

```text
├── app/
│   ├── globals.css                 # Tailwind CSS v4 entry stylesheet
│   ├── layout.tsx                  # Root layout & SEO/OpenGraph metadata
│   ├── not-found.tsx               # App Router 404 fallback page
│   └── page.tsx                    # Main DMS shell, RBAC module router & footer
├── components/
│   ├── AccessDeniedView.tsx        # RBAC restriction view with quick persona switch
│   ├── ApprovalQueueView.tsx       # Pending rule review & approval workflow
│   ├── AuthModal.tsx               # Sign-in, registration (strength meter) & demo personas
│   ├── CheckoutPOSView.tsx         # Product catalog, cart, POS & 7-guard inspector
│   ├── CouponManagementView.tsx    # Coupon generator, quota limits & status toggles
│   ├── DateSimulatorModal.tsx      # System date simulator for validity testing
│   ├── Floating3DBadge.tsx         # Isometric floating 3D promotional badge
│   ├── Navbar.tsx                  # Responsive top bar, mobile drawer & bottom nav
│   ├── OffersView.tsx              # Filterable active offers & coupon discovery grid
│   ├── ReportsView.tsx             # Financial KPIs, category stats, ledger & CSV export
│   ├── RulesManagementView.tsx     # CRUD rules table & proposal modal
│   ├── Tilt3DCard.tsx              # Interactive 3D perspective card with glare
│   ├── ToastBanner.tsx             # Animated toast notification system
│   └── UserManagementView.tsx      # User role directory & activity audit trail
├── hooks/
│   └── use-mobile.ts               # Responsive viewport breakpoint hook
├── lib/
│   ├── discount-engine.ts          # 7-Guard sequential discount calculation engine
│   ├── dms-context.tsx             # Global DMS React context & localStorage sync
│   ├── initial-data.ts             # Seed products, rules, coupons, users & logs
│   └── utils.ts                    # Classname merge helper (cn)
├── types/
│   └── dms.ts                      # TypeScript interfaces & domain types
├── public/                         # Static assets
├── .env.example                    # Example environment variable template
├── next.config.ts                  # Next.js configuration (isolated build dir)
└── package.json                    # Scripts and dependencies
```

---

## 🚀 Getting Started (Local Development)

### Prerequisites
- **Node.js** `18+` (recommended `20+`)
- **npm** `9+`

### Installation & Run

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (runs on http://localhost:3000)
npm run dev
```

### Other Scripts

```bash
# Lint the codebase
npm run lint

# Create production build (outputs to .next-build)
npm run build

# Start production server
npm run start
```

---

## ☁️ Deploying on Render

1. Create a new **Web Service** on [Render](https://render.com) connected to this repository.
2. Configure the service settings:
   - **Environment:** `Node`
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm run start`
3. Deploy and access your live instance (e.g., [https://discount-management-system.onrender.com](https://discount-management-system.onrender.com)).
