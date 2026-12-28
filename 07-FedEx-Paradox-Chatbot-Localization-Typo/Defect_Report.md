# Defect Report: FedEx Careers (Paradox Olivia AI) — Location Entity Typo & JD Text Corruption

## 1. Executive Summary
* **Platform:** FedEx Careers (`fedex.paradox.ai` — Olivia Conversational AI)
* **Severity:** Low-Medium (Content Integrity & Entity Binding Defect)
* **Observed Behavior:**
  1. Chatbot prompt renders `"Are you willing to be based in our Hyderbad facility?"` (missing `a`).
  2. Job Description item #8 renders `"Weite, develop, and execute automated test scripts."`
* **Expected Behavior:** Location names should bind to validated master location records (`"Hyderabad"`), and JDs should pass automated spellcheck linting.

## 2. Automation Strategy via Tricentis Tosca (Master Data String Validation)
    1. Capture Olivia chatbot prompt -> Buffer [ChatbotPrompt]
    2. Verify {B[ChatbotPrompt]} Contains "Hyderabad" (FAILS: actual contains "Hyderbad")
