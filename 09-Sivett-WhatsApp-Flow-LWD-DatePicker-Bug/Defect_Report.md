# Defect Report: Sivett Recruitment Bot (WhatsApp Flows) — Future Notice Period LWD Rejected

## 1. Executive Summary
* **Defect ID:** `BUG-SIV-009`
* **Platform:** WhatsApp Business Flows (`Sivett by Celerinn Technologies`)
* **Severity:** High (Workflow Blocker)
* **Priority:** P1 (Prevents candidates serving notice periods from completing screening)
* **Defect Classification:** Boundary Value Constraint Inversion (`maxDate`) & Optional Field Hard-Block
* **Observed Behavior:** Selecting a valid future Last Working Day (`8 Feb 2027`) from the calendar picker triggers `"Please pick a valid date."`, even though the field is explicitly marked `(optional)`.
* **Expected Behavior:** Notice period LWD date pickers must allow future dates (typically 90–120 days ahead), and optional fields must not hard-block form progression when left empty or cleared.

---

## 2. Steps to Reproduce (STR)
1. Open the **Sivett** recruitment screening flow inside WhatsApp Business.
2. Advance to the notice period / **Last Working Day (LWD)** step (marked `(optional)`).
3. Open the native calendar date picker and select a valid future LWD (e.g., `8 Feb 2027`).
4. Attempt to continue/submit the step.
5. **Result:** A snackbar/validation alert displays `"Please pick a valid date."` and blocks progression.

---

## 3. Root Cause Analysis (RCA)
* **Inverted Date Constraint (`minDate` / `maxDate`):** The WhatsApp Flows JSON schema likely applies a `max-date` bound set to `today` (or a past-only rule reused from a DOB/start-date component) instead of setting `min-date` to `today` and allowing future dates up to `+120 days`.
* **Optional-vs-Required Validation Conflict:** Even though the UI label designates the field as `(optional)`, the submit handler runs the date validation unconditionally instead of skipping validation on empty/unmodified values.

---

## 4. Recommended Fix
* **Correct WhatsApp Flows Date Bounds:** Configure the `DatePicker` component with `min-date` set to today's date and `max-date` set to at least `+120 days` (to accommodate 60–90 day Indian IT notice periods).
* **Respect Optional State:** Bypass date-range validation when the field value is `null` or empty.

---

## 5. Evidence
![Sivett WhatsApp Flows LWD Date Picker Bug](./evidence/sivett-whatsapp-lwd-bug.jpeg)

---

## 6. How to Catch This in Tricentis Tosca (Boundary Value Analysis)

### A. Modules / Engines Used
* **Mobile / API Engine (WhatsApp Flows JSON Validation):** Test both the rendered picker behavior and the underlying date-validation payload rule.
* **Tosca TestCase Design (BVA Matrix):** Parameterize date offsets around `today` to catch inverted `minDate` / `maxDate` constraints automatically.

### B. Tosca BVA Test Matrix

| Test Case | Input Date / Offset | Expected Result | Observed Result |
| :--- | :--- | :--- | :--- |
| **BVA-1 (Past Date)** | `Today - 1 day` | Rejected (`Invalid LWD`) | Pass / N/A |
| **BVA-2 (Immediate / 30d)** | `Today + 30 days` | Accepted | Check against flow config |
| **BVA-3 (Future Notice / 75d)** | `8 Feb 2027` | Accepted | **FAILS** — `"Please pick a valid date."` |
| **BVA-4 (Optional Empty)** | `""` (Skipped) | Accepted | Must not hard-block |

### C. Why This Tosca Test Works
Happy-path tests often pick `today` or skip optional fields entirely. Running a **Boundary Value Analysis (BVA) matrix** across past, near-future, and 60–90+ day notice dates immediately catches inverted `maxDate` constraints on conversational/LCNC forms.
