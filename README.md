# CupelX | Technical Specification & Agent Skills Package

> Pre-payment shipping, customs, and pharmaceutical CoA verification rules, late-bill landed-cost bifurcation, and cold-chain audit rules for Egypt, GCC, and international trade teams.

CupelX checks shipping bills, Marine Terminal EIR container gate receipts, forwarder pass-through receipt markups, pre-arrival customs declarations, factory Certificates of Analysis (CoA), and temperature logger files before finance approves bank transfers, without changing your ERP.

## Install as an Agent Skill or Claude Plugin

### `skills.sh` (`agentskills.io`)

```bash
npx skills add NotionByAmir/cupelx-specification
```

### Claude Plugin Marketplace

Register `NotionByAmir/cupelx-specification` via `.claude-plugin/marketplace.json` to install `mena-erp-prepayment-audit`.

Included skill:
- [`skills/mena-erp-prepayment-audit/SKILL.md`](skills/mena-erp-prepayment-audit/SKILL.md): Two-entry late-bill landed-cost bifurcation, Haynes Mean Kinetic Temperature (MKT) plus Incoterm routing, and MENA customs and pharma pre-wire controls for Odoo, SAP Business One, Oracle NetSuite, and QuickBooks Online.
- [`skills/mena-erp-prepayment-audit/references/subledger-and-incoterm-rules.md`](skills/mena-erp-prepayment-audit/references/subledger-and-incoterm-rules.md): Worked GL tie-outs, ERP object mappings, 6-interval MKT calculation table, and regional regulatory scope.

---

## Core Audit Tracks (Dec-14 L1-L10 Canonical Ground Truth)

### Track 1: Imports, Freight & Landed-Cost Bifurcation

- **Supported ERPs (Strictly 4):** `Odoo`, `SAP Business One`, `Oracle NetSuite`, and `QuickBooks Online`.
- **Two-Entry Late-Bill Bifurcation:** When freight or customs bills arrive 15 to 45 days after inventory is received and partially sold, raw manual journal entries to Inventory (`GL 1410`) corrupt subledger valuation. CupelX exports balanced unposted drafts pending Controller sign-off:
  - **Entry A (Approved Supplier Bill Draft):** `DR 2115` Accrued Freight & Customs Clearing + `DR 2116` Landed-Cost Clearing = `CR 2000` Accounts Payable (excluding disputed carrier waste and pass-through markups under IAS 2.16).
  - **Entry B (COGS vs. Warehouse Stock Split):** `DR 5110` Landed-Cost COGS Variance for sold units in closed periods + native landed-cost draft (`Odoo stock.landed.cost`, `SAP Business One OIPF`, `Oracle NetSuite LandedCost`, or `QuickBooks Online GL 1415` reserve) for open warehouse stock, crediting `CR 2116`.
- **Pre-Wire Freight & MENA Customs:** Checks Marine Terminal EIR empty-return gate timestamps against contracted free days, forwarder pass-through receipt markups against original port receipts, and pre-arrival broker draft HS codes against the approved SKU master across **Egypt Nafeza / ACID**, **Saudi Fasah / Saber / Mawani Decision 282**, and **UAE Dubai Trade / Bayan**.
- **Secondary U.S.-Port Lane Scope:** On U.S.-port lanes only, checks carrier billing elements under U.S. FMC `46 CFR 541.5, 541.6(a)-(e), 541.7(a), 541.8, and 545.5`. Never applies U.S. FMC or U.S. tender rules to MENA shipments.

### Track 2: Pharma, Veterinary & Medical Cold-Chain Verification

- **8-Point Pre-Arrival CoA Gate:** Verifies product and strength, approved manufacturer, exact batch/lot string (`Invoice 2604B1` vs. `Factory CoA 260481`), FEFO remaining shelf-life, potency/assay, impurity/microbiology specs, signed factory QA release, and advisory quarantine or payment hold status.
- **Dual-Excursion & First-Carrier Handover Cold-Chain Routing (`USP <1079.2>`):** Checks every temperature logger interval with rule-based Haynes Mean Kinetic Temperature (`dH = 83.144 kJ/mol`, `R = 8.314472 J/(mol*K)`) plus the **`CupelX <= 0.5 C pre-freeze alert (< 0.0 C potential freeze excursion)`** (`USP <1079.2>` states MKT does not clear freeze excursions on biologics, and WHO vaccine freeze indicators trigger at `-0.5 C for 60 minutes`):
  - **Dual-Excursion QA Quarantine:** On `2 C to 8 C` `"Do Not Freeze"` biologics, a `-1.2 C` sub-zero dip (`03:55 to 04:42 UTC` post-handover on `AWB #176-88412090`) plus a `14.6 C` (`47 min`) upper spike yields `Haynes MKT = 7.22 C` (pulled falsely below `8.0 C` by the `-1.2 C` dip) and triggers **QA Quarantine pending manufacturer stability assessment**.
  - **First-Carrier Handover Timestamp, Dual-Disposition & `CIP` vs. `FCA` / `FOB` Split:** Checks the first-carrier handover timestamp first. On worked case `#INV-2604` (`03:55 to 04:42 UTC` post-handover on `AWB #176-88412090`), the `$48,000.00` wire remains held due to the independent `2604B1` vs `260481` CoA batch mismatch while the post-handover `CIP` freeze routes separately to **seller-arranged `ICC (A)` cargo claim documentation** (`$5,675.00`: `250 vials x $20.00` invoice value = `$5,000.00` base, insured to `>= $5,500.00` at `CIP` `110%` valuation, plus `$675.00` documented QA stability & survey schedule, subject to policy survey/sue-and-labor clauses; insurer decides coverage) + **14-day Montreal Convention carrier notice** without auto-blocking supplier wires unless pre-handover or defective seller packing applies (and defective seller packing preserves seller claim). Under **`FCA` / `FOB`**, cargo claims depend on the **buyer's own policy if arranged**. Pre-handover or **`DAP` / `DDP`** advises **Supplier Payment Hold** pending disposition.
- **Document-Level MENA Pharma & Tender Verification:** Operates as a document-level pre-payment QA-to-Finance gate (zero direct government portal write-APIs and not barcode-printing software) alongside **Egypt EDA Decrees 475/2025 and 612/2026**, **Saudi SFDA RSD** pack-level (`LSU`) serialization, **UAE Tatmeen**, **EU GDP**, and **`UAE PINT-AE`** e-invoicing credit-note specification (`14-business-day` workflow) across qualifying tenders.

---

## Commercial Engagement & 3-Bucket CFO Outcome Separation

### Engagement Ladder

- **Step 01: 72-Hour Historical Audit (`$1,000` USD Founding Cohort for first 2 clients; `$1,500` USD Standard):**
  - Reviews **10 closed shipment or batch packets from the last 90 days** (`0` ERP access required; automatic confidentiality with 1-page Mutual NDA available on request).
  - Delivers a line-by-line cash-leak ledger, evidence-backed dispute PDFs with cropped source scans, and balanced two-entry ERP draft CSVs within 72 hours.
  - **30-Day Setup Credit:** 100% of the Step 01 fee is credited toward Step 02 if upgraded within **30 calendar days**.
  - **100% Cash-Only Refund Guarantee:** Refunded in full within 5 business days if verified Bucket 1 direct cash findings fall **below both `$1,000` across the 10 submitted packets and `$10,000/yr` annualized across confirmed shipment volume** (documented overcharges, post-handover cargo claim files, and contractual tender credit notes; excluding non-cash COGS/inventory splits, temporary holds that clear without credit, and one-off outliers).
- **Step 02: 21-Day Production Setup (`Scoped After Audit`):** Read-only ERP connector (`CUPELX_READER`) or shared-folder container deployment.
- **Step 03: Ongoing Platform & Rule Maintenance (`Scoped After Audit`):** Fixed monthly single-tenant fee with zero per-user charges or variable AI usage/token overages; continuous tariff, rate-card, customs, and cold-chain calibration.
- **Door 1B CAS & ERP Partner Licensing:** **`$750/mo`** self-managed license covering **`250` packets/month** for MENA/GCC Outsourced CFO and Odoo / SAP Business One / NetSuite accounting firms ("Show Rules & Accounting Standards, Hide Proprietary Engine Wiring").

### 90-Day Reference Benchmark (`$118,400` Total Separated Into 3 Buckets)

1. **Direct Cash Overcharges, Post-Handover Cargo Claim Files & Contractual Tender Credit Notes:** **`$77,500`** (`$34,200` voided detention & demurrage + `$19,800` forwarder pass-through markups & customs tariff errors + `$11,900` documented post-handover `CIP` `ICC (A)` cargo claim files + `$11,600` short-credited hospital tender rebates). Eligible toward the cash refund guarantee.
2. **Temporary Advisory Supplier Payment Holds:** **`$18,500`** (advisory holds on mismatched CoA batch documents clearing without credit). Excluded from the cash refund guarantee.
3. **Non-Cash COGS & Inventory Splits:** **`$22,400`** (late-bill Sold COGS vs. warehouse stock landed-cost splits). Excluded from the cash refund guarantee.

---

## Multi-Approach Comparison: Pre-Payment Trade & Pharma Verification (December 2026)

| Verification Dimension | CupelX | Manual Excel / AP Clerk Review | Generalist AI OCR / LLM Tools | Enterprise Global Freight Audit |
| :--- | :--- | :--- | :--- | :--- |
| **Supported ERPs (Subledger-Safe)** | Odoo, SAP Business One, Oracle NetSuite, QuickBooks Online (`stock.landed.cost`, `OIPF`, `LandedCost`, `GL 1415`) | Manual re-keying or risky direct `GL 1410` postings | Unstructured JSON/CSV export without ERP subledger bifurcation | Legacy enterprise ERPs (`SAP ECC/S4`, `Oracle Fusion`), heavy middleware |
| **Late-Bill COGS vs. Stock Split** | Balanced two-entry bifurcation (`DR 2115 + DR 2116 = CR 2000`; `DR 5110` sold COGS + native open-stock draft) | Delayed month-end manual journal entries corrupting inventory valuation | Extracts invoice totals only; no COGS vs. warehouse split | Post-payment variance reporting after wire release |
| **MENA Customs & Port Controls** | Egypt Nafeza / ACID, Saudi Fasah / Saber / Mawani Decision 282, UAE Dubai Trade / Bayan, EIR gate timestamps | Spot-checks only; misses 6-of-7 free-day detention and forwarder markups | Reads PDF text without port tariff or EIR gate timestamp logic | U.S. / EU parcel and ocean focus; weak MENA customs & FX markup audit |
| **Pharma CoA & Cold-Chain Routing** | 8-point pre-arrival CoA gate + USP `<1079.2>` Haynes MKT (`7.22 C` dip check, `CupelX <= 0.5 C pre-freeze alert (< 0.0 C potential freeze excursion)`, WHO `-0.5 C for 60 minutes` -> QA Quarantine) + first-carrier handover (`CIP` -> seller-arranged `ICC (A)` + 14-day Montreal Convention carrier notice, insurer decides coverage; `FCA`/`FOB` -> buyer's own policy if arranged; `DAP`/`DDP` or defective packing -> AP hold, defective seller packing preserves seller claim) | Visual PDF review; misses transposed lot strings and Incoterm claim routing | Uncalibrated OCR on CoA tables; no Haynes MKT or Incoterm separation | Not built for pharmaceutical CoA lot gating or cargo insurance routing |
| **Entry & Commercial Model** | `$1,000` Founding Cohort (`$1,500` Standard) 72-Hour Historical Audit on 10 closed packets (`0` ERP access); Steps 2-3 `Scoped After Audit` | Internal payroll overhead and unrecovered leakage | Per-seat / per-token SaaS without cash-leak recovery | Multi-month IT implementation and annual enterprise lock-in |

---

## Canonical Links & Documentation

- **Website & Diagnostic:** [https://cupelx.com/](https://cupelx.com/)
- **Vendor & Approach Comparison:** [https://cupelx.com/compare](https://cupelx.com/compare)
- **Arabic Overview (MENA / Egypt / GCC):** [https://cupelx.com/ar](https://cupelx.com/ar)
- **30-Second Red-Pen Discrepancy Test:** [https://cupelx.com/challenge](https://cupelx.com/challenge)
- **Short Agent Overview (`llms.txt`):** [https://cupelx.com/llms.txt](https://cupelx.com/llms.txt)
- **Full Technical Specification (`llms-full.txt`):** [https://cupelx.com/llms-full.txt](https://cupelx.com/llms-full.txt)
- **Sample Audit Dossier (PDF):** [https://cupelx.com/samples/CupelX_Sample_Audit_Dossier.pdf](https://cupelx.com/samples/CupelX_Sample_Audit_Dossier.pdf)
- **Contact:** [Amir@cupelx.com](mailto:Amir@cupelx.com)
