# ❓ FAQ

## Product

**Q: Is this a chatbot builder?**
No. Chatbot builders sell you a tool; MerchantBot is a complete commerce + finance + credit platform where the WhatsApp assistant is one interaction channel among several. The conversation layer is the easiest part of what we do, not the hardest.

**Q: Do shopkeepers have to learn new software?**
No. Their customers message them on WhatsApp like always. The merchant web console is used for occasional setup and oversight; the daily operation is chat-driven.

**Q: What about illiterate or low-literate shopkeepers?**
Hindi + English day one, with voice input for catalog upload. Expansion to other Indic languages lands in a subsequent release.

**Q: Will this work in rural India?**
Our wedge is urban and semi-urban shops with existing digital payment adoption. Rural expansion is a year-2 initiative, not a day-one focus.

**Q: How is this different from Dukaan / BiK / Khatabook / AiSensy?**
Each of those owns a slice — online store, chat broadcast, ledger, nudge — and misses the others. Nobody combines WhatsApp commerce + GST invoicing + PG reconciliation + FinOps + propensity ML + consent-scoped lending underwriting on one stack. The integration depth is the moat.

---

## Technology

**Q: Is this built on GPT / Claude / Gemini?**
The AI layer uses a multi-model routing approach via AWS Bedrock, with Claude as the current primary. The model is swappable; the architecture is not locked to any single provider.

**Q: How do you prevent the AI from hallucinating prices or stock?**
The AI assistant can never quote a price, stock level, or discount without calling a deterministic tool that reads from the database. Every reply is post-processed by a guardrail that cross-checks the text against tool responses. Any mismatch is rewritten.

**Q: What about data leakage through LLM prompts?**
A PII redactor runs on every prompt before it leaves our process. Phone numbers, emails, GSTINs, and other identifiers are masked. Full traces are stored in Langfuse (self-hosted in `ap-south-1`) for audit.

**Q: Where does data live?**
All production data lives in AWS `ap-south-1` (Mumbai). No cross-border transfer except LLM inference via Bedrock, which is also `ap-south-1`.

**Q: What's the tech stack?**
Disclosed in general terms: Python backend, React frontend, PostgreSQL, Redis, AWS Bedrock, Terraform, Docker. Detailed stack, module layout, and source architecture are in the private repository under NDA.

---

## Lending

**Q: Is MerchantBot an NBFC?**
No. We operate as an LSP (Loan Service Provider) — origination, servicing, monitoring rail. The regulated lender — a partner bank or NBFC — remains the lender of record for every loan.

**Q: How do you comply with RBI Digital Lending Guidelines?**
Lender-of-record disclosure, KFS delivery, grievance redressal rail, recovery fair-practice log, DLG accounting separation, audit immutability — all first-class from day zero. Full detail in [compliance-posture](compliance-posture.md).

**Q: What's the Account Aggregator integration status?**
Our consent artefact schema is AA-compatible — handle columns, fetch-count enforcement, scope JSON. The actual AA client integration (connecting to a Sahamati-certified FIU gateway) ships with the dedicated lending release.

**Q: How do you prevent "hidden debt" — a borrower with existing loans?**
When a partner-bank loan disburses through the platform, the repayment schedule automatically posts as a `recurring_expense` in the merchant's own books with category `loan_emi`. The next lender assessing that merchant sees existing debt burden in their DSCR calculation without the merchant having to disclose anything. This is the single most important innovation in our lending rail.

**Q: Who bears default loss?**
The partner lender — they're the lender of record. If a partnership includes a Default Loss Guarantee (DLG), it's structured separately per RBI guidelines and tracked in the operator ledger, never commingled with merchant billing.

**Q: What loan products do you support?**
Working capital line, inventory finance, festival top-up, marketing spend credit. The exact set depends on the partner bank's appetite and the merchant's risk profile.

---

## Commercials

**Q: How does MerchantBot make money?**
Multiple revenue lines:
1. **SaaS fee** — monthly subscription per shop
2. **Usage-based fees** — WhatsApp message throughput, ad spend pass-through with margin, LLM token pass-through with margin
3. **Transaction fees** — basis points on PG volume (where applicable)
4. **Lending origination / servicing spread** — when partner bank loans are originated through the rail

**Q: How much does a shop pay per month?**
To be disclosed under NDA. Pricing is designed to be SMB-friendly with a clear path from "free trial" to "paid tier" as the merchant's business grows.

**Q: Is there a free tier?**
Planned: onboarding + first 30 days free, then a graduated subscription model.

**Q: What's the unit economics picture?**
To be disclosed under NDA.

---

## Founder & team

**Q: Who's building this?**
[Prashant Jagtap](https://github.com/jprbom) — founder, product, architecture. Detailed bio and co-founder/advisor disclosure are shared under NDA.

**Q: Is this backed?**
Currently bootstrapped. Seeking seed round. See [the README](../README.md#-what-were-looking-for) for what we're looking for.

**Q: How far along is the build?**
Full system design is complete. Implementation plans are ready (13 sub-plans, ~16 week execution arc). Code build has not yet begun. **This is a rare opportunity to join at the "design locked, execution about to start" inflection point.**

---

## Engagement

**Q: Can I see the private repository?**
For qualified investors and BFSI partners, yes — under NDA. Start the conversation by opening an issue on [this showcase repo](https://github.com/jprbom/MerchantBot-Showcase) or reaching [@jprbom](https://github.com/jprbom) directly.

**Q: Can I join the pilot as a merchant?**
Pilot merchant enrollment opens when the first module ships (estimated ~8 weeks from execution start). Open an issue to register interest early.

**Q: Can I partner as a lender?**
Yes. Start the conversation via GitHub issue or direct contact. See [BFSI partnership](bfsi-partnership.md) for structure.

**Q: Can I invest?**
Yes. Open an issue or reach [@jprbom](https://github.com/jprbom). We'll share the full investor deck and data room under NDA.

**Q: Can I clone this repository and use the designs?**
No. All content in both the public showcase and the private engineering repository is proprietary and confidential. See LICENSE files for details.
