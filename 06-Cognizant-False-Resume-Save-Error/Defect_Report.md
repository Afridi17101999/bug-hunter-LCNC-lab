# Defect Report: Cognizant Careers — False Error Modal on Successful Resume Overwrite

## 1. Executive Summary
* **Defect ID:** `BUG-COG-006`
* **Platform:** Cognizant Careers / Candidate Profile Portal
* **Severity:** Medium-High (False Negative Alert & Duplicate Submission Loop)
* **Priority:** P1 (Degrades candidate trust and triggers redundant re-uploads)
* **Defect Classification:** Frontend–Backend Response Contract Mismatch
* **Observed Behavior:** Uploading/replacing an existing resume persists the new file on the backend, yet the UI displays `"Error: We couldn't save your resume. Please try submitting again."`
* **Expected Behavior:** The UI should display a success confirmation when storage persistence returns `200 OK` / `201 Created` (or handle valid overwrite payloads without triggering the catch block).

---

## 2. Steps to Reproduce (STR)
1. Log in to the **Cognizant Careers** candidate profile portal with an existing resume already uploaded.
2. Upload/overwrite the resume with a new file (e.g., `Updated_Resume_v2.pdf`) and click **Save**.
3. Observe the modal/toast displayed on screen (`"Error: We couldn't save your resume. Please try submitting again."`).
4. Refresh the page or inspect the candidate profile resume section.
5. **Result:** The backend actually saved the new resume (`Updated_Resume_v2.pdf`), even though the UI showed an error modal.

---

## 3. Root Cause Analysis (RCA)
* **Response Contract Mismatch:** The frontend likely expects a specific JSON shape or status code (e.g., strictly `200 OK` with `{ success: true }`), while the overwrite endpoint returns a different valid success response (such as `201 Created`, `204 No Content`, or an empty body), causing the client promise handler to fall into the generic error modal.
* **UI–Persistence Desync:** Because no post-upload profile refresh or backend reconciliation runs before showing the error, users are falsely prompted to retry an operation that already succeeded.

---

## 4. Recommended Fix
* **Normalize API Success Handling:** Treat any `2xx` HTTP response (`res.ok`) as a successful persistence event and align the overwrite endpoint response schema with the frontend parser.
* **Optimistic / Reconciled UI State:** Re-fetch the latest saved resume metadata (`resumeFileName`, `updatedAt`) after upload before displaying a failure message.

---

## 5. Evidence
![Cognizant False Resume Save Error](./evidence/cognizant-false-resume-error.png)

---

## 6. How to Catch This in Tricentis Tosca (UI + REST API Reconciliation)

### A. Modules / Engines Used
* **XScan (HTML Engine):** Capture `Resume_Upload_Input`, `Save_Button`, and `Error_Modal`.
* **API Engine (REST):** Send `GET /api/candidate/profile/resume` to independently verify backend persistence.

### B. Tosca TestStep Design

| Step | Control / API Endpoint | Attribute / Expression | ActionMode | Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `Resume_Upload_Input` | `Updated_Resume_v2.pdf` | `Input` | Uploads replacement resume |
| **2** | `Save_Button` | `Click` | `Input` | Triggers overwrite save |
| **3** | `Error_Modal` | `Exists` | `Verify` (`False`) | **FAILS** — false error modal is rendered |
| **4** | `GET /api/candidate/profile/resume` | `StatusCode` | `Verify` (`== 200`) | **PASSES** — backend request succeeded |
| **5** | `GET /api/candidate/profile/resume` | `resumeFileName` | `Verify` (`== "Updated_Resume_v2.pdf"`) | **PASSES** — proves file was persisted despite UI error |

### C. Why This Tosca Test Works
UI-only checks stop at the error modal and assume the save failed. Pairing the **UI negative assertion** with a **REST API persistence check** immediately exposes false-negative UX bugs where the database succeeds while the frontend lies.
