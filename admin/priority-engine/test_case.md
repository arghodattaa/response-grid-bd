# TC_ADM_05 - Monitor Underserved-Zone Priority Engine

- Name: Central Crisis Administrator
- Test Case ID: TC_ADM_05
- Priority: Medium
- Module: Priority Engine Monitoring
- Test Designed by: Abdur Rahman Sharif
- Test Designed date: 21-12-2026
- Description: Verify that the admin can view the ranked list of underserved zones and filter zones that received no aid.
- Precondition: Admin is logged in. Several verified zones exist with different delivery records.

| Test Steps | Test Data | Expected Results | Actual Results | Status |
|---|---|---|---|---|
| Open "Priority Engine" page | Menu: Underserved Zones | Zones are displayed in order of priority score | Zones were ranked from highest to lowest score | Pass |
| Apply the filter | Filter: No delivery in last 24 hours | Only zones with no recent delivery are displayed | Filtered list showed 3 zones | Pass |
| Click on the top zone | Zone: Sunamganj Sadar, Ward 4 | Zone details (SOS count, last delivery time, priority score) are displayed | Zone details were displayed correctly | Pass |

Post Condition: Priority list reflects the latest SOS and delivery data from the database.
