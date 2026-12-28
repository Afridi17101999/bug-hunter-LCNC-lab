# Defect Report: ImpactGuru — Stale/Ghost Tip State Desync in Checkout Summary Box

## 1. Executive Summary
* **Defect ID:** `BUG-IG-002`
* **Platform:** ImpactGuru (Mobile Web Donation Checkout)
* **Severity:** High (Financial Trust & Amount Mismatch Defect)
* **Priority:** P1 (Directly impacts checkout clarity and payment confidence)
* **Defect Classification:** Frontend Component State Desynchronization (Stale Summary State)
* **Observed Behavior:**
  * The Tip section header explicitly displays `"Add ₹0 to help us fund urgent campaigns."` and the Tip input field is set to `0` (no preset chip selected).
  * The CTA button correctly excludes the tip: `DONATE NOW ( ₹ 250 )` (with ₹0 protection) and `DONATE NOW ( ₹ 251 )` (with ₹1 protection).
  * **The Bug:** The yellow Summary Box fails to reset/re-render the tip state and continues displaying a stale **ghost `+₹ 8 Tip Amount`**, inflating the displayed total to **₹ 258** and **₹ 259** respectively.
* **Expected Behavior:** When the user sets the tip to `0`, all three UI surfaces (Tip Input/Header, Summary Box breakdown & total, and CTA Button) must synchronously reflect `₹ 0` tip and show the exact same payable total (`₹ 250` or `₹ 251`).

---

## 2. Side-by-Side State Comparison

| Scenario | Donation | Healthcare Protection | Tip Input & Header | CTA Button (`DONATE NOW`) | Yellow Summary Box (Actual) | Expected Total |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **With ₹1 Protection** (11:41) | ₹ 250 | ₹ 1 | `0` (`Add ₹0`) | **₹ 251** (Correct) | **₹ 259** (`+₹ 8 Tip Amount` ghost!) | **₹ 251** |
| **With ₹0 Protection** (11:44) | ₹ 250 | ₹ 0 | `0` (`Add ₹0`) | **₹ 250** (Correct) | **₹ 258** (`+₹ 8 Tip Amount` ghost!) | **₹ 250** |

---

## 3. Root Cause Analysis (RCA)
* **Unbound / Stale Summary State:** When the tip input transitions to `0` (falsy value), the CTA button and header text reactively update to `0`, likely via direct form value binding. However, the Summary Box appears to retain a cached/stale `tipAmount` state (previously `8`) — a common issue when a handler checks `if (tipAmount)` instead of `if (tipAmount !== null && tipAmount !== undefined)`, causing `0` to be ignored.
* **Financial / Compliance Risk:** Showing **₹ 258/₹ 259** in the summary while the button promises **₹ 250/₹ 251** undermines donor trust and creates ambiguity over which amount the payment gateway API actually charges.

---

## 4. Recommended Fix
* **Single Source of Truth:** Derive the Tip Header, Summary Box breakdown/total, and CTA button label from the same computed state selector (e.g., `const finalTip = Number(rawTip) || 0;`).
* **Falsy-Zero Guard Fix:** Replace truthy checks (`if (val)`) with explicit numeric validation (`val >= 0`) so setting tip to `0` explicitly overwrites the previous non-zero tip.

---

## 5. Evidence
![ImpactGuru Stale Tip Summary vs CTA Button](./evidence/impactguru-tip-desync.png)

*(Note: Crop or redact Full Name, Email, and Phone Number before uploading the full-page screenshot to `evidence/`.)*

---

## 6. How to Catch This in Tricentis Tosca (Step-by-Step)

### A. Modules / Controls Required
* **XScan** the checkout screen to capture:
  * `Tip_Header_Text` (`"Add ₹0 to help us fund urgent campaigns."`)
  * `Tip_Input_Field` (`0`)
  * `Summary_Total_Text` (`"Total: ₹ 258"`)
  * `Summary_Breakdown_Text` (`"... +₹ 8 Tip Amount"`)
  * `Donate_Now_CTA_Button` (`"DONATE NOW ( ₹ 250 )"`)

### B. Tosca TestStep Design

| Step | Control / Action | Value / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Donation_Amount` | `250` | `Buffer` (`DonAmt`) | Buffers base donation |
| **2** | `Protection_Amount` | `0` | `Buffer` (`ProtAmt`) | Buffers protection fee |
| **3** | `Tip_Input_Field` | `0` | `Input` | Sets tip to `0` (after previously being non-zero) |
| **4** | **TBox Set Buffer** | `{MATH[{B[DonAmt]}+{B[ProtAmt]}+0]}` | `Buffer` (`ExpectedTotal`) | Evaluates to `250` |
| **5** | `Donate_Now_CTA_Button` | `*{B[ExpectedTotal]}*` | `Verify` | **PASSES** (Shows `250`) |
| **6** | `Summary_Total_Text` | `*{B[ExpectedTotal]}*` | `Verify` | **FAILS** (Shows `258` instead of `250`) |
| **7** | `Summary_Breakdown_Text` | `*+₹ 0 Tip Amount*` | `Verify` | **FAILS** (Shows stale `+₹ 8 Tip Amount`) |

### C. Why This Test Works
By testing the **non-zero -> `0` transition** and cross-asserting **all three UI surfaces** against a single `{MATH[...]}` buffer, Tosca immediately catches falsy-zero state bugs and stale cached summary renders before deployment.
