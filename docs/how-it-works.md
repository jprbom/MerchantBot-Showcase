# ⚙️ How It Works (High Level)

> This is the public, high-level view. Internal architecture, data models, proprietary algorithms, and commercial formulas are deliberately omitted. Serious diligence partners can access the full private engineering repository under NDA.

## A day in the life of a MerchantBot shop

```mermaid
flowchart TB
    classDef morning fill:#fbbf24,stroke:#78350f,color:#0f172a
    classDef day fill:#10b981,stroke:#064e3b,color:#fff
    classDef evening fill:#6366f1,stroke:#312e81,color:#fff
    classDef night fill:#1e293b,stroke:#0f172a,color:#fff

    M[🌅 8 AM<br/>Shop opens]:::morning
    M1[Subscription<br/>deliveries auto-queued<br/>milk, newspaper, tiffin]:::morning
    M2[Yesterday's settlements<br/>land in bank]:::morning
    M3[Morning dashboard:<br/>what to restock]:::morning

    D[☀️ 10 AM - 8 PM<br/>Live trading]:::day
    D1[📱 Customer on WhatsApp:<br/>bot takes order + payment]:::day
    D2[🧾 Walk-in customer:<br/>POS rings up sale]:::day
    D3[💰 Every payment<br/>reconciled, invoice issued]:::day
    D4[📦 Delivery partner<br/>picks up + delivers]:::day
    D5[🎁 Loyalty points<br/>auto-applied]:::day

    E[🌆 8 PM<br/>Daily wrap]:::evening
    E1[Cashflow today<br/>visible in dashboard]:::evening
    E2[Inactive customers<br/>get nudged automatically]:::evening
    E3[Low-stock alert<br/>for tomorrow's restock]:::evening

    N[🌙 Nightly batch]:::night
    N1[Feature store<br/>rebuilds from events]:::night
    N2[Propensity models<br/>retrain on fresh data]:::night
    N3[Supplier bills OCR'd<br/>+ 3-way matched]:::night
    N4[Recurring expenses<br/>auto-posted]:::night
    N5[Lending eligibility<br/>recomputed]:::night

    M --> M1 --> M2 --> M3 --> D
    D --> D1 --> D2 --> D3 --> D4 --> D5 --> E
    E --> E1 --> E2 --> E3 --> N
    N --> N1 --> N2 --> N3 --> N4 --> N5
```

---

## What it looks like to the merchant

### Morning briefing (8 AM)
> "Good morning! Yesterday: ₹14,300 in sales across 42 orders (28 WhatsApp, 14 POS). Net ₹13,850 settled to your bank this morning. Low stock: whole wheat bread (2 left), Amul milk 500ml (0 — stockout), potatoes (3 kg). Tomorrow's subscription deliveries: 18 customers. 3 customers haven't visited in 30 days — want to nudge them?"

### Through the day
- Customers message the shop's WhatsApp number; the AI assistant handles routine queries and takes orders
- Walk-in customers get rung up on the POS app; every sale generates a GST-compliant invoice
- The merchant pushes a few items into a "flash sale" from the dashboard — creates a discount scheme; the bot starts quoting it to customers

### Evening close (8 PM)
- Dashboard shows today's GMV, DSCR impact, cost-to-income for the month so far
- "You spent ₹120 on WhatsApp nudges today → drove ₹2,400 attributed revenue → ROI 20x"
- A few customers the merchant hasn't seen in a while get a one-tap nudge the merchant can approve

### Month-end (1st of month)
- Monthly platform invoice generated with line items (WhatsApp message cost, ad spend, subscription fee, infra allocation)
- Margin and any applicable discounts shown transparently
- Tax invoice for the platform fee issued

---

## What it looks like to the customer

The customer never opens an app. They message the shop's WhatsApp number like they already do today — and get:

- Instant answers to "do you have X?"
- A price + stock confirmation they can trust
- Offer eligibility ("new customer 10% off")
- A payment link or UPI QR for checkout
- Delivery status updates
- Post-purchase "how was it?"
- Reminders for their recurring milk / newspaper / tiffin subscription
- A gentle, never-spammy "we miss you" if they stop visiting

The customer never knows MerchantBot exists. They think "their shop got better on WhatsApp."

---

## What it looks like to the platform operator

> (This is you, or a white-label partner running MerchantBot for a portfolio of shops — e.g. a bank, an FMCG distributor, a retail chain HQ.)

- **Operator admin console** — operator margin config, discount rules, funnel analytics, wallet health, invoice disputes, ads connector health
- **Cost catalog** — 20 cost sources, versioned unit prices
- **Billing pipeline** — monthly job that turns raw cost events into per-merchant invoices
- **P&L view** — operator-level COGS, Bedrock commits, DLG accruals

---

## What it looks like to a partner bank / NBFC

> (Active after the lending rail internals ship, which is a separate design release after the commerce platform goes live.)

- **Lender console** — view consented merchants, browse underwriting packets, make loan decisions
- **Underwriting packet** — 18+ section JSON document with cashflow, settlements, tax compliance, fulfillment metrics, supplier relationships, expense patterns, existing debt (DSCR)
- **Continuous monitoring** — post-disbursement dashboards tracking the merchant's cashflow trajectory
- **Grievance + recovery workflows** — first-class, auditable, RBI-compliant
- **Portfolio dashboards** — aggregated performance across the bank's MerchantBot-originated book

---

## The invisible spine that ties it together

Behind every interaction, a **consented, event-driven data spine** runs through the platform:

- Every customer interaction generates data (with or without PII, with consent flags)
- Every sale, every payment, every expense becomes an event
- Events flow through a durable bus
- A feature store aggregates them into daily per-shop and per-customer profiles
- These profiles power:
  - The WhatsApp bot's personalization
  - The nudge engine's targeting
  - The merchant's cost-to-income dashboard
  - The lender's underwriting packet

All four uses see the **same truth**. That's the moat.

---

## What we deliberately omit from this public view

- Exact database schemas
- Event types and payload structures
- Internal APIs
- The commercial formulas for margin and discount rules
- The exact ML model architectures and features
- The source code layout of the private repository
- The upstream provenance of reusable AI components

These are available to qualified diligence partners under NDA.
