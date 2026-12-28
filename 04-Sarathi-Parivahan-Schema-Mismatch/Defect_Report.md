# Defect Report: Sarathi Parivahan — False Optional Blood Group Field vs Blocking JS Alert

## 1. Executive Summary
* **Platform:** Sarathi Parivahan (Government of India Portal)
* **Severity:** Medium (Form Schema Contradiction & Workflow Blocker)
* **Defect Classification:** UI Mandatory Indicator Mismatch vs Blocking JS Alert
* **Observed Behavior:** The `Blood Group` field lacks a visual mandatory asterisk (`*`), yet submitting the form triggers a blocking JavaScript alert requiring a selection.
* **Expected Behavior:** Mandatory fields must carry a consistent visual `*` indicator and inline validation before submission.

## 2. Automation Strategy via Tricentis Tosca (TBox Window/Alert Handler)
    1. Leave Blood Group unselected and click Submit
    2. Capture blocking JS alert via TBox Window/Alert Handler
    3. Assert field label contains "*" when validation requires non-empty input
