# Defect Report: HTC Global Services — Form Validation Error Anchor Misalignment

## 1. Executive Summary
* **Platform:** HTC Global Services Careers Portal
* **Severity:** Medium (Accessibility & Form UX Defect)
* **Defect Classification:** DOM Error Label Anchor Misalignment
* **Observed Behavior:** Inline validation error messages render misaligned from their corresponding input controls, confusing users during form submission.
* **Expected Behavior:** Each error message element must be anchored directly beneath its parent/target input container.

## 2. Automation Strategy via Tricentis Tosca (Parent-Child DOM Check)
    1. Trigger required field validation on form submission
    2. Locate target input container and verify child error span exists inside the same DOM wrapper
