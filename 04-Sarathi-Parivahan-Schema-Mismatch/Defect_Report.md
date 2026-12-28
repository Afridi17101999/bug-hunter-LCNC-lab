# Defect Report: Sarathi Parivahan — False Optional Blood Group Field vs Blocking JS Alert

## 1. Executive Summary
* **Defect ID:** `BUG-SAR-004`
* **Platform:** Sarathi Parivahan (Government of India — Ministry of Road Transport and Highways Portal)
* **Severity:** Medium (Form Schema Contradiction & Workflow Blocker)
* **Priority:** P2 (Causes repeated form-submission failures and poor accessibility on a high-volume public portal)
* **Defect Classification:** UI Mandatory Indicator Mismatch vs Blocking JavaScript Alert
* **Observed Behavior:** The **Blood Group** dropdown field renders without a visual mandatory asterisk (`*`), presenting itself as an optional field. However, submitting the form without selecting a value triggers a blocking native JavaScript `alert()` dialog demanding a selection.
* **Expected Behavior:** Fields enforced as mandatory by client/server validation should carry a consistent visual `*` indicator, an HTML `required` / `aria-required="true"` attribute, and inline validation messaging instead of a blocking browser alert.

---

## 2. Steps to Reproduce (STR)
1. Open the relevant application/renewal form on the Sarathi Parivahan portal.
2. Fill in all visibly marked mandatory fields (fields containing a red `*`).
3. Leave the **Blood Group** field at its default unselected state (since it shows no `*` indicator).
4. Click **Submit** / **Proceed**.
5. **Result:** Submission is blocked by a native browser JavaScript `alert()` popup instructing the user to select a Blood Group.

---

## 3. Root Cause Analysis (RCA)
* **UI–Validation Schema Drift:** Form labels are likely hardcoded in legacy JSP/HTML templates, while mandatory checks live separately inside an inline JavaScript `validateForm()` function. Over time, Blood Group was likely made mandatory in validation logic without updating the UI label markup or ARIA attributes.
* **Legacy UX Anti-Pattern:** Relying on native `window.alert()` blocks keyboard/screen-reader flow, loses focus context, and gives no visual highlight on the offending field.

---

## 4. Recommended Fix
* **Single Source of Truth for Field Metadata:** Drive both the red `*` indicator, `required` / `aria-required="true"` attributes, and validation rules from a shared schema/config.
* **Replace `window.alert()` with Inline Validation:** Highlight the **Blood Group** control with a red border, display an inline error message directly beneath it, and move keyboard focus to the field.

---

## 5. Evidence

### A. Blood Group Field Without Mandatory Indicator (`*`)
![Sarathi Parivahan Blood Group Missing Mandatory Indicator](./evidence/sarathi-blood-group-optional.png)

### B. Blocking Native JavaScript Alert on Submit
![Sarathi Parivahan Blocking JS Alert](./evidence/sarathi-blocking-js-alert.png)

---

## 6. How to Catch This in Tricentis Tosca (Step-by-Step)

### A. Modules / Engines Used
* **XScan (HTML Engine):** Capture the `Blood_Group_Label` element, the `Blood_Group_Dropdown` (`<select>`), and the `Submit_Button`.
* **TBox Window / Dialog Handler (or HTML Alert Handling):** Intercept and assert the native JavaScript `alert()` popup text.
* **TBox Set Buffer / Verify:** Cross-check whether a field that triggers a mandatory alert actually carries a `*` indicator and `aria-required="true"`.

### B. Tosca TestStep Design

| Step | Module / Control | Attribute / Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Blood_Group_Label` | `InnerText` | `Buffer` (`FieldLabel`) | Capture the rendered label text |
| **2** | `Blood_Group_Dropdown` | `aria-required` | `Buffer` (`IsAriaReq`) | Check accessibility required flag |
| **3** | `Submit_Button` | `Click` | `Input` | Submit form with Blood Group unselected |
| **4** | **HTML Alert / Dialog Handler** | `AlertText` | `Buffer` (`AlertMsg`) | Capture blocking JS alert message if displayed |
| **5** | **TBox Evaluation Tool** | `{B[FieldLabel]}` | `Verify` (`Contains "*"`) | **FAILS** — alert enforces mandatory input while label lacks `*` |
| **6** | **TBox Evaluation Tool** | `{B[IsAriaReq]}` | `Verify` (`== "true"`) | **FAILS** if ARIA contract is out of sync |

### C. Why This Tosca Test Works
Standard happy-path scripts simply pick a Blood Group and never notice the missing asterisk. By intentionally omitting unmarked fields and pairing **native alert capture** with a **label/ARIA contract assertion**, Tosca flags schema contradictions automatically whenever validation rules change.
