# Project Six – Preliminary Privacy Review

**Workbook reviewed:** `PROJECT_SIX_DEMO_PREVIEW.xlsx`  
**Review status:** Preliminary only – not approved for public release  
**Review date:** 19 December 2026

## Checks completed

- XLSX ZIP integrity test completed successfully.
- 28 worksheets detected; all are visible.
- No hidden rows detected.
- No external workbook links detected.
- No VBA project detected.
- No `customXml`, external-link, data-connection or embedded-file parts detected in the package.
- Hidden columns R:AC in `GST_SUMMARY` contain month-start helper dates for Apr-2025 through Mar-2026.
- Defined name `OperationalDate` refers to `PAYMENT_REGISTER!$D$1`.
- Workbook metadata includes creator `user` and last editor `Project Six Contributors`.
- A placeholder email `demo@example.invalid` appears in `COMPANY_DATA!C17`.
- A text scan did not identify values matching common Indian mobile, GSTIN, PAN or IFSC patterns.

## Items requiring attention before public release

1. **Transaction-specific comment:** `SALES_RETURN!AT9` contains invoice ID `INV00247`, receipt amount, customer ID `CUST012`, return ID `SET00006` and an explanation of an accounting adjustment. Although these appear to be demo identifiers, the comment exposes detailed transaction context. Replace it with a generic explanatory note or remove it after confirming it is not needed.
2. **Hidden helper columns:** The hidden month-start dates in `GST_SUMMARY!R:AC` appear consistent with period-selection logic. Confirm their formulas and intended use in Excel before release.
3. **All comments:** Review the remaining GST guidance comments and confirm that they contain no internal notes or personal information.
4. **Metadata and residual data:** The scan is not exhaustive. A manual review of all sheets, formulas, data validation lists, named ranges, chart objects, document properties and any cached values is still required.
5. **Git history:** Review every historical commit and uploaded artifact for confidential data before changing repository visibility.

## Important limitation

This review used package inspection and read-only workbook parsing. It did not recalculate formulas in Microsoft Excel, validate accounting outputs, or prove that the workbook contains no personal or confidential information. Do not interpret the absence of pattern matches as proof that the workbook is anonymised.

The workbook was not saved through the inspection library because its reader warned that an Excel data-validation extension is unsupported and could be lost on save. Any workbook edits should be made in desktop Excel or by a method that demonstrably preserves all workbook features, followed by a fresh integrity and functional review.

## Release decision

**Not cleared for public release.** Keep the repository private until the transaction comment is addressed, the full privacy review is completed, Excel testing passes, and the licence/third-party rights review is resolved.
