# 🛡️ Compliance Posture

> Day-one compliance, not retrofitted after launch. Every concern below has a corresponding schema, code path, and CI gate in the private engineering repository.

## Regulatory frameworks addressed

| Framework | Scope | Our posture |
|---|---|---|
| 🇮🇳 **DPDP Act 2023** | Personal data protection | Purpose-scoped consent, data minimization, right-to-erasure, grievance officer |
| 🇮🇳 **RBI Digital Lending Guidelines** | Regulated lending via digital platforms | LSP-style architecture, lender-of-record disclosure, KFS, grievance rails |
| 🇮🇳 **RBI DLG (Default Loss Guarantee)** | First-loss arrangements between platforms and lenders | Operator-level ledger, separate from merchant billing, auditable accrual |
| 🇮🇳 **Account Aggregator (AA)** framework | Consented financial data sharing | AA-compatible consent artefact schema, handle columns ready |
| 🇮🇳 **GST + E-Invoice** | Tax compliance for shop sales | Gapless invoice numbering, auto-IRN, credit notes, HSN rollup |
| 🌐 **PCI DSS** | Card data | Scope contained via payment gateway hosted pages — we never touch card data |
| 🌐 **WhatsApp Business Policy** | Messaging policy | Template approval tracking, 24h window enforcement, rate-limit compliance |

---

## Privacy — DPDP alignment

### Purpose-scoped consent
Every customer interaction with an outbound use case requires explicit consent for that purpose, separately:

- `service` — implicit consent when the customer initiates the conversation (24-hour window)
- `marketing_whatsapp` — explicit consent for WhatsApp marketing nudges
- `marketing_sms` — explicit consent for SMS marketing
- `marketing_email` — explicit consent for email marketing
- `ads_audience_export` — explicit consent to be included in Meta/Google custom audiences
- `loan_underwriting` — explicit consent for data share with partner lenders (pre-consent or on-demand)
- `loan_servicing` — explicit consent for servicing-time data use
- `monitoring` — explicit consent for post-disbursal monitoring
- `renewal` — explicit consent for loan renewal assessment

A customer who has consented to `service` but not `marketing_whatsapp` **can** receive a reply to their own message but **cannot** receive any proactive marketing nudge — enforced at the data layer, not at the application layer.

### Exactly-one-active-per-purpose
At the database level, a partial unique index ensures exactly one active consent per `(customer, purpose)` tuple at any time. This prevents accidental duplicate consents, stale consents, or consent "overwriting" bugs.

### Revocation is permanent + cascading
Revoking a consent does not UPDATE the existing row — it inserts a new revoked row, preserving the full audit chain. The revocation propagates to downstream processors:

- Ads audience exports → customer removed within ≤ 60 seconds (SLO)
- Nudge scheduler → future nudges suppressed
- Packet assembler → sections outside scope redacted
- Machine learning pipelines → customer removed from training data

### Data minimization at the packet layer
When an underwriting packet is assembled for a lender, the consent's `scope` field specifies which data categories the lender is allowed to see. Any section outside scope is redacted from the packet before delivery — not filtered at the UI layer, filtered at the source.

### PII redaction on every LLM prompt and log line
A PII redactor runs on every prompt sent to the AI model and every log line written anywhere in the system. Phone numbers, email addresses, GSTINs, PANs, addresses, and other identifiers are masked before they leave the process.

### Right to erasure
A dedicated API endpoint lets a merchant or customer erase their data. The erasure cascades across all domain tables while preserving anonymized aggregates needed for regulatory retention.

### Grievance officer
A designated grievance officer is contactable through the platform. DPDP timelines for acknowledgement and resolution are tracked in the grievance table.

### Cross-border data
All data processing happens in AWS `ap-south-1`. The only cross-border surface is LLM inference via Bedrock — which also operates in `ap-south-1` with no data transfer outside the region.

---

## Payment + tax compliance

### PCI DSS scope containment
MerchantBot never processes raw card data. All card flows go through the payment gateway's hosted pages or SDK. Only **tokenized references** reside in our database (e.g., last 4 digits, card network, token ID). This keeps PCI scope at SAQ-A level — the lightest possible compliance tier.

### KYC document handling
KYC documents (PAN, bank proof, address proof, GSTIN proof, selfie) are stored in a **separate encrypted S3 bucket** with tighter IAM controls than the general media bucket. Access is audited via a dedicated log table. Retention policy applies.

### GST invoice numbering (gapless, sequential)
Tax invoice numbers within a series are strictly sequential and gapless. A Postgres advisory lock serializes concurrent inserts for the same `(shop, series)` combination. There can be no gaps, ever. Cancelled invoices retain their numbers — corrections go through credit notes.

### E-invoice IRN generation
When the shop is e-invoice-applicable (configurable, defaults based on turnover threshold), invoice issuance triggers an async IRN generation job. Retry logic handles transient IRP (Invoice Registration Portal) failures. Failures do not invalidate the invoice — they queue for retry and surface to the merchant.

### Credit notes are the only path to "edit" an invoice
An issued invoice is immutable. Any correction goes through a credit note, which issues against the original invoice with its own sequential number. The original IRN is cancelled on the IRP if applicable.

---

## Lending compliance — RBI Digital Lending Guidelines

### Lender of record disclosure
Every loan-related customer touch (WhatsApp message, email, dashboard UI) carries the partner bank's name prominently. The nudge template library injects a mandatory `loan_disclosure_footer` variable on all loan-related templates. MerchantBot is clearly identified as the LSP, never as the lender.

### KFS (Key Fact Statement)
The `loans` table has a `kfs_ref` column from day zero. KFS generation and delivery ship with the dedicated lending release (separate design doc). The format and content are controlled by the partner bank.

### Grievance redressal
First-class grievance table with status, assigned officer, timestamps, resolution notes. Partner bank's grievance officer contact is surfaced to the customer at the first loan-related touch.

### Recovery fair practice
Append-only `recovery_contact_log` table logs every collection contact attempt with channel, timestamp, script version, outcome. A script template library (shipped with the lending release) enforces fair-practice messaging.

### DLG accounting
If a partnership includes a Default Loss Guarantee, the operator-level ledger has dedicated entry types (`dlg_accrual`, `dlg_release`, `dlg_claim`). These entries are separate from merchant billing and auditable per RBI guidelines.

### No hidden debt
When a partner-bank loan is disbursed through the platform, the repayment schedule **automatically becomes a recurring expense in the merchant's own books** with category `loan_emi`. The next lender assessing the merchant sees existing debt burden in the DSCR calculation — without the merchant having to disclose anything. This is the single mechanism that makes the lending rail self-correcting.

### Audit immutability
All lending-related audit events flow to an append-only audit store. No admin can modify or delete a lending audit entry.

---

## Platform messaging compliance

### WhatsApp Cloud API policy
- **24-hour service window** enforced: free-form messages only inside 24 hours of customer's last inbound message
- **Approved templates only** for proactive marketing / utility / authentication outside the window
- **Template approval sync** with Meta, tracking approval state
- **Rate limits respected** per Meta's tier-based sending limits
- **Template quality guardrails**: low-propensity sends are suppressed before they reach Meta, protecting the WABA's sending reputation

### No spam
- Every outbound nudge runs through a 5-gate check before dispatch
- Propensity threshold ensures we don't send low-value messages that would degrade template quality
- Merchants cannot override the consent gate or the propensity gate — even for "manual" nudges

---

## Observability and audit

- **Langfuse** traces every LLM interaction end to end
- **Prometheus + Grafana** dashboards for cost, wallet, billing, commerce ops, payments, ads, cashflow, lending readiness, platform health
- **Append-only audit log** for admin actions, consent access, finops access, exports
- **Correlation IDs** (W3C trace context) propagate from inbound webhook through every downstream service
- **Daily reconciliation drill** catches drift in wallets, invoices, settlements
- **CI-enforced invariants**: the Lending Coupling CI Test ensures no upstream change silently breaks the data contract that lending depends on

---

## Security review checklist (pre-go-live)

- [ ] OWASP Top 10 scan clean
- [ ] Authorization matrix: every route × every persona tested
- [ ] PII data map produced and approved
- [ ] DPDP compliance reviewed with counsel
- [ ] Secret manager integration verified — no secrets in code or database
- [ ] Dependency scan clean
- [ ] PG PCI scope contained — verified no card data touches our servers
- [ ] AA readiness reviewed
- [ ] RBI DLG boundaries reviewed with counsel
- [ ] Backup + restore drill completed in staging
- [ ] Load test at target scale meets all SLOs
- [ ] Grievance officer designated and contactable

---

## What's in the private repository

The private engineering repository contains:

- Full database schemas with every compliance-relevant column
- Exact consent lifecycle code paths
- Authorization matrix test
- Lending coupling CI test
- PII redactor implementation
- Audit log schema and retention policies
- RBI DLG boundary review document template

Available to qualified diligence partners under NDA.
