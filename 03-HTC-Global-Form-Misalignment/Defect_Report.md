# Defect Report: HTC Global Services — Form Validation Error Anchor Misalignment

## 1. Executive Summary
* **Defect ID:** `BUG-HTC-003`
* **Platform:** HTC Global Services Careers Portal (Candidate Application Form)
* **Severity:** Medium (Accessibility & Form UX Defect)
* **Priority:** P2 (Causes user confusion during form submission)
* **Defect Classification:** DOM Error Label Anchor Misalignment / CSS Layout Coupling Issue
* **Observed Behavior:** Inline validation error messages render misaligned/offset from their corresponding input controls, making it unclear which field failed validation during form submission.
* **Expected Behavior:** Each inline validation error message must be anchored directly beneath its parent/target input container with consistent spacing and proper ARIA linkage (`aria-describedby`).

---

## 2. Steps to Reproduce (STR)
1. Open the HTC Global Services Careers Portal application form.
2. Leave one or more mandatory fields empty (or enter invalid data).
3. Click the **Submit** / **Next** button to trigger inline form validation.
4. Observe the horizontal/vertical placement of the validation error messages relative to their input fields.
5. **Result:** Error labels render detached or misaligned from their corresponding input controls.

---

## 3. Root Cause Analysis (RCA)
* **Detached DOM Hierarchy / Positioning:** Validation error elements (`<span>` or `<label>`) are likely positioned using absolute CSS offsets or placed in a sibling/shared container outside the input's field wrapper (`<div class="form-group">`).
* **Responsive Layout Shift:** When the viewport resizes or helper text/optional labels shift height, unanchored error elements drift out of alignment with their target input.

---

## 4. Recommended Fix
* **Wrapper-Scoped Rendering:** Wrap each input and its validation error element inside the same parent container (e.g., CSS Flexbox column layout) so the error always flows directly below its field.
* **Accessibility Binding:** Link each input to its error message via `aria-describedby` and `aria-invalid="true"` so screen readers announce the exact failing field.

---

## 5. Evidence
![HTC Global Form Validation Error Misalignment](./evidence/htc-form-misalignment.jpeg)

---

## 6. How to Catch This in Tricentis Tosca (Step-by-Step)

### A. Modules / Engines Used
* **XScan (HTML Engine):** Scan the target input field (`Input_Field`), its parent wrapper (`Field_Wrapper`), and the validation error element (`Error_Span`).
* **TBox Set Buffer / Property Verification:** Compare DOM hierarchy and bounding-box geometry (`Left`, `Top`, `Height`) to confirm visual alignment.

### B. Tosca TestStep Design

| Step | Control / Action | Attribute / Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Submit_Button` | `Click` | `Input` | Trigger required field validation |
| **2** | `Field_Wrapper` -> `Error_Span` | `Exists` | `Verify` (`True`) | Confirms error span is rendered inside the same parent wrapper |
| **3** | `Input_Field` | `Left` | `Buffer` (`InputLeft`) | Captures X-coordinate of the input box |
| **4** | `Error_Span` | `Left` | `Verify` (`== {B[InputLeft]}`) | **FAILS** if error message drifts horizontally from the input |
| **5** | `Input_Field` | `aria-describedby` | `Verify` (`{B[ErrorSpanId]}`) | Verifies accessibility linkage between input and error |

### C. Why This Tosca Test Works
Pure functional tests only check if an error message *exists* on the page. Adding **parent-child DOM checks** and **coordinate alignment assertions (`Left` / `Top`)** catches broken layouts and detached error messages across screen resolutions automatically.
