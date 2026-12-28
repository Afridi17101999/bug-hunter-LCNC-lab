# Defect Report: FedEx Careers (Paradox Olivia AI) — Location Entity Typo & JD Text Corruption

## 1. Executive Summary
* **Defect ID:** `BUG-FDX-007`
* **Platform:** FedEx Careers (`fedex.paradox.ai` — Olivia Conversational AI & Job Description View)
* **Severity:** Low-Medium (Content Integrity & Entity Binding Defect)
* **Priority:** P3 (Reduces brand polish and risks broken location-matching queries)
* **Defect Classification:** Unvalidated Free-Text Entity & Missing Spellcheck / Master Data Binding
* **Observed Behavior:**
  1. The Olivia AI chatbot prompt renders: `"Are you willing to be based in our Hyderbad facility?"` (missing the letter `a` in `"Hyderabad"`).
  2. Job Description item #8 renders: `"Weite, develop, and execute automated test scripts."` (typo `"Weite"` instead of `"Write"`).
* **Expected Behavior:** Facility and city names should bind to validated master location records (`"Hyderabad"`), and job description text should pass automated spellcheck/linting prior to publishing.

---

## 2. Steps to Reproduce (STR)
1. Open the target QA Automation role listing on **FedEx Careers** (`fedex.paradox.ai`).
2. Read item #8 in the Job Description section (`"Weite, develop, and execute automated test scripts."`).
3. Launch the **Olivia AI** conversational screening flow on the same posting.
4. Proceed to the location-preference prompt.
5. **Result:** The chatbot displays `"Hyderbad"` instead of `"Hyderabad"`.

---

## 3. Root Cause Analysis (RCA)
* **Hardcoded Chatbot Prompt String:** Instead of injecting a normalized location entity (`{job.location.city}` from an authoritative master table), the question text likely contains a manually typed string (`"Hyderbad"`).
* **Missing CI/CD Content Linting:** Job description drafts and screening templates do not appear to run through an automated spellcheck or dictionary validation gate before going live on the portal.

---

## 4. Recommended Fix
* **Bind to Master Location Data:** Replace hardcoded city names in Paradox Olivia templates with structured tokens linked to a validated HRIS/ATS location catalog (`"Hyderabad"`).
* **Automated Pre-Publish Copy Gate:** Integrate a spellcheck/grammar check (e.g., `cspell` or CMS linter) into the job-requisition publishing workflow.

---

## 5. Evidence
![FedEx Paradox Olivia AI Typo](./evidence/fedex-paradox-typo.jpeg)

---

## 6. How to Catch This in Tricentis Tosca (Master Data String Validation)

### A. Modules / Engines Used
* **XScan (HTML Engine):** Capture the Olivia chatbot prompt element (`Chatbot_Prompt`) and the Job Description list item (`JD_Bullet_8`).
* **TBox Set Buffer / Verification:** Cross-check rendered strings against canonical master data values stored in a Tosca TestCase Design / TestSheet.

### B. Tosca TestStep Design

| Step | Control / Action | Attribute / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **TBox Set Buffer** | `Hyderabad` | `Buffer` (`ExpectedCity`) | Loads canonical city name from master data |
| **2** | `Chatbot_Prompt` | `InnerText` | `Buffer` (`PromptText`) | Captures rendered Olivia AI question |
| **3** | **TBox Evaluation Tool** | `{B[PromptText]}` | `Verify` (`Contains "{B[ExpectedCity]}"`) | **FAILS** — actual text contains `"Hyderbad"` |
| **4** | `JD_Bullet_8` | `InnerText` | `Verify` (`Contains "Write, develop"`) | **FAILS** — actual text starts with `"Weite, develop"` |

### C. Why This Tosca Test Works
When job postings and conversational flows are localized across dozens of cities, hardcoding names leads to silent typos that can break analytics or keyword searches. Validating UI copy against a **master data buffer** catches entity drift automatically during regression runs.
