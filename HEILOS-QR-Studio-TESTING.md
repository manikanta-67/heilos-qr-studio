# HEILOS QR Studio — Testing Report

This document records practical testing of HEILOS QR Studio.

> **Contributor instructions:** The team member adding this file should personally run the tests, replace the placeholders with real observations, and commit the completed report from their own GitHub account. Do not mark a test as passed unless it was actually tested.

## Tester Details

- **Tester name:** [Enter your name]
- **GitHub username:** [Enter your GitHub username]
- **Testing date:** [YYYY-MM-DD]
- **Browser and version:** [Enter browser and version]
- **Device / operating system:** [Enter device and OS]

## Test Environment

- Application version / commit: [Enter commit hash or version]
- Excel test workbook: [Describe the workbook used; do not include private data]
- Number of test records: [Enter count]

## Test Results

For each test, record the actual result and mark it as `PASS`, `FAIL`, or `NOT TESTED`.

| # | Test | Expected result | Actual result | Status |
|---|---|---|---|---|
| 1 | Open `index.html` | Application loads without a visible error | [Record observation] | NOT TESTED |
| 2 | Process a valid `.xlsx` workbook | Non-empty data rows are imported | [Record observation] | NOT TESTED |
| 3 | Process a valid `.xls` workbook | Non-empty data rows are imported | [Record observation] | NOT TESTED |
| 4 | Click Process without selecting a file | A helpful validation message appears | [Record observation] | NOT TESTED |
| 5 | Select an unsupported file | The application rejects the file | [Record observation] | NOT TESTED |
| 6 | Import a workbook containing blank rows | Blank rows are skipped | [Record observation] | NOT TESTED |
| 7 | Review the data preview | Preview shows up to ten imported records | [Record observation] | NOT TESTED |
| 8 | Generate QR labels | One label is prepared per imported record | [Record observation] | NOT TESTED |
| 9 | Scan a generated QR code | Encoded fields match the corresponding spreadsheet row | [Record observation] | NOT TESTED |
| 10 | Open the print dialog | Labels appear in the print preview | [Record observation] | NOT TESTED |
| 11 | Use Reset | Imported data and preview are cleared | [Record observation] | NOT TESTED |
| 12 | Open on a mobile-sized screen | Main controls remain usable | [Record observation] | NOT TESTED |

## Issues Found

List reproducible issues with the steps needed to observe them.

1. [Issue or write "No issues observed during the tests performed."]
2. [Additional issue, if any]

## Suggestions

- [Add practical improvement suggestions based on your testing.]

## Summary

- **Tests passed:** [Number]
- **Tests failed:** [Number]
- **Tests not tested:** [Number]
- **Overall result:** [Summarize only what you actually verified.]

---

Testing report prepared by **[Name]** ([GitHub username]) based on the tests recorded above.
