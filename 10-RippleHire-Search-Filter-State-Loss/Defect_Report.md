# Defect Report: RippleHire — Search Filter Modal Overwrites Primary Keyword State

## 1. Executive Summary
* **Defect ID:** `BUG-RIP-010`
* **Platform:** RippleHire (`ee.ripplehire.com` — LTM Careers Page)
* **Severity:** High | **Priority:** P1
* **Defect Classification:** State Management Failure / Search Filter Regression
* **Observed Behavior:** Applying `Experience = 5` in the **FILTER JOBS** modal clears the primary keyword (`Tosca`). Results jump from **7 matching jobs** to **108 jobs** (`EXP: 5 years` only).
* **Expected Behavior:** Secondary filters merge with the existing keyword (`/jobs?keyword=Tosca&experience=5`).

## 2. Steps to Reproduce (STR)
1. Open the **LTM Careers Page** powered by **RippleHire**.
2. Search `"Tosca"` — displays **7 jobs** (*Evidence 1*).
3. Open **FILTER JOBS** modal (*Evidence 2*), select `Experience = 5` (*Evidence 3*), tap **Apply**.
4. **Actual Result:** `"Tosca"` is dropped and **108 jobs** appear (*Evidence 4*). **[FAIL]**

## 3. Root Cause Analysis (RCA)
* Isolated state objects cause clicking **Apply** to overwrite the query string and reset `keyword` to `null` instead of merging parameters.

## 4. Recommended Fix
* Merge modal filters into a shared state object (`{ ...currentQuery, experience: selectedExp }`) and keep both active filter chips visible.

## 5. Evidence
![Evidence 1](./evidence/ripplehire-filter-bug-1.jpeg)
![Evidence 2](./evidence/ripplehire-filter-bug-2.jpeg)
![Evidence 3](./evidence/ripplehire-filter-bug-3.jpeg)
![Evidence 4](./evidence/ripplehire-filter-bug-4.jpeg)

## 6. Tricentis Tosca Automation Strategy
| Step | Control / Action | Expression | ActionMode | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| 1 | TBox Set Buffer | `Tosca` | Buffer (`SearchKeyword`) | Store keyword |
| 2 | `Search_Input` / `Search_Button` | `{B[SearchKeyword]}` / `Click` | Input | Search Tosca (7 jobs) |
| 3 | `Filter_Icon` / `Experience_Dropdown` / `Apply_Button` | `Click` / `5` / `Click` | Input | Apply secondary filter |
| 4 | `Active_Filter_Tags` | `InnerText` | Verify (Contains `{B[SearchKeyword]}`) | **FAILS** — keyword dropped |
| 5 | `Active_Filter_Tags` | `InnerText` | Verify (Contains `5`) | Confirm experience active |
