# Defect Report: Cognizant Careers — False Error Modal on Successful Resume Overwrite

## 1. Executive Summary
* **Platform:** Cognizant Careers / Candidate Profile Portal
* **Severity:** Medium-High (False Negative Alert & Duplicate Submission Loop)
* **Defect Classification:** Frontend-Backend Response Contract Mismatch
* **Observed Behavior:** Replacing an existing resume succeeds on the backend, yet the UI shows `"Error: We couldn't save your resume. Please try submitting again."`
* **Expected Behavior:** UI should display a success confirmation when storage persistence returns `200 OK` / `201 Created`.

## 2. Automation Strategy via Tricentis Tosca (UI + REST API Reconciliation)
    1. Upload Updated_Resume_v2.pdf and click Save
    2. Verify UI error modal Exists == False (FAILS: false error modal displayed)
    3. GET /api/candidate/profile/resume -> Verify resumeFileName == "Updated_Resume_v2.pdf" (PASSES)
