# Defect Report: Tata Play — Outbound SMS URL Token Trailing Period (.) Routing Blocker

## 1. Executive Summary
* **Platform:** Tata Play (SMS Notification Engine & Web Routing)
* **Severity:** High (Broken customer self-service link)
* **Defect Classification:** Backend String Sanitation & Regex Token Parsing Error
* **Observed Behavior:** Outbound SMS notification includes a trailing period (`.`) immediately attached to the hyperlink URL, causing mobile SMS clients to parse the `.` as part of the URL and route users to a 404/broken page.
* **Expected Behavior:** Automated SMS templates should isolate URLs from trailing sentence punctuation (space or newline separation).

## 2. Automation Strategy via Tricentis Tosca (TBox REST API & Regex)
    1. Capture outbound SMS payload via API / Mock Inbox -> Buffer [SmsBody]
    2. Apply TBox Regular Expression to extract URL token
    3. Verify extracted URL does NOT end with "." or trailing punctuation
