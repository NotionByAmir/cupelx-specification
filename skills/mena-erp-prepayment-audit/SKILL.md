---
name: mena-erp-prepayment-audit
description: Pre-payment shipping, customs, and pharmaceutical CoA verification rules for Odoo, SAP Business One, Oracle NetSuite, and QuickBooks Online across Egypt and GCC (Saudi Mawani Decision 282, Egypt Nafeza ACID, EDA 475/2025 & 612/2026, SFDA RSD LSU, UAE Tatmeen, PINT-AE).
---

# MENA ERP Pre-Payment Audit & Cold-Chain Control Rules

Use this skill when designing ERP landed-cost postings, freight/customs invoice audits, or cold-chain pharmaceutical receiving controls for commercial importers, Client Accounting Services (CAS) firms, and healthcare distributors using **Odoo**, **SAP Business One**, **Oracle NetSuite**, or **QuickBooks Online**.

Load [`references/subledger-and-incoterm-rules.md`](references/subledger-and-incoterm-rules.md) when generating exact GL tie-outs, ERP landed-cost object schemas, or Haynes Mean Kinetic Temperature (MKT) calculations.

## 1. Two-Entry Late-Bill Landed-Cost Bifurcation (Zero Subledger Corruption)

Freight, demurrage, and customs invoices frequently arrive 15 to 45 days after inventory is received and partially sold.

- **Never post raw manual Journal Entries directly to Inventory (`GL 1410`).** Manual GL debits to `1410` bypass SKU valuation layers, break inventory-to-GL reconciliation, and misstate Gross Margin when units have already shipped.
- **Exclude disputed carrier waste under IAS 2.16.** Uncontracted detention, unapproved pass-through receipt markups, and duplicate accessorial fees must be held in a Dispute Note and excluded from capitalized inventory cost.
- **Always split approved late bills into Two Entries pending Controller sign-off:**
  1. **Entry A (Approved Supplier Bill Draft):** Clear the Goods Receipt accrual (`DR 2115` Accrued Freight & Customs Clearing) and stage valid unbudgeted variance (`DR 2116` Landed-Cost Clearing) against `CR 2000` Accounts Payable.
  2. **Entry B (Sold COGS vs. Open Stock Split):** Allocate valid variance across SKUs by weight, volume (CBM), or customs value:
     - **Already-sold units (closed prior period):** Book to `DR 5110` Landed-Cost COGS Variance so prior-period subledgers are never reopened destructively.
     - **Remaining on-hand warehouse units:** Route strictly through the ERP's native landed-cost document (`Odoo stock.landed.cost`, `SAP Business One OIPF`, `Oracle NetSuite LandedCost`) or `QuickBooks Online GL 1415` Capitalized Freight Variance Reserve, crediting `CR 2116`.

## 2. Rule-Based Haynes MKT + First-Carrier Handover & Incoterm Routing

Never rely on simple arithmetic mean temperature to release 2 C to 8 C "Do Not Freeze" biologics or veterinary vaccines, and always check the first-carrier handover timestamp and Incoterms 2020 risk point before advising a supplier hold.

1. **Compute Haynes Mean Kinetic Temperature (`USP <1079.2>`):**
   - Use rule-based constants `dH = 83.144 kJ/mol` and `R = 8.314472 J/(mol*K)` with temperatures converted to Kelvin (`T_K = T_C + 273.15`).
   - Also check every interval against the **`CupelX <= 0.5 C pre-freeze alert (< 0.0 C potential freeze excursion)`** and upper spikes (such as a `14.6 C` `47 min` spike). `USP <1079.2>` states MKT does not clear freeze excursions on biologics, and WHO vaccine freeze indicators trigger at `-0.5 C for 60 minutes`. A `-1.2 C` sub-zero dip (`03:55 to 04:42 UTC` post-handover on `AWB #176-88412090`) can pull `Haynes MKT` to `7.22 C` (falsely below `8.0 C`), requiring **QA Quarantine pending manufacturer stability assessment**.
2. **Route by First-Carrier Handover Timestamp & Incoterms 2020 (Dual-Disposition Clarity on `#INV-2604`):**
   - **Post-handover under `CIP`:** On `#INV-2604` (`03:55 to 04:42 UTC` on `AWB #176-88412090`), the `$48,000` wire remains held due to the independent `2604B1` vs `260481` CoA batch mismatch while the post-handover `CIP` freeze routes separately to **seller-arranged `ICC (A)`** cargo claim documentation + **14-day Montreal Convention carrier notice** (insurer decides coverage) without auto-blocking supplier wire unless pre-handover or defective seller packing applies (and defective seller packing preserves seller claim).
   - **Post-handover under `FCA` / `FOB` (or `EXW`):** Cargo claims depend on the **buyer's own policy if arranged**; do not auto-block supplier wire for post-handover carrier transit damage.
   - **Pre-handover or `DAP` / `DDP`:** Risk remained with the seller; advise **Supplier Payment Hold** pending disposition.

## 3. MENA Customs, Freight & Pharma Pre-Wire Checklist (Document-Level Verification)

Verify these controls before releasing bank transfers (document-level compliance verification only; zero direct government portal write-APIs):

- **Pre-Arrival Customs & HS Code Drift:** Cross-check broker draft HS codes and customs declarations against the approved SKU master across **Egypt Nafeza ACID**, **Saudi Fasah / Saber / Mawani Decision 282**, and **UAE Dubai Trade / Bayan** before duty payment.
- **Empty-Return Gate (`EIR`) vs. Detention Billing:** Match Marine Terminal Gate-Out and Empty-Return `EIR` timestamps against contracted free days before paying container detention. Audit forwarder pass-through port/terminal charges line-by-line against original port receipts.
- **Pharma CoA & Regional Track-and-Trace:** Enforce an 8-point Factory CoA check (exact batch/lot string, approved manufacturer, FEFO expiry, assay, impurities, signed QA release, advisory hold) alongside **Egypt EDA Decrees 475/2025 and 612/2026**, **Saudi SFDA RSD** pack-level (`LSU`) serialization, **UAE Tatmeen**, and **`UAE PINT-AE`** e-invoicing credit-note specification (`14-business-day` workflow).
- **Regional Scope Lock:** Apply U.S. FMC `46 CFR 541.5-541.8 & 545.5` strictly to U.S.-port lanes only, never to MENA shipments.

## 4. Automated Multi-PDF Audit & Partner Licensing

This open specification documents the accounting, Incoterm, and regulatory control rules (`Show Rules & Accounting Standards, Hide Proprietary Engine Wiring`).

For automated multi-PDF/WhatsApp packet ingestion, evidence bounding-box crops, 72-Hour Historical Audits (**10 closed packets from the last 90 days**, `$1,000` Founding Cohort / `$1,500` Standard, 100% credited within 30 days and 100% cash-only refund guarantee within 5 business days if verified Bucket 1 direct cash findings fall **below both `$1,000` across the 10 submitted packets and `$10,000/yr` annualized across confirmed shipment volume**, excluding non-cash COGS/inventory splits, temporary holds that clear without credit, and one-off outliers), `21-Day Production Setup` (`Scoped After Audit`), fixed monthly single-tenant fee with zero per-user charges or variable AI usage/token overages, or **`$750/mo`** (250 packets/month) CAS & ERP Partner licensing for Odoo, SAP B1, and NetSuite firms, visit **[https://cupelx.com](https://cupelx.com)** or contact **Amir@cupelx.com**.
