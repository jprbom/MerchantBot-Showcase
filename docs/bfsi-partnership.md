# 🏦 BFSI Partnership Model

> For banks, NBFCs, and financial institutions interested in MSME working-capital lending, this document explains how MerchantBot serves as an origination + servicing + monitoring rail, without ever assuming the role of the lender of record.

## The partnership shape

```mermaid
flowchart LR
    classDef merch fill:#10b981,stroke:#064e3b,color:#fff
    classDef plat fill:#6366f1,stroke:#312e81,color:#fff
    classDef bank fill:#f59e0b,stroke:#78350f,color:#fff

    M[🏪 Merchant<br/>runs their shop<br/>on MerchantBot]:::merch
    P[🟢 MerchantBot<br/>LSP-style rail]:::plat
    B[🏦 Partner Bank / NBFC<br/>lender of record]:::bank

    M -->|consents to cashflow share| P
    P -->|consented underwriting packet| B
    B -->|lending decision<br/>sanction + disbursal| P
    P -->|disbursed to merchant| M
    M -->|repayments| B
    P -.->|continuous monitoring<br/>+ grievance + recovery rails| B

    M -.->|loan EMIs auto-expense into books| P
```

## What MerchantBot provides

### 1. Origination rail
- **Distribution**: a user base of active, operating merchants — not cold outreach
- **Pre-qualification**: `lending_eligible` flag computed continuously based on: onboarding completeness, verified GSTIN, active payment gateway, 90+ days of settlement history, explicit merchant consent
- **Product matching**: the merchant's cashflow profile informs whether they're suited to working capital, inventory finance, festival top-up, or marketing credit

### 2. Consented data sharing
- **Purpose-scoped** — merchant consents specifically to `loan_underwriting`, not a blanket "share everything"
- **Time-bounded** — consents expire and must be renewed
- **Count-bounded** — max-fetches per consent
- **AA-ready** — the consent artefact schema is Account Aggregator compatible; full AA integration lands in the dedicated lending release
- **Revocable at any time** — propagates within seconds to all downstream processors

### 3. The underwriting packet
When a lender requests a packet for a specific shop (with a live consent), MerchantBot assembles a versioned JSON document with these sections:

- **Shop profile** — age, location, status
- **Consent metadata** — scope, duration, audit trail
- **Cashflow summary** — 180-day GMV, monthly breakdown, repeat rate, discount burn, cancellation rate
- **Trend signals** — month-over-month growth, offer response rate, nudge conversion rate
- **Platform behavior** — uptime, operating hours adherence, marketing spend and ROI
- **Settlements** — net money settled to the merchant's bank, gateway mix, method mix, refund and dispute rates
- **Tax compliance** — GSTIN verification, e-invoice usage, tax collected
- **Fulfillment** — on-time delivery rate, failed delivery rate, COD ratio, return rate
- **POS activity** — session-level patterns, cash variance (a discipline signal)
- **Loyalty engagement** — active members, redemption rate, repeat-rate lift
- **Procurement** — active suppliers, concentration risk, PO fulfillment rate, 3-way match variance
- **Accounts payable** — outstanding, aging buckets, DPO, payment discipline
- **Expenses** — total opex, category breakdown, fixed vs variable, **existing loan EMIs**, **DSCR**
- **Subscriptions** — active recurring customer subscriptions, monthly recurring revenue, churn rate
- **Group context** — if the merchant runs multiple outlets
- **Risk flags** — automated warnings (e.g. discount burn high, declining trend)
- **Prior loans on platform** — their repayment history with other platform-partner lenders
- **Suggested offer** — platform's baseline suggestion (advisory, not binding)
- **Model outputs** — propensity scores, campaign ROI forecast

### 4. Servicing rail
- **Digital KFS delivery** — via the customer's own WhatsApp, with the lender's name clearly disclosed
- **e-sign collection** — integration with major e-sign providers
- **Disbursal** — via standard bank rails
- **Repayment schedule** — posted into the merchant's own books as a `recurring_expense` with category `loan_emi`
- **Repayment processing** — via the merchant's prepaid wallet OR direct bank debit
- **DPD tracking** — continuous, with automated escalation

### 5. Monitoring & early warning
- Post-disbursal, the lender gets continuous visibility into the merchant's cashflow trajectory
- Early warning signals when DSCR degrades, revenue drops, or refund rate spikes
- Optional automated actions: tighter nudge throttles, feature limits, notification to the merchant

### 6. Grievance + recovery rails
- **Grievance redressal** — first-class schema: every grievance has a status, assigned officer, timestamps, resolution notes, audit trail
- **Recovery contact log** — every collection contact attempt is logged append-only with channel, script version, outcome
- **Fair practice enforcement** — rate-limited contact attempts, banned time windows, script template library

### 7. DLG accounting (if applicable)
- If the partnership includes a Default Loss Guarantee, accruals, releases, and claims are tracked in a separate operator-level ledger
- Never commingled with merchant billing
- Auditable per RBI guidelines

---

## What the partner bank retains

- ✅ **Lender of record** — always. MerchantBot never pretends to be the lender
- ✅ **Credit decision** — the scorecard is yours; our packet is an input, not a verdict
- ✅ **Regulatory responsibility** — you are the regulated entity
- ✅ **KFS content** — you control the disclosure text
- ✅ **Interest rates and terms** — set by you
- ✅ **Customer relationship for credit** — disclosed transparently
- ✅ **Collection rights** — subject to fair practice code

---

## What the merchant sees

- ✅ Clear disclosure of who the lender is (never MerchantBot)
- ✅ Full KFS in their language
- ✅ Grievance redressal contact of the bank's officer
- ✅ Ability to revoke data sharing at any time
- ✅ Auto-expensed EMIs in their own books (no hidden debt)

---

## Commercial structures we can support

1. **SaaS + BPS** — MerchantBot charges the merchant a SaaS fee; bank pays a basis-points origination fee per disbursed loan
2. **Revenue share** — bank shares a portion of interest income in exchange for origination + servicing + monitoring
3. **White-label operator tenant** — the bank becomes its own operator tenant on the platform, runs MerchantBot for its own portfolio of merchants, with its own branding
4. **Hybrid** — mix of above depending on loan product and risk sharing

We are structure-open. The business model is calibrated per partnership.

---

## What we don't do

- ❌ We do not hold customer deposits
- ❌ We do not operate as an NBFC
- ❌ We do not guarantee loan performance (unless explicit DLG structure)
- ❌ We do not underwrite loans ourselves — we prepare signals, the bank decides
- ❌ We do not act as a debt collector — we provide rails, the bank's authorized agents use them

---

## Pilot partnership structure (proposed)

1. **NDA + MoU** — light-weight scope document
2. **Diligence window** — access to private engineering repository, design doc, compliance posture
3. **Pilot cohort** — 100-500 merchants jointly selected from an existing bank portfolio OR new MerchantBot onboardees
4. **3-month pilot** — lend small-ticket working capital; measure origination rate, default rate, servicing quality
5. **Review and scale** — based on pilot performance, formalize long-term commercial

---

## Contact for partnership discussions

Open an issue on this repository or reach [@jprbom](https://github.com/jprbom) directly.

Before the first conversation, it helps if you can tell us:
- Your MSME lending appetite (product types, ticket sizes, tenor)
- Your existing MSME portfolio size and performance
- Any existing digital lending infrastructure
- Your compliance constraints (DLG appetite, AA integration status)
- Timeline for first pilot
