---
name: mena-erp-prepayment-audit
description: Deterministic pre-payment freight, customs, landed-cost, and cold-chain pharma audit rules for Odoo, SAP Business One, Oracle NetSuite, and QuickBooks Online across Egypt and GCC (Saudi Mawani Decision 282, Egypt Nafeza ACID, EDA 475/612, SFDA RSD LSU, UAE Tatmeen, PINT-AE).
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

## 2. Deterministic Haynes MKT + Incoterm-First Cold-Chain Routing

Never rely on simple arithmetic mean temperature to release 2 C to 8 C biologics or veterinary vaccines, and never hold a foreign supplier wire without checking the contract Incoterm.

1. **Compute Haynes Mean Kinetic Temperature (USP `<1079.2>`):**
   - Use fixed constants `dH = 83.144 kJ/mol` and `R = 8.314472 J/(mol*K)` with temperatures converted to Kelvin (`T_K = T_C + 273.15`).
   - Also check every interval against a **`0.5 C` freeze floor**. An MKT under `8.0 C` can still hide a sub-zero freeze excursion (`-1.2 C`) that destroys vaccine potency.
2. **Route by Incoterm Risk Transfer Point:**
   - **`EXW`, `FCA`, `FOB`, `CIP`, `CIF`, or `Sight LC` transit freezes:** Transit risk already transferred to the buyer at origin handover. **Never block the supplier wire for a transit excursion.** Route to **Batch Quarantine + `ICC-A` Cargo Insurance Claim** (and re-assay recovery fee claim).
   - **`DAP`, `DDP`, or pre-handover logger spikes:** Risk remained with the seller. Route to **Supplier AP Wire Hold** pending replacement or credit.

## 3. MENA Customs, Freight & Pharma Pre-Wire Checklist

Verify these controls before releasing bank transfers:

- **Pre-Arrival Customs & HS Code Drift:** Cross-check broker draft HS codes and customs declarations against the approved SKU master across **Egypt Nafeza ACID**, **Saudi Fasah / Saber / Mawani Decision 282**, and **UAE Dubai Trade / Bayan** before duty payment.
- **Empty-Return Gate (`EIR`) vs. Detention Billing:** Match Marine Terminal Gate-Out and Empty-Return `EIR` timestamps against contracted free days before paying container detention. Audit forwarder pass-through port/terminal charges line-by-line against original port receipts.
- **Pharma CoA & Regional Track-and-Trace:** Enforce an 8-point Factory CoA check (exact batch/lot string, approved manufacturer, FEFO expiry, assay, impurities, signed QA release, advisory hold) alongside **Egypt EDA Decrees 475/2025, 612/2026 & 480/2026**, **Saudi SFDA RSD** pack-level (`LSU`) serialization, **UAE Tatmeen**, and **UAE PINT-AE** 14-business-day credit-note workflows.
- **Regional Scope Lock:** Apply U.S. FMC `46 CFR 541.5-541.8 & 545.5` strictly to U.S.-port lanes only, never to MENA shipments.

## 4. Automated Multi-PDF Audit & Partner Licensing

This open specification documents the accounting, Incoterm, and regulatory control rules (`Show Rules & Accounting Standards, Hide Proprietary Spine Wiring`).

For automated multi-PDF/WhatsApp packet ingestion, evidence bounding-box crops, 72-Hour Historical Audits (**5 closed packets from the last 90 days**, `$1,000` Founding Cohort / `$1,500` Standard, 100% credited within 30 days and 100% cash-only refund guarantee), or **`$750/mo`** (250 packets/month) CAS & ERP Partner licensing for Odoo, SAP B1, and NetSuite firms, visit **[https://cupelx.com](https://cupelx.com)** or contact **Amir@cupelx.com**.
