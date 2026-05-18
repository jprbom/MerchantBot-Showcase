# MerchantBot — Deployment

> Production deployment topology. Specific instance sizes and security groups are out of scope for the public showcase.

## Topology

```mermaid
flowchart TB
    classDef edge fill:#F38020,stroke:#7c2d12,color:#fff
    classDef cloud fill:#FF9900,stroke:#78350f,color:#fff
    classDef ci fill:#2088FF,stroke:#1e3a8a,color:#fff
    classDef ext fill:#64748B,stroke:#0f172a,color:#fff
    classDef host fill:#000000,stroke:#1e3a8a,color:#fff

    DEV[👩‍💻 Engineering] --> GH[GitHub private repo]:::ci
    GH --> GA[GitHub Actions CI/CD]:::ci

    GA -->|frontend| VC[Vercel<br/>merchant + bank consoles]:::host
    GA -->|backend images| AWS

    subgraph AWS["AWS · regulated tenant"]
        direction TB
        ALB[Application Load Balancer]:::cloud
        subgraph BE["EC2 · FastAPI bot + pillars"]
            BOT[Bot orchestrator]:::cloud
            P1[Commerce]:::cloud
            P2[Payments]:::cloud
            P3[Growth]:::cloud
            P4[Finance]:::cloud
            P5[Credit]:::cloud
        end
        RDS[(RDS PG · ~90 tables)]:::cloud
        REDIS[(ElastiCache Redis)]:::cloud
        S3[(S3<br/>media · invoices · KYC)]:::cloud
        BR[Bedrock<br/>multi-model LLM]:::cloud
    end

    subgraph EXT["External rails"]
        WACL[WhatsApp Cloud API]:::ext
        UPI[UPI · cards]:::ext
        GSTN[GSTN · e-invoice]:::ext
        AA[Account Aggregator]:::ext
        ADS[Meta · Google Ads]:::ext
        PART[Partner banks · NBFCs]:::ext
    end

    USER[👤 Merchant / customer] --> VC --> ALB --> BOT
    USER -.WhatsApp.-> WACL --> BOT
    BOT --> P1 --> RDS
    BOT --> P2 --> RDS
    BOT --> P3 --> RDS
    BOT --> P4 --> RDS
    BOT --> P5 --> RDS
    P1 --- REDIS
    P2 --- UPI
    P2 --- GSTN
    P5 --- AA
    P3 --- ADS
    P5 --- PART
    P1 --- S3
    BOT --- BR
```

## Release pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Eng as Engineering
    participant GH as GitHub
    participant CI as GitHub Actions
    participant VC as Vercel
    participant EC2 as EC2 (regulated tenant)

    Eng->>GH: PR · review · merge to main
    GH->>CI: trigger pipeline
    par
        CI->>CI: tests · lint · OWASP scan
        CI->>VC: build console previews
        CI->>EC2: pull image · restart
    end
    EC2-->>CI: health rollup
    VC-->>CI: preview URLs
    CI-->>GH: green status
```

## Environments

| Environment | Purpose | Trading mode |
|---|---|---|
| `dev` | Laptop · seeded merchants | Sandbox rails |
| `staging` | Mirror of prod · live test merchants | Sandbox rails |
| `prod` | Regulated tenant · live merchants + customers | Live rails |

## RBI DLG boundary

The credit pillar is intentionally a thin, audit-rich layer. Lending, KYC of borrower, recovery, and disbursal sit with the **regulated entity** (the partner bank or NBFC). MerchantBot's role is to:

1. Build the underwriting evidence pack from operational data
2. Take AA-scoped consent before sharing anything
3. Hand the pack to the regulated lender via signed APIs
4. Auto-expense EMIs back into the merchant's books to prevent hidden debt

This deliberate separation is what makes the platform shippable inside DPDP + RBI DLG without endless legal review.

## Operational guarantees

- 🔁 Rolling restarts behind ALB (no merchant-visible downtime)
- 🪪 RBAC at the API boundary; never trusted from the client
- 🧾 Per-event audit log with WhatsApp message ID, intent, tool used, outcome
- 🔐 KYC documents encrypted at rest, scoped to AA consent windows
- 🛰️ Bot orchestrator gracefully degrades to scripted flows if the LLM rail is slow
