# Defect Report: Sivett Recruitment Bot (WhatsApp Flows) — Future Notice Period LWD Rejected

## 1. Executive Summary
* **Platform:** WhatsApp Business Flows (`Sivett by Celerinn Technologies`)
* **Severity:** High (Workflow Blocker)
* **Defect Classification:** Boundary Value Constraint Inversion (`maxDate`) & Optional Field Hard-Block
* **Observed Behavior:** Selecting a valid future Last Working Day (`8 Feb 2027`) from the calendar picker triggers `"Please pick a valid date."`, even though the field is marked `(optional)`.
* **Expected Behavior:** Notice period LWD pickers must allow future dates (at least 90–120 days ahead), and optional fields should not hard-block progression.

## 2. Automation Strategy via Tricentis Tosca (Boundary Value Analysis)
    - Past Date (Today - 1)    -> Expected: Rejected
    - Standard 30-Day Notice   -> Expected: Accepted
    - 75-Day Notice (8 Feb 27) -> Expected: Accepted (FAILS: blocked by snackbar alert)
    - Empty on Optional Field  -> Expected: Accepted
