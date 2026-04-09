# 🧩 Product Pillars

Five capabilities, one platform, one data spine.

```mermaid
mindmap
  root((MerchantBot))
    Commerce
      AI WhatsApp Assistant
      Inventory + Orders
      POS Offline-First
      Subscriptions Recurring
      Multi-Outlet Franchise
    Payments
      Digital + COD + UPI
      GST Tax Invoices
      E-Invoice IRN Auto
      Settlement Reconciler
      Loyalty + Gift Cards
    Growth
      Local Radius Ads
      Customer-List Audiences
      Smart Nudges 5-gate
      Propensity Targeting
    Finance
      Cashflow Dashboards
      Cost Ledger + Wallet
      Discount + Margin Engine
      ROI Attribution
      DSCR + Opex tracking
    Credit
      Consented Sharing
      Partner Bank Rail
      AA-Ready
      Auto-EMI Tracking
```

---

## 1️⃣ Commerce — _The WhatsApp storefront your shop always needed_

### The AI WhatsApp assistant
Your customers message your shop on WhatsApp — the assistant answers, checks inventory, quotes prices, applies offers, and reserves items or takes orders. It works 24×7, in Hindi + English, and never invents facts it didn't verify.

**What it can do**:
- "Do you have whole wheat bread?" → answers with stock + price
- "Any discounts today?" → lists active offers the customer is eligible for
- "Reserve 2 packs for me" → holds the stock for 30 minutes, requires your customer's explicit "yes"
- "Skip tomorrow's milk delivery" → updates the customer's subscription
- "I want to order ₹500 worth of groceries" → takes the order, creates the payment link
- "Do you deliver?" → shares store info, map link, delivery radius

**What it won't do**:
- Quote a price without checking the catalog
- Promise stock that isn't there
- Commit the customer to a purchase without confirmation
- Invent a discount that doesn't exist in your rules

### Inventory + Orders + Discounts
- SKU-level catalog with photo, price, tax, HSN
- Stock tracked through an append-only movement ledger — no accidental overwrites
- Discount rules: first purchase, bundles, BOGO, tiered, festival, customer-segment targeted
- Orders flow through a deterministic state machine: draft → pending → confirmed → ready → delivered

### POS (offline-first)
- Android or web till
- Captures sales offline, syncs when network returns
- Automatic conflict detection on re-sync
- Cash variance tracked per session

### Recurring subscriptions
- Milk, newspaper, tiffin, refills, weekly groceries
- Configurable frequency (daily, weekdays, alternate, weekly, custom)
- Pause / skip via WhatsApp ("skip tomorrow")
- Prepaid balance management

### Multi-shop / franchise
- A single owner can run multiple outlets
- Group-level reporting + outlet switching
- Per-outlet stock + customers + staff
- Group-level consolidated billing (optional)

---

## 2️⃣ Payments — _Get paid properly, invoice correctly_

### Digital + COD + UPI
- Razorpay + Cashfree integration day one
- UPI / card / netbanking / wallet / COD — all reconciled into one order
- Webhook-driven, idempotent, replay-safe

### GST-compliant invoicing
- Sequential, gapless invoice numbers per series (enforced at the database level)
- CGST / SGST / IGST computed per place of supply
- HSN-wise rollup in every invoice
- Immutable once issued (corrections go through credit notes)

### E-invoice IRN automation
- Auto-generates IRN + QR on every eligible invoice
- Retries on IRP failures with backoff
- Surfaces failures to you for manual intervention — never silently drops

### Settlement reconciler
- Pulls settlement batches daily from every PG
- Shows you net money in your bank account, not just gross sales
- This is the **gold signal** for later credit underwriting

### Loyalty + gift cards
- Point-earning rules (with safe expression support)
- Append-only ledger for auditability
- Gift cards with secure codes, redemption tracking, outstanding liability reporting

---

## 3️⃣ Growth — _Reach more customers, waste less money_

### Local radius ads
- Meta + Google Ads + Google Merchant Center day one
- Configure a campaign radius around your shop
- Upload your product feed to Google Merchant Center for free local listings
- All three ad platforms behind a single dashboard — you never learn three vendor APIs

### Customer audience export
- Your customer list becomes a Meta / Google Custom Audience
- **Hard consent gate**: customers who haven't explicitly consented to ads targeting are never exported. Period. No override.
- Revocation propagates to all ad platforms within 60 seconds

### Smart nudges
- Trigger-driven outbound WhatsApp messages: inventory age, abandoned cart, inactive customer, festival, subscription reminders, post-purchase journeys
- Every nudge passes through **5 gates** before sending:
  1. Active customer consent for this purpose
  2. Inside WhatsApp's 24-hour service window OR using an approved HSM template
  3. Template approval + daily rate limit
  4. Propensity threshold (is this nudge likely to convert?)
  5. Wallet has budget
- Low-propensity sends are suppressed — protecting your WhatsApp tier AND your wallet

### Propensity targeting
- Each customer has a purchase-propensity score, an offer-response score, and a churn score
- All three are used to target nudges and forecast campaign ROI
- Models retrain nightly

---

## 4️⃣ Finance — _Know exactly where every rupee goes_

### Cashflow dashboards
- Daily / weekly / monthly GMV, net settled, expenses, DSCR
- Compared against merchant-set targets
- Projected month-end cash position

### Cost ledger + prepaid wallet
- Every LLM call, every WhatsApp send, every ad impression → metered in a cost ledger
- Usage costs debit a prepaid wallet in real time
- Wallet depletion automatically pauses ad campaigns
- Monthly invoice covers subscription + storage + compute

### Margin + discount engine
- Platform operator configures a margin on each cost source
- Discount rules can waive or reduce margins (revenue slab, festive season, volume tier, new merchant grace, bundled features)
- Every discount evaluation is audit-logged

### ROI attribution
- Every marketing touch (ad impression, nudge sent, click) is tracked
- Orders from touched customers within an attribution window get credited to the right channel
- You see which channel actually drives revenue, not just clicks

### DSCR + opex tracking
- Expenses tracked by category (rent, salaries, utilities, loan EMIs, transport, etc.)
- Debt Service Coverage Ratio computed continuously
- Opex-to-revenue ratio trended over time
- **Loan EMIs from platform-partner loans auto-expense into the merchant's books** — the first lender sees existing debt without the merchant having to enter anything

---

## 5️⃣ Credit — _Bank-grade underwriting, merchant-first consent_

### Consented data sharing
- The merchant pre-consents during onboarding to future cashflow sharing with approved lender partners
- Consent is scoped (which data categories), timed (expiry), and counted (max fetches)
- Revocation is instant, permanent, and cascades

### Partner bank rail
- Your platform sits as an LSP-style origination + servicing + monitoring layer
- The regulated lender remains the lender of record
- An underwriting packet with 18+ signal sections is generated on demand
- The assembler respects consent scope — data not consented is redacted before delivery

### AA-ready from day zero
- Consent artefacts have AA handle columns ready
- Full AA integration lands in a separate dedicated lending release

### Auto-EMI tracking — no hidden debt
- When a partner bank disburses a loan through the platform, the repayment schedule automatically becomes a recurring expense in the merchant's own books
- The next lender looking at the merchant sees the existing EMI burden without the merchant having to disclose anything
- This single loop — "loans become expenses, expenses become underwriting inputs, underwriting outputs become loans" — is what makes responsible lending possible for this segment

### RBI Digital Lending compliance
- Lender-of-record disclosure injected into every loan-related customer touch
- Grievance redressal, recovery fair-practice log, KFS reference — all first-class schema
- DLG accounting separated from merchant billing
- Full compliance map in [compliance-posture](compliance-posture.md)

---

## One data spine

What makes all of this more than "five apps in a trenchcoat" is that **every capability writes into and reads from the same consented data spine**. The propensity model, the FinOps ROI report, and the lender underwriting packet all see the same shop features — updated from the same events — without drift.

This is why MerchantBot is hard to copy by assembling off-the-shelf tools. The integration is the product.
