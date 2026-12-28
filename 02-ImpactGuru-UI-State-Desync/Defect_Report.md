# Defect Report: ImpactGuru — Checkout UI Component State Desynchronization (Ghost Tip Math)

## 1. Executive Summary
* **Platform:** ImpactGuru (Donation Checkout Flow)
* **Severity:** Medium-High (Financial / Trust UX Defect)
* **Defect Classification:** Frontend State Hook Desynchronization
* **Observed Behavior:** Removing or toggling off the optional platform tip leaves a stale "ghost" amount included in the final payable total calculation.
* **Expected Behavior:** Toggling the tip state must synchronously recalculate and bind the displayed grand total to the active payment payload.

## 2. Automation Strategy via Tricentis Tosca (Dual-Control Property Assertions)
    1. Read base donation amount -> Buffer [BaseAmt]
    2. Toggle optional tip OFF
    3. Verify [DisplayedTotal] == {B[BaseAmt]} AND [TipRowAmount] == "0"
