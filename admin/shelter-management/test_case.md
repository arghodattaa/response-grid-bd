# TC_ADM_04 - Add Shelter with Valid and Invalid Capacity

- Name: Central Crisis Administrator
- Test Case ID: TC_ADM_04
- Priority: Medium
- Module: Shelter & Medical Camp Management
- Test Designed by: Abdur Rahman Sharif
- Test Designed date: 21-12-2026
- Description: Verify that the admin can add a shelter and that the system rejects an invalid (negative) capacity.
- Precondition: Admin is logged in and the Manage Shelters & Medical Camps page is accessible.

| Test Steps | Test Data | Expected Results | Actual Results | Status |
|---|---|---|---|---|
| Click "+ Add Shelter" | Menu: Shelters & Camps | The Add Shelter form is displayed | Add Shelter form opened | Pass |
| Enter valid shelter details and click "Save" | Name: Govt. Primary School Shelter; Capacity: 300 | The shelter is saved and appears in the shelter list | Shelter saved and shown in the list with capacity 300 | Pass |
| Click "+ Add Shelter" again and enter invalid capacity | Name: Test Shelter; Capacity: -50 | Error "Capacity must be a positive number" is displayed and the shelter is not saved | The system accepted -50 and saved the shelter | Fail |

Post Condition: Only valid shelters are stored in the database and shown in the shelter list.
