# Defect Report: MedPlus — Loyalty Tier Discount Engine Desync (20% vs 10% on Sub-₹1,000 Bills)

## 1. Executive Summary
* **Defect ID:** `BUG-MP-011`
* **Platform:** MedPlus Pharmacy POS & Mobile App (`My Purchases` / Loyalty Tier Engine)
* **Severity:** High (Financial / Billing Rule Inconsistency & Loyalty Contract Breach)
* **Priority:** P1 (Directly affects checkout pricing and customer trust in the paid ₹149/year membership)
* **Defect Classification:** Rolling-Window Discount Engine Desync & Silent Rate Change
* **Observed Behavior:** Two sub-₹1,000 medicine purchases placed just 5 days apart received completely different discount rates under the same membership account:
  * **Jun 06, 2026** (`262700316006806`, `MEDPLUS JYOTHI NAGAR`): MRP `₹550.95` → Discount **`₹110.19` (exactly 20.0%)**
  * **Jun 11, 2026** (`262706237017476`, `MEDPLUS RAJENDRA NAGAR SH4`): MRP `₹183.97` → Discount **`₹18.33` (9.96% ≈ 10%)**
* **Expected Behavior:** The loyalty tier engine should apply a consistent, deterministic discount rate based on the published **3-month rolling bill value** table (`Silver < ₹3,000`, `Gold ₹3,000–₹5,000`, `Platinum > ₹5,000`) and single-bill threshold (`₹1,000`), and clearly display the active tier / promo override on the invoice.

---

## 2. Rolling 3-Month Purchase Audit (from Evidence)

| Date | Store | Invoice ID | Paid Amount |
| :--- | :--- | :--- | :--- |
| Feb 15, 2026 | Rajendra Nagar SH4 | `252606237093788` | `₹194.50` |
| Mar 07, 2026 | Franchise Upparpally Village | `252603526041392` | `₹276.00` |
| Mar 11, 2026 | Rajendra Nagar SH4 | `252606237100382` | `₹23.00` |
| Mar 15, 2026 | Rajendra Nagar SH4 | `252606237101378` | `₹337.00` |
| Mar 15, 2026 | Franchise Upparpally Village | `252603526042336` | `₹908.00` |
| Mar 31, 2026 | Franchise Upparpally Village | `252603526044143` | `₹892.00` |
| Jun 06, 2026 | Jyothi Nagar | `262700316006806` | `₹440.76` *(20% off ₹550.95)* |
| Jun 11, 2026 | Rajendra Nagar SH4 | `262706237017476` | `₹165.50` *(10% off ₹183.97)* |

* **Total in 3-month window ending Jun 11 (`Mar 11 – Jun 11`):** **`₹2,766.26`** (Silver Tier → **10%** on bills under ₹1,000).
* **Total if `Mar 07` were counted (`Jun 06` window):** **`₹3,042.26`** (Gold Tier → **15%** on bills under ₹1,000 — still **not** 20%).
* **Core Contradiction:** Neither window qualifies for **20%** on a sub-₹1,000 order, yet the Jun 06 invoice silently granted **20%**.

---

## 3. Steps to Reproduce (STR)
1. Hold an active MedPlus membership with cumulative 3-month spend near the `₹3,000` Silver/Gold boundary.
2. Purchase medicines under `₹1,000` at **MedPlus Jyothi Nagar** on Jun 06, 2026 (`₹550.95` MRP).
   * **Observed:** `20%` discount applied (`₹110.19`).
3. Purchase medicines under `₹1,000` at **MedPlus Rajendra Nagar SH4** on Jun 11, 2026 (`₹183.97` MRP).
   * **Observed:** `10%` discount applied (`₹18.33`).
4. Compare both invoices in the MedPlus app (`My Purchases` → `Invoice Details`).
   * **Result:** No explanation, active tier badge, or promo label distinguishes why one sub-₹1,000 bill received 20% and another received 10%.

---

## 4. Root Cause Analysis (RCA)
* **Store-Level / Franchise POS Rule Drift:** Billing rules or promotional overrides (20% flat) appear to differ between store locations (`Jyothi Nagar` vs. `Rajendra Nagar SH4`) without syncing or surfacing on the invoice.
* **Opaque Rolling-Window Calculation:** Invoices fail to show the user's current tier (`Silver` / `Gold` / `Platinum`), rolling 3-month total, or whether a store-wide override triggered the discount.
* **Minor Rounding Variance:** `10%` of `₹183.97` is `₹18.40`, whereas the invoice deducted `₹18.33` (`9.96%`), pointing to a unit-level rounding/truncation discrepancy.

---

## 5. Recommended Fix
* **Centralized Pricing Engine:** Enforce a single source of truth for loyalty tier discounts across all company-owned and franchise POS terminals.
* **Invoice Transparency:** Print `Active Tier`, `3-Month Rolling Spend`, and `Applied Promo / Override Reason` on every digital and printed invoice.
* **Deterministic Rounding:** Standardize discount rounding at the invoice subtotal level to prevent fractional leakage (`₹18.33` vs `₹18.40`).

---

## 6. Evidence

### 1. Jun 11 Invoice — 10% Discount (`₹18.33` off `₹183.97`)
![MedPlus Jun 11 Invoice 10 Percent](./evidence/MP_1.jpeg)

### 2. Jun 06 Invoice — 20% Discount (`₹110.19` off `₹550.95`)
![MedPlus Jun 06 Invoice 20 Percent](./evidence/MP_2.jpeg)

### 3. Official MedPlus Tier Rules Poster
![MedPlus Loyalty Tier Poster](./evidence/MP_3.jpeg)

### 4. Purchase History (`Mar 11 – Mar 15`)
![MedPlus Purchase History Page 1](./evidence/MP_4.jpeg)

### 5. Purchase History (`Mar 31 – Jun 11`)
![MedPlus Purchase History Page 2](./evidence/MP_5.jpeg)

### 6. Purchase History (`Feb 15 – Mar 07`)
![MedPlus Purchase History Page 3](./evidence/MP_6.jpeg)

---

## 7. How to Catch This in Tricentis Tosca (Rolling-Window Rule Matrix)

### A. Modules / Engines Used
* **TBox Set Buffer & Math:** Sum invoice amounts within `[OrderDate - 90 days, OrderDate]` into `{B[Rolling90dTotal]}`.
* **API / POS Calculation Verification:** Assert expected discount percentage against the published tier decision table.

### B. Tosca TestStep Design

| Step | Control / Action | Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **TBox Set Buffer** | `550.95` | `Buffer` (`BillMRP`) | Load sub-₹1,000 invoice MRP |
| **2** | **TBox Set Buffer** | `2766.26` | `Buffer` (`Rolling90dTotal`) | Store 3-month cumulative spend |
| **3** | **If / Else Decision Table** | `Rolling90dTotal < 3000 AND BillMRP < 1000` | `Evaluate` | Derive expected tier discount = `10%` |
| **4** | `Invoice_Discount_Pct` | `Calc((DiscountAmt / BillMRP) * 100)` | `Verify` (`== 10`) | **FAILS on Jun 06 invoice** — actual is `20%` with no promo flag |
| **5** | `Invoice_Tier_Label` | `InnerText` | `Verify` (`Exists == True`) | **FAILS** — no tier or promo reason shown on invoice |
