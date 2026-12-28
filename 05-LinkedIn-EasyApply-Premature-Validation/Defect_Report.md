# Defect Report: LinkedIn Easy Apply — Premature onBlur Invalidation on Empty Input

## 1. Executive Summary
* **Defect ID:** `BUG-LIN-005`
* **Platform:** LinkedIn Easy Apply (In-App Webview Form Engine)
* **Severity:** Medium (UX Anti-Pattern & Accessibility Defect)
* **Priority:** P2 (Creates friction and confusing validation feedback during job applications)
* **Defect Classification:** Premature `onBlur` Regex Trigger on Empty State
* **Observed Behavior:** Focusing on the CTC input field and tabbing/tapping out without typing anything immediately renders `"Invalid input"` alongside the `0/20` character counter.
* **Expected Behavior:** Empty fields should remain neutral until form submission (`Next` / `Submit`), or show `"This field is required"` rather than `"Invalid input"`.

---

## 2. Steps to Reproduce (STR)
1. Open a job posting on LinkedIn that uses **Easy Apply** (in-app webview).
2. Advance to the screening question containing the **CTC** text/numeric input field.
3. Click/tap inside the empty **CTC** field (character counter reads `0/20`).
4. Without entering any text, click/tap outside the field or press `Tab` to trigger `onBlur`.
5. **Result:** The field immediately displays `"Invalid input"` even though the user has not typed an invalid value.

---

## 3. Root Cause Analysis (RCA)
* **Missing Empty-State Guard in `onBlur` Handler:** The validation handler likely runs the numeric/format regex directly on `value` during the `blur` event without first checking `value.trim().length > 0`. An empty string `""` fails the regex check and falls through to the generic `"Invalid input"` error state.
* **Conflating "Required" vs. "Malformed":** Format validation and presence validation share the same error message instead of distinguishing an untouched/empty field from invalid characters.

---

## 4. Recommended Fix
* **Guard the `onBlur` Regex Check:** Skip format validation when `value.trim() === ""` and reserve required-field checks for form submission (`onSubmit`) or display `"This field is required"` separately.
* **Accessibility:** Ensure `aria-invalid="true"` is only toggled after a genuine validation failure so screen readers do not announce errors prematurely while users navigate through fields.

---

## 5. Evidence
![LinkedIn Easy Apply Premature onBlur Invalidation](./evidence/linkedin-easyapply-onblur.jpeg)

---

## 6. How to Catch This in Tricentis Testim & Tosca

### A. Tricentis Testim (Smart Locators + Custom JS Step)
    exports.validateBlurBehavior = async function ({ params, driver }) {
      const inputField = await driver.findElement(params.ctcInputLocator);
      const errorElement = await driver.findElement(params.errorMessageLocator);
      const value = await inputField.getAttribute('value');
      const errorText = await errorElement.getText();
      const isDisplayed = await errorElement.isDisplayed();
      if (value.trim().length === 0 && isDisplayed && errorText.includes('Invalid input')) {
        throw new Error('Premature error on empty onBlur: ' + errorText);
      }
    };

### B. Tricentis Tosca TestStep Design

| Step | Control / Action | Attribute / Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `CTC_Input_Field` | `Click` | `Input` | Focus the empty field (`0/20`) |
| **2** | `Outside_Label` (or `{TAB}`) | `Click` / `{TAB}` | `Input` | Trigger `onBlur` without entering data |
| **3** | `CTC_Input_Field` | `Value` | `Verify` (`== ""`) | Confirm field is still empty |
| **4** | `CTC_Error_Message` | `InnerText` | `Verify` (`NotContains "Invalid input"`) | **FAILS** — premature `"Invalid input"` shown on empty blur |

### C. Why This Test Works
Most automation scripts immediately type a valid value into every field and skip empty `focus -> blur` transitions. Explicitly testing the untouched-blur state catches premature regex errors and accessibility regressions early.
