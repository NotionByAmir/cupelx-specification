# Subledger Bifurcation, Haynes MKT & Incoterm Rules Reference

## 1. Two-Entry ERP Accounting Tie-Out (Worked Example)

Scenario: Forwarder invoice `#FWD-88412` (`$8,450.00` billed) carries `$340.00` invalid container detention (proven inside 7 free days via Marine Terminal EIR Gate-Out Oct 12 / Empty Return Oct 18) plus `$562.00` uncontracted pass-through receipt markup. Disputed `$902.00` is excluded from inventory cost under IAS 2.16. Net approved payable = `$7,548.00`.

SKU quantity split (`1,000` units `SKU-4410`): `600` sold in closed prior month (`60%`), `400` remaining in warehouse (`40%`), valid unbudgeted variance = `$2,475.00`.

- **Entry A (Approved Supplier Bill Draft):**
  - `DR 2115` Accrued Freight & Customs Clearing: `$5,073.00`
  - `DR 2116` Landed-Cost Clearing: `$2,475.00`
  - `CR 2000` Accounts Payable: `$7,548.00`
- **Entry B (Sold COGS vs. Open Stock Split):**
  - `DR 5110` Landed-Cost COGS Variance (`600` sold units): `$1,485.00`
  - Native ERP Landed-Cost Draft (`400` open units, `+$2.475/unit`): `$990.00`
  - `CR 2116` Landed-Cost Clearing: `$2,475.00`

### Supported ERP Object Mapping (Strictly 4 ERPs)

| ERP System | Entry A Bill Object | Entry B Open-Stock Object | Sold-Unit Target |
| :--- | :--- | :--- | :--- |
| **Odoo** | `account.move` (`in_invoice` draft) | `stock.landed.cost` | `DR 5110` COGS Variance |
| **SAP Business One** | `OPCH` (AP Invoice draft) | `OIPF` (Landed Costs draft) | `DR 5110` COGS Variance |
| **Oracle NetSuite** | Vendor Bill (unapproved) | `LandedCost` allocation draft | `DR 5110` COGS Variance |
| **QuickBooks Online** | Bill draft | `GL 1415` Capitalized Freight Variance Reserve | `DR 5110` COGS Variance |

---

## 2. Rule-Based Haynes MKT Formula & 6-Interval Worked Table

Formula (USP `<1079.2>`):

```text
T_K(i) = T_C(i) + 273.15
MKT_K  = (-dH / R) / ln( (1 / n) * sum_{i=1..n} exp(-dH / (R * T_K(i))) )
MKT_C  = MKT_K - 273.15
```

Constants: `dH = 83.144 kJ/mol = 83144.0 J/mol`, `R = 8.314472 J/(mol*K)`, `dH / R = 10000.0 K` (approx. `9999.9134 K`).

Worked 6-interval strip (`#INV-4091`, `2,400` vials @ `$20.00`, `CIP Airport`):

| Interval | Temp (C) | Stage | Limit Check |
| :--- | :--- | :--- | :--- |
| `00:00 - 00:47` | `4.2 C` | Cold-room staging | Within `2 C - 8 C` |
| `00:47 - 01:34` | `5.1 C` | Airport reefer transit | Within `2 C - 8 C` |
| `01:34 - 02:21` | `6.4 C` | Customs tarmac transfer | Within `2 C - 8 C` |
| `02:21 - 03:08` | `14.6 C` | `47 min` upper ambient inspection spike | Above `8.0 C` |
| `03:08 - 03:55` | `5.8 C` | Reefer recovery | Within `2 C - 8 C` |
| `03:55 - 04:42` | `-1.2 C` | `47 min` sub-zero dip | **WHO/GDP `<= 0.5 C` freeze alarm** |

Result: On `2 C to 8 C` `"Do Not Freeze"` biologics, `Haynes MKT = 7.22 C` is pulled falsely below `8.0 C` by the `-1.2 C` dip despite the `14.6 C` (`47 min`) upper spike, triggering **QA Quarantine pending manufacturer stability assessment**.

---

## 3. First-Carrier Handover & Incoterms 2020 Exception Routing Matrix

| Incoterm / Point of Excursion | Financial & Policy Routing | Correct Pre-Wire Action | Wrong Action to Prevent |
| :--- | :--- | :--- | :--- |
| **`CIP`** post-handover (after checking first-carrier handover timestamp) | Seller-procured **`ICC (A)`** cargo insurance policy | **QA Quarantine pending manufacturer stability assessment + seller-procured `ICC (A)` cargo insurance claim file + 14-day Montreal Convention AWB carrier damage notice** (`$5,675.00` = `250 vials x $20.00` invoice value = `$5,000.00` base, insured to `>= $5,500.00` at `CIP` `110%` valuation, plus `$675.00` documented QA stability & survey schedule, subject to policy survey/sue-and-labor clauses) | Auto-blocking supplier wire when handover occurred cleanly and seller thermal packaging was non-defective |
| **`FCA` / `FOB`** (or `EXW`) post-handover | **Buyer's own cargo policy** | **QA Quarantine pending manufacturer stability assessment** + cargo claim filed under **buyer's own cargo policy** + carrier notice | Treating post-handover `FCA`/`FOB` transit damage as seller-insured `CIP` or blocking supplier wire |
| **`DAP` / `DDP`** or pre-handover excursion (or defective seller thermal packaging) | Seller | **Supplier Payment Hold** pending disposition | Releasing wire before QA clearance |
| CoA Batch/Lot Mismatch (`2604B1` vs `260481`) | Seller documentary defect | **Advisory QA Quarantine + Supplier Payment Hold** | Auto-receiving mismatched lot into FEFO stock |

---

## 4. Regional Regulatory & Document-Level Verification Scope

Document-level compliance verification only (zero claim of direct government portal write-APIs):

- **Egypt:** `Nafeza / ACID` pre-arrival manifest & HS-code master alignment; **`Egypt EDA Decrees 475/2025 and 612/2026`** batch release and pharmaceutical price-cap controls.
- **Saudi Arabia:** `Fasah / Saber` & **`Mawani Decision 282`** port billing & container free-time audit; **`SFDA RSD`** pack-level (`LSU`) serialization alignment.
- **UAE:** `Dubai Trade / Bayan` customs & port receipt audit; **`Tatmeen`** track-and-trace; **`UAE PINT-AE`** e-invoicing credit-note specification (`14-business-day` workflow).
- **U.S.-Port Lanes Only:** U.S. FMC `46 CFR 541.5, 541.6(a)-(e), 541.7(a), 541.8, and 545.5` carrier detention/demurrage element checks (never applied to MENA shipments).
