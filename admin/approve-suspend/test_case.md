# TC_ADM_02 - Approve NGO and Suspend Volunteer

- Name: Central Crisis Administrator
- Test Case ID: TC_ADM_02
- Priority: High
- Module: NGO & Volunteer Management
- Test Designed by: Abdur Rahman Sharif
- Test Designed date: 21-12-2026
- Description: Verify that the admin can approve a pending NGO and suspend an active volunteer account.
- Precondition: Admin is logged in. One NGO request is pending and one volunteer account is active.

| Test Steps | Test Data | Expected Results | Actual Results | Status |
|---|---|---|---|---|
| Open "Approve / Suspend" page | Menu: NGOs & Volunteers | Pending NGOs and volunteers list is displayed | Pending list was displayed | Pass |
| Select the pending NGO and click "Approve" | NGO: Sylhet Relief Foundation | NGO status changes to Approved | Status changed to Approved | Pass |
| Select the active volunteer and click "Suspend" | Volunteer: Karim Uddin | A confirmation prompt is displayed | Confirmation prompt appeared | Pass |
| Confirm the suspension | Click "Yes" | Volunteer status changes to Suspended and cannot log in | Success message appeared, but status still showed Active | Fail |

Post Condition: NGO approval and volunteer suspension are saved in the database and shown in the user list.
