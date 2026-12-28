# Defect Report: Tata Play — Outbound SMS URL Token Trailing Period (.) Routing Blocker

## 1. Executive Summary
* **Defect ID:** `BUG-TP-001`
* **Platform:** Tata Play (SMS Notification Engine & Web Routing)
* **Severity:** High (Broken customer self-service link)
* **Priority:** P1 (Directly impacts customer billing/support journey)
* **Defect Classification:** Backend String Sanitation & Regex Token Parsing Error
* **Observed Behavior:** Outbound SMS notification includes a trailing period (`.`) immediately attached to the hyperlink URL, causing mobile SMS clients (Android Messages / iOS Messages) to parse the `.` as part of the URL and route users to a 404/broken page.
* **Expected Behavior:** Automated SMS templates must isolate URLs from trailing sentence punctuation (via space, newline separation, or removing trailing punctuation) so hyperlinks resolve to a valid `200 OK` destination.

---

## 2. Steps to Reproduce (STR)
1. Trigger any customer notification SMS from Tata Play that contains a self-service link.
2. Open the received SMS on an Android or iOS default messaging app.
3. Observe the auto-highlighted hyperlink at the end of the sentence (the trailing `.` is highlighted as part of the link).
4. Tap the link.
5. **Result:** Browser opens `https://<domain>/<path>.` and fails with a **404 Not Found** or routing error.

---

## 3. Root Cause Analysis (RCA)
* **Template Interpolation Issue:** The backend notification template likely appends a sentence-ending period directly after the URL placeholder (e.g., `Please visit {url}.`), with no trailing whitespace or newline.
* **Client-Side Auto-Linking Behavior:** Mobile SMS clients use greedy regex parsers that treat `.` as a valid URL character unless followed by whitespace, breaking the destination slug.

---

## 4. Recommended Fix
* **Template Fix (Quick Win):** Add a newline or move the URL to its own line in the SMS template (`...using the link below:\n{url}`), or remove the trailing period.
* **Unit/Contract Test:** Enforce a template lint rule validating that no `http://` or `https://` placeholder is immediately followed by punctuation (`.,;!?`).

---

## 5. Evidence
![Tata Play SMS Trailing Period Evidence](./evidence/tata-play-sms-bug.jpeg)

---

## 6. How to Catch This in Tricentis Tosca (Step-by-Step)

### A. Modules / Engines Used
* **API Engine / TBox:** To fetch the outbound SMS payload (from mock SMS gateway / notification API) or read the message body from a mobile device.
* **TBox Set Buffer & Regular Expression:** To isolate the URL token from the SMS string.
* **API Engine (GET Request):** To verify the extracted URL actually resolves to HTTP `200 OK`.

### B. Tosca TestStep Design

| Step | Module / Action | Attribute / Value | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Notification API (`GET /sms/latest`) | `Response Body -> messageText` | `Buffer` (`SmsBody`) | Capture exact outbound SMS text |
| **2** | **TBox Evaluation Tool** / Regex | `{REGEX["https?://[^\s]+", {B[SmsBody]}]}` | `Buffer` (`ExtractedUrl`) | Extract URL token exactly as an SMS parser sees it |
| **3** | **TBox Set Buffer / Verify** | `{B[ExtractedUrl]}` | `Verify` (`{REGEX[".*[^.,;!?]$"]}`) | **FAILS** if URL ends with `.`, `,`, `;`, `!`, or `?` |
| **4** | **HTTP GET Request** (`{B[ExtractedUrl]}`) | `StatusCode` | `Verify` (`== 200`) | Confirms extracted link actually loads without 404 |

### C. Why This Tosca Test Works
Even before a real SMS reaches a customer phone, checking the raw outbound payload with `{REGEX["https?://[^\s]+"]}` mirrors the greedy parsing used by Android/iOS SMS apps and fails the CI/CD build immediately if a trailing period slips into a template.
