# Defect Report: MediBuddy — Amazon Pay Webhook Drop, Polling Loop & Session Collision Crash

## 1. Executive Summary
* **Defect ID:** `BUG-MB-012`
* **Platform:** MediBuddy Mobile App (Doctor Consultation Checkout & Chat Console)
* **Severity:** Critical / Blocker (Financial Risk — Duplicate Payment & Unhandled Webview Crash)
* **Priority:** P0 / P1 (Blocks paid consultation access and risks double-deduction)
* **Defect Classification:** Asynchronous Payment Webhook Routing Failure & Unhandled State Collision
* **Observed Behavior:**
  1. After completing a `₹449` payment via **Amazon Pay** (with confirmation email received from **Upay**), the consultation chat UI continuously loops the message: *"Hi, We are awaiting your payment confirmation from the bank. We request you to kindly wait for few minutes. Please do not make any payment."*
  2. Directly beneath the repeated warning messages, the primary **`Pay ₹449`** button remains active and clickable.
  3. Clicking **`Pay ₹449`** a second time crashes the webview with an unhandled *"Oops, something went wrong"* screen.
  4. A subsequent payment for the same consultation flow using **Google Pay (UPI)** succeeded and resolved immediately.
* **Expected Behavior:** The backend should process the payment gateway callback for all supported channels (including **Amazon Pay**), transition order status from `PENDING` to `PAID`, disable/hide the **`Pay ₹449`** button, and gracefully intercept any duplicate payment clicks.

---

## 2. Steps to Reproduce (STR)
1. Initiate a doctor consultation booking (`₹449`) on **MediBuddy**.
2. Proceed to checkout via **Upay** and select **Amazon Pay**.
3. Complete the transaction successfully and confirm receipt of the **Upay** confirmation email.
4. Return to the MediBuddy consultation chat window.
   * **Phase 1 (Polling Loop + Active CTA):** Chat repeatedly appends *"Hi, We are awaiting your payment confirmation..."* while **`Pay ₹449`** stays enabled (*see Evidence*).
5. Tap the active **`Pay ₹449`** button a second time.
   * **Phase 2 (Session Collision Crash):** Webview crashes with *"Oops, something went wrong"*.

---

## 3. Comparative Channel Matrix (Provider Isolation)

| Payment Channel | Gateway Status | Backend DB State | UI Behavior |
| :--- | :--- | :--- | :--- |
| **Google Pay (UPI)** | Settled | Updated to `PAID` | CTA disabled; consultation unlocked |
| **Amazon Pay (Wallet)** | Settled (email received) | Stuck at `PENDING` | Message spam loop + active CTA + crash on retry |

---

## 4. Root Cause Analysis (RCA)
* **Channel-Specific Webhook Parsing Gap:** The webhook listener endpoint appears to map standard UPI callbacks (such as Google Pay) properly, while failing to parse or dropping the metadata/payment-type payload sent for **Amazon Pay** wallet settlements.
* **Unbounded Polling Notifications:** Because the order remains `PENDING`, the UI/chat polling mechanism keeps appending the same *"awaiting confirmation"* bubble with no deduplication or retry cap.
* **Unhandled Duplicate Session Error:** Clicking **`Pay ₹449`** again likely triggers a new session request for an Order ID already marked settled on Upay; the frontend fails to catch that error response and crashes the webview.

---

## 5. Recommended Fix
* **Support All Gateway Channel Enums:** Update the Upay webhook parser and add automated contract tests covering **Amazon Pay** alongside UPI, cards, and net banking.
* **Lock the Pay CTA on Pending/Paid States:** Disable **`Pay ₹449`** immediately after checkout initiation while reconciliation is pending, and cap repeated chat notifications to a single dynamically updated banner.
* **Graceful Error Handling:** Catch duplicate/settled-order responses from the gateway and display a clear *"Payment already received — verifying status"* message instead of crashing.

---

## 6. Evidence
![MediBuddy Polling Loop and Active Pay CTA](./evidence/medibuddy-payment-loop.jpeg)

---

## 7. How to Catch This in Tricentis Tosca (API Webhook + Negative UI Check)

### A. Modules / Engines Used
* **API Engine (REST):** Send mock Upay webhook payloads for both `UPI_GPay` and `WALLET_AmazonPay`, then query the order status endpoint.
* **XScan (Mobile / HTML Engine):** Verify chat message deduplication and that the `Pay` CTA is disabled once payment is settled.

### B. Tosca TestStep Design

| Step | Control / API Endpoint | Attribute / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `POST /v1/webhooks/upay-callback` | `payment_channel: "WALLET_AMAZONPAY"` | `Input` | Simulates Amazon Pay success callback |
| **2** | `GET /v1/orders/{OrderId}` | `payment_status` | `Verify` (`== "PAID"`) | **FAILS** — stays stuck at `PENDING` |
| **3** | `Pay_CTA_Button` | `Enabled` | `Verify` (`== False`) | **FAILS** — button stays active after payment |
| **4** | `Chat_Message_Bubbles` | `Count("awaiting your payment")` | `Verify` (`<= 1`) | **FAILS** — message spams repeatedly |
| **5** | `Pay_CTA_Button` (Negative Retry) | `InnerText` | `Verify` (`NotContains "Oops, something went wrong"`) | **FAILS** — webview crashes on retry |
