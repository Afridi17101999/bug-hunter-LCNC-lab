# Defect Report: Avenue Expand (Avenue Eco ATS) — Unhandled HTTP 500 on Application Submission

## 1. Executive Summary
* **Defect ID:** `BUG-AVE-001`
* **Platform:** Avenue Expand (Avenue Eco ATS) — Job Application Modal
* **Severity:** High (Submission Blocker)
* **Defect Classification:** Unhandled Server-Side Exception (`500`) & Raw Axios Error Exposure
* **Observed Behavior:** Submitting with all mandatory fields filled renders raw `Request failed with status code 500` without field-level guidance or graceful fallback messaging.
* **Expected Behavior:** Valid payloads persist cleanly (`200 OK` / `201 Created`), or invalid fields return a human-readable `4xx` response.

## 2. Automation Strategy via Tricentis Tosca (UI + REST API Schema Verification)
    1. UI Check: Verify Alert_Banner does NOT contain raw "Request failed with status code 500"
    2. API Check: POST /api/applications/submit -> Assert Status Code != 500 (FAILS)

## 3. Evidence & PII Note
* Redact personal email and phone number from the screenshot before committing to `evidence/`.
