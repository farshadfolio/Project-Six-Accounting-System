# Project Six – Release Checklist

A release is not ready merely because a workbook file has been uploaded. Complete and record each applicable gate.

## A. Source and rights

- [ ] Confirm the maintainer owns or has redistribution rights to every workbook component.
- [ ] Review third-party fonts, icons, images, templates, formulas and embedded code.
- [ ] Add an OSI-approved open-source licence only after rights are confirmed.
- [ ] Confirm the repository description, README and changelog match the actual workbook.

## B. Workbook integrity

- [ ] Open the exact candidate file in the target Microsoft Excel version.
- [ ] No unexplained repair or compatibility warning appears.
- [ ] No unexpected external links, connections, macros or embedded objects remain.
- [ ] All worksheets, defined names, validations, tables, hyperlinks and print areas behave as intended.
- [ ] Force full recalculation with Ctrl + Alt + F9, save, close and reopen.
- [ ] Record workbook checksum, file size, version and test environment.

## C. Functional and accounting tests

- [ ] Sales and purchase source totals reconcile.
- [ ] Receipts and payments reconcile to customer/vendor balances.
- [ ] AR/AP ageing and statements reconcile for tested dates.
- [ ] Inventory quantities and valuation reconcile to movement records.
- [ ] Cost of sales, gross profit, P&L and dashboard reconcile to source data.
- [ ] GST workings are clearly labelled and not represented as filed/approved returns.
- [ ] Boundary cases, returns, partial settlements and period-end cases pass.
- [ ] Known limitations and failed tests are documented.

## D. Privacy and security

- [ ] Use synthetic demonstration data only.
- [ ] Review all cell values, formulas, comments, notes, hidden rows/columns/sheets and defined names.
- [ ] Review document properties, external links, connections, embedded objects and cached content.
- [ ] Review screenshots and documentation for personal or confidential information.
- [ ] Inspect the complete Git history and previous release assets.
- [ ] Confirm the downloadable artifact is the exact tested file.

## E. Public release

- [ ] Repository visibility changed to Public only after all preceding gates pass.
- [ ] Licence file is present and consistent with third-party rights.
- [ ] README explains installation/opening, compatibility, scope and limitations.
- [ ] Changelog and version tag match the artifact.
- [ ] Release notes include test environment and known limitations.
- [ ] Download link works without repository membership.
- [ ] A post-publication download and integrity check passes.

## Evidence

Store test results and screenshots without confidential information. A checkbox must only be marked complete when evidence exists. Do not claim a test, review, user count or release that has not actually occurred.
