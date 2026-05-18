# MerchantBot — Tech Stack

## Surfaces

| Surface | Tech |
|---|---|
| Merchant chat | WhatsApp Business Cloud API (native, no third-party wrapper) |
| Tablet POS | React 18 + PWA shell |
| Merchant console | React 18 + Vite |
| Bank · NBFC partnership console | React 18 + Vite |

## Bot & orchestration

| Component | Tech |
|---|---|
| Bot framework | Python 3.11 + FastAPI |
| Dialog manager | In-house state machine |
| Intent + entity | Lightweight classifier → embedding fallback → LLM tier |
| Tool routing | Function calling via Bedrock multi-model |
| OCR vision | Tesseract 5 (zero API cost) for screenshots / forms |
| LLM | AWS Bedrock — multi-model routing (Claude · Llama · Haiku class) |

## Five pillars

| Pillar | Notable tech |
|---|---|
| 🛒 Commerce | Catalog, orders, POS, ETA engine |
| 💳 Payments | UPI, cards, COD, GST + e-invoice IRN, settlement reconciliation |
| 📣 Growth | Meta Marketing API, Google Ads API, radius-targeted creative |
| 📊 Finance | Cashflow engine, DSCR, ROI by channel, supplier-payables tracker |
| 🏦 Credit | AA-scoped consent, evidence-pack builder, partner-bank handoff |

## Data plane

| Component | Choice |
|---|---|
| Primary store | PostgreSQL (~90 tables) |
| Cache · sessions | Redis 7 |
| Object store | S3 (media · invoices · KYC) |
| Event bus | In-process pub/sub with 23 namespaces (NATS-compatible interface) |

## Infra

| Concern | Tech |
|---|---|
| Backend hosting | AWS EC2 + ALB |
| Database | AWS RDS for PostgreSQL |
| Cache | AWS ElastiCache (Redis) |
| LLM | AWS Bedrock |
| Frontend hosting | Vercel |
| CI/CD | GitHub Actions |
| Containers | Docker |
| Observability | Health + per-pillar metrics + event-bus tracing |

## Compliance posture

| Concern | Implementation |
|---|---|
| Personal data | DPDP-aligned · purpose limitation · consent capture |
| Lending boundary | RBI DLG · regulated entity owns the loan |
| Underwriting evidence | AA-scoped pulls with explicit per-bank consent |
| Hidden-debt prevention | Disbursed EMIs auto-expensed in merchant books |
| Audit | Per-event log with WhatsApp message ID, intent, tool, outcome |

## Not in scope here

The exact dialog templates, the per-bank evidence-pack spec, the credit-scoring formula, and the partner-bank API contracts live in the private engineering repository. Diligence under NDA — see the README.
