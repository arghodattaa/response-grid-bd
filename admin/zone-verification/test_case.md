# TC_ADM_03 - Verify Flood and Waterlogged Zone

- Name: Central Crisis Administrator
- Test Case ID: TC_ADM_03
- Priority: High
- Module: Flood Zone Verification
- Test Designed by: Abdur Rahman Sharif
- Test Designed date: 21-12-2026
- Description: Verify that the admin can verify a reported flood/waterlogged zone so it becomes visible to all users.
- Precondition: Admin is logged in. Citizens have submitted geo-tagged SOS reports for the zone.

| Test Steps | Test Data | Expected Results | Actual Results | Status |
|---|---|---|---|---|
| Open "Verify Zones" page | Menu: Flood & Waterlogged Zones | The list of reported zones is displayed | Reported zones list was displayed | Pass |
| Select a reported zone | Zone: Sunamganj Sadar, Ward 4; SOS reports: 12 | Zone details and SOS reports are displayed | Zone details and 12 SOS reports were shown | Pass |
| Set the severity and click "Verify" | Severity: High | The zone is marked as Verified | Zone status changed to Verified | Pass |
| Open the public flood map | Map page | The verified zone appears on the map with High severity | Verified zone appeared on the map in red | Pass |

Post Condition: Zone verification status is stored in the database and is visible to citizens, NGOs and volunteers.
