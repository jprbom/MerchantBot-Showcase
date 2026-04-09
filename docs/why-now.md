# ⏰ Why Now

Every previous attempt at "digitizing kirana" tripped on infrastructure that wasn't yet ready. That infrastructure is finally ready.

## The eight preconditions

```mermaid
flowchart LR
    classDef ready fill:#10b981,stroke:#064e3b,color:#fff
    classDef now fill:#ef4444,stroke:#7f1d1d,color:#fff

    P1[UPI<br/>instant settlements]:::ready
    P2[GST + E-Invoice<br/>mature rails]:::ready
    P3[WhatsApp Cloud API<br/>production-grade + cheap]:::ready
    P4[Account Aggregator<br/>at scale]:::ready
    P5[DPDP Act<br/>consent clarity]:::ready
    P6[RBI DLG Guidelines<br/>lending rules clear]:::ready
    P7[OCEN 4.0<br/>lending marketplace]:::ready
    P8[LLM inference<br/>10x cheaper YoY]:::ready

    MB[MerchantBot<br/>can finally exist]:::now

    P1 --> MB
    P2 --> MB
    P3 --> MB
    P4 --> MB
    P5 --> MB
    P6 --> MB
    P7 --> MB
    P8 --> MB
```

### 1️⃣ UPI has become the default payment rail
- 100B+ transactions per year in India
- Instant settlement to merchant bank accounts
- Near-zero cost
- **Why this matters**: bank-grade settlement data is now available for every shop, not just the top 1% — this is the single strongest underwriting signal we use

### 2️⃣ GST + E-Invoice infrastructure is mature
- GSTN portal stable and reliable
- E-invoice IRN generation is now routine below the ₹5 Cr turnover threshold
- **Why this matters**: a neighborhood shop can issue compliant invoices at scale without hiring a CA

### 3️⃣ WhatsApp Cloud API is production-grade
- Meta launched Cloud API publicly in 2022
- Template approval is standardized and reliable
- Per-message costs are low enough to make nudging economical
- **Why this matters**: the commerce conversation layer — where our customers already live — is now programmable

### 4️⃣ Account Aggregator framework has reached scale
- Major banks and NBFCs now integrated as FIPs and FIUs
- Consent-based financial data sharing is the legal default
- **Why this matters**: merchant cashflow data can flow to lenders with explicit, auditable consent instead of via screen-scraping bank portals

### 5️⃣ DPDP Act clarifies the consent surface
- India's Digital Personal Data Protection Act (2023) defines purpose-scoped consent
- Grievance officer requirements, right to erasure, data minimization — all codified
- **Why this matters**: we can build privacy-first from day zero with a clear legal framework, not retrofit later

### 6️⃣ RBI Digital Lending Guidelines clarify the lending surface
- LSP (Loan Service Provider) role defined
- KFS, grievance redressal, recovery fair practice, DLG rules all published
- **Why this matters**: we know exactly where our rail can sit without being an NBFC ourselves — the partnership structure is legally unambiguous

### 7️⃣ OCEN 4.0 provides the lending marketplace
- Open Credit Enablement Network with well-defined protocols
- Standardized contracts between borrowers, LSPs, and lenders
- **Why this matters**: our lending rail architecture is aligned with a national standard, not invented in isolation

### 8️⃣ LLM inference is 10x cheaper year over year
- Claude Haiku, Gemini Flash, open-source alternatives
- Bedrock hosting in `ap-south-1`
- **Why this matters**: running a conversational AI assistant per shopkeeper is economically viable for the first time

---

## Why earlier attempts didn't work

| Attempt | Year | Why it stalled |
|---|---|---|
| Mobile ERP for kiranas | 2016-2019 | Before UPI mass adoption — merchants couldn't see why they'd digitize |
| WhatsApp commerce builders | 2020-2022 | No commerce domain, no GST, no POS integration — just chatbots |
| E-commerce for kiranas | 2019-2021 | Tried to replace walk-in traffic instead of augmenting it |
| MSME lending startups | 2017-2022 | Traditional statement underwriting; couldn't scale beyond thin-file problem |
| Distributor SaaS | 2019-2023 | Supplier-first, not shop-first — didn't win the shopkeeper's daily loyalty |

Each of these was solving a real problem — but with only a slice of the infrastructure we now have. MerchantBot is the first attempt that has **all eight preconditions simultaneously**.

---

## What changes in the next 24 months

```mermaid
timeline
    title Continued tailwinds
    2026 H1 : WhatsApp Cloud API price drops further
            : E-invoice threshold expands to more shops
            : AA adoption crosses a tipping point
    2026 H2 : ULI (Unified Lending Interface) pilots
            : More banks embrace LSP partnerships
            : LLM inference costs fall further
    2027    : MSME lending surge driven by consented cashflow data
            : Platform-based underwriting becomes standard
```

The window is roughly a 24-month advantage before infrastructure-driven differentiation fades and execution becomes the only moat.

We need to **be the default** by then.

---

## Why this team, why this author

> This is where a traditional pitch deck lists team bios. Kept brief here; the private discussion can be more specific.

- The author ([@jprbom](https://github.com/jprbom)) has built production-grade multi-tenant AI bot platforms at scale
- The conversation layer — typically the hardest part of such a system — is leveraged from a previously-built, production-tested AI architecture
- ~6-10 months of engineering gets saved on day zero because of this reuse
- The founder combines systems engineering + commerce domain understanding + regulatory awareness (critical for lending)
