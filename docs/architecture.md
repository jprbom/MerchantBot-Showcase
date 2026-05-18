# MerchantBot — Architecture

> High-level architecture of MerchantBot. Internal package layouts, prompt templates, and proprietary scoring formulas are out of scope for the public showcase.

## System overview

```mermaid
flowchart TB
    classDef ux fill:#25D366,stroke:#064e3b,color:#fff
    classDef api fill:#10B981,stroke:#064e3b,color:#fff
    classDef pillar fill:#0EA5E9,stroke:#0c4a6e,color:#fff
    classDef ai fill:#8B5CF6,stroke:#4c1d95,color:#fff
    classDef data fill:#F59E0B,stroke:#78350f,color:#fff
    classDef ext fill:#64748B,stroke:#0f172a,color:#fff

    subgraph UX["📱 Merchant + customer surfaces"]
        WA[WhatsApp Business<br/>Cloud API]:::ux
        POS[Tablet POS]:::ux
        WEB[Merchant web console]:::ux
        BANK[Bank · NBFC console]:::ux
    end

    subgraph BOT["🤖 Bot orchestrator"]
        DIA[Dialog manager]:::ai
        INT[Intent + entity extraction]:::ai
        TOOL[Tool router]:::ai
        OCR[OCR Vision<br/>screenshots · forms]:::ai
        LLM[LLM provider<br/>Bedrock multi-model]:::ai
    end

    subgraph CORE["⚙️ Five pillars"]
        C1[🛒 Commerce<br/>catalog · orders · POS]:::pillar
        C2[💳 Payments<br/>UPI · cards · COD · GST · IRN]:::pillar
        C3[📣 Growth<br/>Meta · Google · radius ads]:::pillar
        C4[📊 Finance<br/>cashflow · DSCR · ROI]:::pillar
        C5[🏦 Credit<br/>AA-scoped underwriting]:::pillar
    end

    subgraph DATA["🗄️ Data plane"]
        PG[(PostgreSQL ~90 tables)]:::data
        REDIS[(Redis · sessions · cache)]:::data
        S3[(Object store<br/>media · invoices · KYC)]:::data
        EVT[Event bus<br/>23 namespaces]:::data
    end

    subgraph EXT["🌍 External rails"]
        UPI[UPI · cards]:::ext
        GST[GST · e-invoice IRN]:::ext
        AA[Account Aggregator]:::ext
        META[Meta · Google Ads]:::ext
        PART[Partner banks · NBFCs]:::ext
    end

    WA --> DIA
    POS --> CORE
    WEB --> CORE
    BANK --> C5

    DIA --> INT --> TOOL
    TOOL --> CORE
    DIA --> OCR
    DIA --> LLM
    LLM --> DIA

    C1 --- PG
    C2 --- PG
    C3 --- PG
    C4 --- PG
    C5 --- PG
    CORE --- REDIS
    CORE --- S3
    CORE --- EVT

    C2 --> UPI
    C2 --> GST
    C5 --> AA
    C3 --> META
    C5 --> PART
```

## Layering principles

| Layer | Responsibility | Latency target |
|---|---|---|
| Surface (WhatsApp / POS / web) | Capture intent, render replies | bounded by channel |
| Bot orchestrator | Dialog · intent · tool routing | < 1.5 s p95 |
| Pillars | Per-domain business logic | < 200 ms per call |
| Event bus | Cross-pillar pub/sub (23 namespaces) | non-blocking |
| Data plane | Postgres + Redis + object store | reads < 5 ms cached |
| External rails | UPI · GST · AA · ads · partners | bounded by rail |

## Why five pillars

MerchantBot is deliberately structured as five capability pillars on a single data spine. Each pillar can ship, be A/B'd, or be paused independently — but they share the same merchant, the same audit trail, and the same compliance boundary.

The credit pillar consumes settlement signals from the payments pillar, sales signals from the commerce pillar, and ad-cost signals from the growth pillar — turning operational data into underwriting evidence that traditional bank statements cannot capture.
