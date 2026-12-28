# Defect Report: RippleHire — Unhandled HTTP 500 on Application Submission

## 1. Executive Summary
- **Defect ID:** `BUG-RIP-010`
- **Platform:** RippleHire (ATS / Candidate Application Portal)
- **Severity:** High (Submission Blocker)
- **Priority:** P1 (Blocks candidate application completion)
- **Defect Classification:** Unhandled Server-Side Exception (`500`) & Raw Axios Error Exposure
- **Observed Behavior:** Submitting the job application form with mandatory fields filled renders a raw `Request failed with status code 500` error without field-level guidance or graceful fallback messaging.
- **Expected Behavior:** Valid payloads should persist cleanly (`200 OK` / `201 Created`). Invalid payloads should return a descriptive `4xx` response with actionable field-level messaging rather than exposing raw HTTP/Axios error strings.

---

## 2. Steps to Reproduce (STR)
1. Open the job application form on the **RippleHire** candidate portal.
2. Fill in all mandatory fields and upload required documents.
3. Click **Submit** / **Apply**.
4. Observe the error banner/toast rendered on screen.
5. **Result:** Submission fails with raw `Request failed with status code 500`.

---

## 3. Root Cause Analysis (RCA)
- **Unhandled Backend Exception:** The application submission endpoint likely encounters an unhandled server-side exception (e.g., payload parsing failure, null field dereference, or downstream service timeout) and returns `HTTP 500`.
- **Raw Client Error Leakage:** The frontend HTTP client (Axios) passes `error.message` directly to the UI toast/banner without mapping server errors to a user-friendly fallback message or logging a correlation ID for support.

---

## 4. Recommended Fix
- **Backend Defensive Validation:** Validate incoming application payloads before processing and return structured `400 Bad Request` / `422 Unprocessable Entity` errors for invalid inputs.
- **Graceful Frontend Error Boundary:** Intercept `5xx` responses globally in the Axios interceptor and display a clean message with a retry option and support reference ID instead of raw `Request failed with status code 500`.

---

## 5. Evidence

### Screenshot 1
![RippleHire Evidence 1](./evidence/ripplehire-http-500-1.jpeg)

### Screenshot 2
![RippleHire Evidence 2](./evidence/ripplehire-http-500-2.jpeg)

### Screenshot 3
![RippleHire Evidence 3](./evidence/ripplehire-http-500-3.jpeg)

### Screenshot 4
![RippleHire Evidence 4](./evidence/ripplehire-http-500-4.jpeg)

*(Note: Ensure any personal email or phone number is redacted before sharing publicly.)*

---

## 6. How to Catch This in Tricentis Tosca (UI + REST API Schema Verification)

### A. Modules / Engines Used
- **XScan (HTML Engine):** Capture the application form fields, `Submit_Button`, and `Alert_Banner`.
- **API Engine (REST):** Send `POST /api/applications/submit` directly to assert status code handling and response schema.

### B. Tosca TestStep Design

| Step | Control / API Endpoint | Attribute / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Submit_Button` | `Click` | `Input` | Submits the completed application form |
| **2** | `Alert_Banner` | `InnerText` | `Verify` (`NotContains "Request failed with status code 500"`) | **FAILS** — raw Axios 500 error exposed in UI |
| **3** | `POST /api/applications/submit` | `StatusCode` | `Verify` (`!= 500`) | **FAILS** — backend returns unhandled HTTP 500 |
| **4** | `POST /api/applications/submit` | `Response Body -> message` | `Verify` (`Exists == True`) | Ensures structured error payload when request fails |

### C. Why This Tosca Test Works
UI-only smoke tests often only check for a generic error state. Combining a **UI string-leak assertion** with an **API status-code check** catches both unhandled server crashes and raw framework error exposure before release.
