# TC_ADM_06 - Generate and Download Coverage Report

- Name: Central Crisis Administrator
- Test Case ID: TC_ADM_06
- Priority: Medium
- Module: Coverage & Audit Reports
- Test Designed by: Abdur Rahman Sharif
- Test Designed date: 21-12-2026
- Description: Verify that the admin can generate a relief coverage and audit report for a date range and download it.
- Precondition: Admin is logged in. Delivery and handover records exist for the selected dates.

| Test Steps | Test Data | Expected Results | Actual Results | Status |
|---|---|---|---|---|
| Open "Coverage & Audit Reports" page | Menu: Reports | Report page with date filters is displayed | Report page opened | Pass |
| Select the date range and click "Generate" | From: 01-12-2026, To: 20-12-2026 | Coverage summary and audit table are displayed | Summary and audit table were displayed | Pass |
| Click "Download PDF" | Format: PDF | The report is downloaded as a PDF file | The PDF file was downloaded successfully | Pass |

Post Condition: Report is generated from stored records and the download is logged for audit.
