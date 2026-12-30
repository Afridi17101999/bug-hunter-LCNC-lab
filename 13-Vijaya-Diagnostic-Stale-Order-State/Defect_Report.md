# Defect Report: Vijaya Diagnostic — Stale Order State Retention in "IN PROGRESS" Tab

## 1. Executive Summary
* **Defect ID:** `BUG-VD-013`
* **Platform:** Vijaya Diagnostic Mobile App (`My Order History`)
* **Severity:** Low-Medium (Lifecycle State Desync & Active Queue Clutter)
* **Priority:** P2 / P3 (Does not crash checkout, but leaves completed/past appointments misleadingly marked active)
* **Defect Classification:** Lifecycle State / Status Transition Bug
* **Observed Behavior:** Order ID **`ORVDC514311`**, scheduled for **`09:00 AM, 30 May 2026`**, remains listed under the **`IN PROGRESS`** tab more than two weeks later (observed **`14 June 2026`**).
* **Expected Behavior:** Once a diagnostic visit is concluded, results are released, or the appointment window has elapsed without pending follow-up, the order should automatically transition from **`IN PROGRESS`** to **`COMPLETED`** (or an appropriate archival state).

---

## 2. Steps to Reproduce (STR)
1. Open the **Vijaya Diagnostic** mobile app.
2. Navigate to **My Order History**.
3. Open the **`IN PROGRESS`** tab.
4. Locate Order ID **`ORVDC514311`** (scheduled for **`09:00 AM, 30 May 2026`**).
5. **Expected Result:** Because the appointment date is over two weeks in the past, the order should appear under the **`COMPLETED`** tab.
6. **Actual Result:** The order remains locked under the **`IN PROGRESS`** tab.

---

## 3. Root Cause Analysis (RCA)
* **Missing Event Trigger:** The backend workflow likely failed to fire a status-transition webhook when the lab technician marked the sample collected or when the final report PDF was uploaded.
* **Stuck Sync / Cron Job:** The scheduled job responsible for reconciling past-dated orders (`In Progress` → `Completed`) probably skipped or failed to process Order ID `ORVDC514311`.
* **Fallback Filter Logic:** The frontend tab filter may rely on a status enum that never updates, causing stale orders to default into the active **`IN PROGRESS`** container.

---

## 4. Recommended Fix
* **Event-Driven Transition:** Trigger an explicit `status = COMPLETED` state transition upon final report publication, with retry/dead-letter handling if the webhook fails.
* **Scheduled Reconciliation Job:** Add a daily batch check to flag or transition past-dated bookings (`appointmentDate < today` without an open sample-recollection flag).
* **UI Guardrail:** Clearly distinguish genuinely pending lab work (e.g., *Report Processing*) from historical appointments to avoid misleading users.

---

## 5. Evidence
![Vijaya Diagnostic Stale Order State in In Progress Tab](./evidence/vijaya-stale-order-state.jpeg)

---

## 6. How to Catch This in Tricentis Tosca (Dynamic Date & Container Validation)

### A. Modules / Engines Used
* **XScan (Mobile / HTML Engine):** Capture the `In_Progress_Tab` container, `Completed_Tab` container, and order card elements (`Order_ID`, `Appointment_Date`).
* **TBox Set Buffer & Date Math:** Dynamically compare the rendered appointment date against `{DATE}` (system date).

### B. Tosca TestStep Design

| Step | Control / Action | Attribute / Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Order_ID` (`ORVDC514311`) | `Appointment_Date` | `Buffer` (`ApptDate`) | Captures scheduled date (`30 May 2026`) |
| **2** | **TBox Evaluation Tool** | `{DATE} > {B[ApptDate]}` | `Evaluate` | Confirms appointment date is in the past |
| **3** | `In_Progress_Tab` | `InnerText` | `Verify` (`NotContains "ORVDC514311"`) | **FAILS** — stale past order remains in active tab |
| **4** | `Completed_Tab` | `InnerText` | `Verify` (`Contains "ORVDC514311"`) | **FAILS** — order never migrated to completed state |

### C. Why This Tosca Test Works
Static checks only confirm that an order renders somewhere on the page. Comparing **`{DATE}`** dynamically against the buffered appointment date catches stuck state machines and silently failed backend cron jobs automatically during regression runs.
