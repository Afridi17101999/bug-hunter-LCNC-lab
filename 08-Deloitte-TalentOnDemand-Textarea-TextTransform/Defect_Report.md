# Defect Report: Deloitte TalentOnDemand — Global CSS text-transform: capitalize & Spinner Mismatch

## 1. Executive Summary
* **Platform:** Deloitte TalentOnDemand Candidate Portal
* **Severity:** Low-Medium (UI Text Corruption & Accidental Value Mutation)
* **Observed Behavior:**
  1. `Additional Comments` textarea applies `text-transform: capitalize`, turning `"Deloitte's"` into `"Deloitte'S"`.
  2. `Expected Compensation -> Mention Annual` renders HTML5 number spinners, unlike `Annual` above it.
* **Expected Behavior:** Free-text textareas should use `text-transform: none`, and currency fields should suppress browser scroll-wheel spinners.

## 2. Automation Strategy via Tricentis Tosca (Computed CSS & Attribute Check)
    1. Verify computed CSS [text-transform] == "none" on Additional Comments (FAILS: returns "capitalize")
    2. Verify Expected Compensation input suppresses native number spinners
