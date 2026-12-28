# Defect Report: Deloitte TalentOnDemand — Global CSS text-transform: capitalize & Spinner Mismatch

## 1. Executive Summary
* **Defect ID:** `BUG-DEL-008`
* **Platform:** Deloitte TalentOnDemand Candidate Portal
* **Severity:** Low-Medium (UI Text Corruption & Accidental Value Mutation)
* **Priority:** P3 (Cosmetic integrity and minor compensation-input usability defect)
* **Defect Classification:** Global CSS Styling Bleed (`text-transform: capitalize`) & Inconsistent Input Control Type
* **Observed Behavior:**
  1. The `Additional Comments` textarea applies `text-transform: capitalize`, visually transforming words with apostrophes and acronyms (e.g., turning `"Deloitte's"` into `"Deloitte'S"`).
  2. The `Expected Compensation -> Mention Annual` field renders native HTML5 number spinner arrows (`up/down`), unlike the `Annual` field directly above it.
* **Expected Behavior:** Free-text `<textarea>` inputs should use `text-transform: none`, and currency/compensation fields should consistently use suppressed spinners (`appearance: textfield` / `inputmode="numeric"`) to prevent accidental scroll-wheel mutation.

---

## 2. Steps to Reproduce (STR)
1. Open a candidate application form on the **Deloitte TalentOnDemand** portal.
2. Scroll to the **Additional Comments** textarea and type text containing an apostrophe or mixed casing (e.g., `"I am excited about Deloitte's QA role."`).
3. Observe how the browser renders `"Deloitte'S"` with an unintended capital `S`.
4. Scroll to **Expected Compensation -> Mention Annual** and compare the input box to the `Annual` compensation field above it.
5. **Result:** The textarea mutates displayed casing via CSS, and the compensation field exposes native HTML5 increment/decrement spinner controls.

---

## 3. Root Cause Analysis (RCA)
* **Overly Broad CSS Rule:** A global or section-level stylesheet likely applies `text-transform: capitalize` to all form controls or inputs inside the container instead of targeting only field `<label>` elements. Because CSS `capitalize` treats an apostrophe as a word boundary in several browsers, contractions/possessives render improperly.
* **Inconsistent Component Props:** The `Annual` and `Expected Compensation` fields appear to use different input types or missing utility classes (`type="number"` without `-webkit-appearance: none` / `MozAppearance: textfield`), leaving browser scroll-wheel spinners active.

---

## 4. Recommended Fix
* **Scope `text-transform` Correctly:** Explicitly set `text-transform: none` on all `<textarea>` and free-text `<input>` elements, keeping capitalization rules strictly on labels/headings if desired.
* **Normalize Numeric/Currency Inputs:** Use a shared `CurrencyInput` component across compensation fields with `inputmode="numeric"` (or `type="number"` with native spinners hidden and `wheel` events prevented).

---

## 5. Evidence
![Deloitte TalentOnDemand CSS text-transform and Spinner Mismatch](./evidence/deloitte-text-transform-spinner.png)

---

## 6. How to Catch This in Tricentis Tosca (Computed CSS & Attribute Check)

### A. Modules / Engines Used
* **XScan (HTML Engine):** Capture the `Additional_Comments_Textarea` and `Expected_Comp_Input` controls.
* **Computed CSS / Attribute Verification:** Inspect the rendered `text-transform` style property and the `type` / appearance attributes rather than only verifying raw `.Value`.

### B. Tosca TestStep Design

| Step | Control / Action | Attribute / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Additional_Comments_Textarea` | `Deloitte's QA role` | `Input` | Enters mixed-case text with apostrophe |
| **2** | `Additional_Comments_Textarea` | `Style -> text-transform` | `Verify` (`== "none"`) | **FAILS** — computed style returns `"capitalize"` |
| **3** | `Expected_Comp_Input` | `type` | `Buffer` (`CompInputType`) | Captures input type (`number` vs `text`) |
| **4** | `Expected_Comp_Input` | `Style -> -webkit-appearance` / `appearance` | `Verify` (`== "none"` or `textfield`) | **FAILS** if native number spinners are still active |

### C. Why This Tosca Test Works
Reading `DOM .value` alone misses CSS `text-transform` bugs because the underlying string still says `"Deloitte's"`. Verifying **computed CSS properties** in Tosca catches visual text corruption and inconsistent input controls automatically across browsers.
