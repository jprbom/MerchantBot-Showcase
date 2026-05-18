# MerchantBot — Data Flow

> How a customer chat becomes an order, a settlement, a cashflow signal, and (eventually) a credit line.

## Commerce → Credit lifecycle

```mermaid
flowchart LR
    classDef cust fill:#25D366,stroke:#064e3b,color:#fff
    classDef m fill:#0EA5E9,stroke:#0c4a6e,color:#fff
    classDef money fill:#10B981,stroke:#064e3b,color:#fff
    classDef gov fill:#8B5CF6,stroke:#4c1d95,color:#fff
    classDef bank fill:#F59E0B,stroke:#78350f,color:#fff

    C[👤 Customer<br/>on WhatsApp]:::cust --> Q[Enquiry / order]:::m
    Q --> R[Bot reply<br/>price · stock · ETA]:::m
    R -- yes --> O[Order placed]:::m
    O --> INV[Invoice + GST]:::m
    INV --> PAY{Payment}:::money
    PAY -- UPI/Card --> SETT[Settlement]:::money
    PAY -- COD --> DEL[Delivery]:::m
    DEL --> SETT

    SETT --> CF[Cashflow signal]:::money
    INV --> ITC[ITC + e-invoice IRN]:::gov

    CF --> FIN[Finance pillar<br/>DSCR · ROI · cost-to-income]:::money
    O --> GROW[Growth pillar<br/>repeat rate · CAC]:::m
    GROW --> ADS[Meta / Google<br/>radius ads]:::m

    FIN --> UW[Underwriting evidence]:::gov
    UW --> AA[AA-scoped consent]:::gov
    AA --> BANK[Partner bank / NBFC]:::bank
    BANK --> LOAN[Pre-approved offer]:::bank
    LOAN --> M[Merchant accepts]:::m
    M --> DISB[Disbursal]:::bank
    DISB --> EMI[Auto-expensed EMI<br/>in finance pillar]:::money

    EMI -.continuous monitoring.-> BANK
```

## Compliance & consent

```mermaid
flowchart TB
    classDef ok fill:#10b981,stroke:#064e3b,color:#fff
    classDef warn fill:#F59E0B,stroke:#78350f,color:#fff
    classDef block fill:#ef4444,stroke:#7f1d1d,color:#fff

    A[Merchant signs up] --> KYC[KYC · merchant]:::ok
    KYC --> DPDP{DPDP consent}:::warn
    DPDP -- yes --> ON[On-boarded]:::ok
    DPDP -- no --> STOP[No data flow]:::block

    ON --> OPS[Operational data<br/>orders · invoices · ads]:::ok

    OPS --> AA{Underwriting?}:::warn
    AA -- AA consent scoped --> UW[Scoped data to bank]:::ok
    AA -- no --> NONE[No data to bank]:::block

    UW --> DLG[RBI DLG boundary<br/>regulated entity owns lending]:::ok
```

## Cadences

| Loop | Trigger | Latency budget |
|---|---|---|
| WhatsApp inbound | per message | < 1.5 s reply |
| Order → invoice | per order | < 200 ms |
| Payment → settlement | per transaction | bounded by rail |
| GST + e-invoice IRN | per invoice | bounded by GSTN |
| Cashflow recompute | per settlement event | < 100 ms |
| Underwriting evidence refresh | daily | minutes |
| Pre-approved offer matching | nightly + on-event | minutes |

## What never leaves the merchant's tenant

- Customer PII beyond what is needed for delivery
- Granular sales data outside AA-scoped consent windows
- Hidden-debt signals before the merchant grants consent for underwriting
- Personal device IDs, location traces, or any data not tied to a transaction

## Pillars at a glance

| Pillar | Owns | Signals it emits |
|---|---|---|
| 🛒 Commerce | Catalog · orders · POS | Sales velocity · repeat rate |
| 💳 Payments | UPI · cards · COD · GST | Settlement timing · failure rate |
| 📣 Growth | Ads · nudges · referral | CAC · attribution · funnel |
| 📊 Finance | Cashflow · DSCR · ROI | Liquidity · cost-to-income · payable cycle |
| 🏦 Credit | AA-scoped underwriting | Evidence pack to partner banks |
