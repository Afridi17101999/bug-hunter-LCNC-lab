# Defect Report: LinkedIn Easy Apply — Premature onBlur Invalidation on Empty Input

## 1. Executive Summary
* **Platform:** LinkedIn Easy Apply In-App Webview Form Engine
* **Severity:** Medium (UX Anti-Pattern & Accessibility Defect)
* **Defect Classification:** Premature `onBlur` Regex Trigger on Empty State
* **Observed Behavior:** Focusing on the CTC input field and tabbing out without typing immediately displays `"Invalid input"` alongside `0/20`.
* **Expected Behavior:** Empty fields should remain neutral until form submission (`Next`), or display `"This field is required"`.

## 2. Automation Strategy via Tricentis Testim (Smart Locators + Custom JS)
    exports.validateBlurBehavior = async function ({ params, driver }) {
      const inputField = await driver.findElement(params.ctcInputLocator);
      const errorElement = await driver.findElement(params.errorMessageLocator);
      const value = await inputField.getAttribute('value');
      const errorText = await errorElement.getText();
      const isDisplayed = await errorElement.isDisplayed();
      if (value.trim().length === 0 && isDisplayed && errorText.includes('Invalid input')) {
        throw new Error(`Premature error on empty onBlur: "${errorText}"`);
      }
    };
