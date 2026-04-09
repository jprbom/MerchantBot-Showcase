# 🌍 Market Opportunity

## India's retail shape

```mermaid
pie title India retail (GMV) — 2024 rough estimate
    "Neighborhood shops (~13M)" : 72
    "Organized modern trade" : 18
    "E-commerce" : 10
```

Neighborhood retail — **kirana, chemist, bakery, stationery, tiffin, milk, fresh produce, household, small electronics** — serves ~90% of India's daily consumption. These shops handle:

- ~$700 billion in annual GMV
- ~300 million customers every day
- ~50 million direct employees
- More footfall than all e-commerce in India combined

And yet, **less than 3% of them have any software** beyond a basic invoicing app. Most operate on:
- Paper ledgers for credit
- WhatsApp groups for orders
- Cash + UPI for payments
- Gut instinct for stock and pricing
- Personal loans for working capital

## The underwriting gap

```mermaid
flowchart LR
    classDef gap fill:#ef4444,stroke:#7f1d1d,color:#fff
    classDef have fill:#10b981,stroke:#064e3b,color:#fff

    A[~50M MSME shopkeepers]:::gap --> B[Traditional banks say:<br/>No credit history]:::gap
    B --> C[Informal lenders at 36-60% APR]:::gap
    A -.->|what they actually need| D[₹30k–₹5L working capital<br/>15-90 day tenor]:::have
    D -.->|we provide| E[Real cashflow signal<br/>from their operations]:::have
```

### Why traditional underwriting fails here

1. **Thin credit files** — most shopkeepers don't have 2+ years of bureau history
2. **Bank statements are misleading** — cash deposits, personal expenses, family transfers muddy the picture
3. **GST filings are point-in-time** — they don't reveal daily cashflow stability
4. **No operational visibility** — the bank has no way to monitor the merchant after disbursement
5. **Hidden debt** — borrowers rarely disclose existing informal loans

### What MerchantBot changes

| Traditional | MerchantBot |
|---|---|
| Bank statement from 6 months ago | Real-time settlement data |
| Self-declared revenue | Verified PG settlements |
| Self-declared expenses | Tracked via receipts + recurring templates |
| No DSCR visibility | Continuous DSCR computation |
| Hidden EMIs | Loan EMIs auto-expense into books |
| One-time underwriting | Continuous monitoring |
| Paper KFS | Digital KFS + e-sign |
| No operational relationship | Platform operates the shop |

---

## TAM / SAM / SOM

<table>
<tr>
<td valign="top" width="33%">

### 🌐 TAM
**$30B+ annual opportunity**

- 13M neighborhood shops
- ~$2,300/year average software + embedded finance value
- Combined SaaS fees + commerce transaction fees + lending origination fees + servicing spread

</td>
<td valign="top" width="33%">

### 🎯 SAM
**~$8B annual opportunity**

- 5M WhatsApp-first shops (digital owner, urban/semi-urban)
- Already using UPI
- Already running a WhatsApp business number
- Willing to pay for software

</td>
<td valign="top" width="33%">

### 🏆 SOM (Year 3)
**~$75M annual opportunity**

- 50k active merchants
- ₹500 Cr ($60M) of working capital originated through partner banks
- ₹50 Cr ($6M) platform revenue from subscriptions + transaction fees + lending spreads

</td>
</tr>
</table>

---

## Adjacent plays we will NOT chase (day one)

- ❌ **D2C brand tooling** — crowded, thin margins, global competition
- ❌ **Last-mile delivery** — capital-heavy, logistics is not our moat
- ❌ **Consumer-facing marketplace** — not our wedge; we enable shops, we don't disintermediate them
- ❌ **Cross-border payments** — compliance complexity, different customer
- ❌ **Credit for end-customers** — different risk profile, different rails

Focus wins. Neighborhood retail + embedded SMB credit is enough work for a decade.

---

## Why now

```mermaid
timeline
    title Enabling rails now mature
    2016 : UPI launch
    2018 : GST launch
    2019 : Account Aggregator framework
    2020 : WhatsApp Business API public access
    2022 : OCEN 1.0 credit marketplace
    2022 : RBI Digital Lending guidelines
    2023 : DPDP Act passed
    2023 : E-invoice mandate extended to ₹5Cr+
    2024 : WhatsApp Cloud API mainstream adoption
    2024 : OCEN 4.0 release
    2024 : AA framework reaches scale
    2025 : Cost of LLM inference drops 10x
    2026 : MerchantBot launches ← _you are here_
```

Every rail we depend on — UPI, GST, WABA, AA, OCEN, DPDP, DLG, Bedrock — is now production-ready. MerchantBot is the last mile that **assembles** them into something a shopkeeper can use.

---

## Competitive landscape

<table>
<tr>
<th>Segment</th>
<th>Examples</th>
<th>What they solve</th>
<th>What they miss</th>
</tr>
<tr>
<td>POS apps</td>
<td>Khatabook, Vyapar, myBillBook</td>
<td>Invoicing, ledgers</td>
<td>No commerce, no credit rail, no AI, no WhatsApp-native</td>
</tr>
<tr>
<td>WhatsApp commerce builders</td>
<td>BiK, WATI, AiSensy</td>
<td>Chatbot + broadcast</td>
<td>No commerce domain, no payments, no credit, no FinOps</td>
</tr>
<tr>
<td>Retailer e-commerce</td>
<td>Dukaan, Shopify Lite</td>
<td>Online store</td>
<td>Not WhatsApp-native, no credit, no operational finance</td>
</tr>
<tr>
<td>MSME lending apps</td>
<td>Lendingkart, NeoGrowth, Indifi</td>
<td>Working capital loans</td>
<td>No operational platform, static underwriting, no continuous monitoring</td>
</tr>
<tr>
<td>Distributor ERPs</td>
<td>Udaan, Jumbotail</td>
<td>Supplier marketplace</td>
<td>Not shop-facing, no conversation layer, no credit</td>
</tr>
<tr>
<td><strong>MerchantBot</strong></td>
<td></td>
<td><strong>All of the above, unified on one data spine</strong></td>
<td></td>
</tr>
</table>

The moat is integration depth, not any single feature. No competitor combines WhatsApp commerce + GST invoicing + PG reconciliation + FinOps + propensity ML + consent-scoped underwriting on a single coupled stack.
