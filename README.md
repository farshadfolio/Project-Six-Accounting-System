# Project Six – Accounting System

Project Six is an Excel-based accounting and management information system (MIS) workbook designed to bring routine small-business accounting records and reports into one structured file.

The project is being developed as a practical, transparent learning and portfolio project. It is not presented as a certified accounting package or a replacement for professional accounting software.

## Project status

**Status: In development – pre-release**

The workbook is being completed and tested in stages. Features and reports may change before the first stable release. The repository will document the development process and preserve meaningful version history.

## Design goals

- Keep routine accounting records organised in a single workbook.
- Connect transaction registers with customer, vendor, inventory and reporting workflows.
- Use traceable formulas and structured supporting sheets where practical.
- Maintain compatibility with Microsoft Excel 2013 wherever possible.
- Use realistic but synthetic demonstration data in any public release.

## Workbook areas

The current development scope includes the following areas:

- Customer and vendor master records
- Sales and purchase registers
- Receipts and payments
- Accounts receivable and accounts payable ageing
- Customer and vendor statements
- Inventory records and costing
- GST working and reconciliation structure
- Gross profit analysis
- Profit and loss reporting
- Management dashboard

**Important:** This list describes the intended/current workbook scope; it does not mean every module is complete. The GST working, inventory valuation, costing integration and final management reports are among the areas being completed and validated.

## Development roadmap

The planned sequence is:

1. Complete unit-cost, sales-cost and cost-of-goods-sold integration.
2. Complete the invoice-entry workflow.
3. Complete inventory controls and inventory valuation.
4. Complete gross profit analysis.
5. Complete the profit and loss report.
6. Build and validate the dashboard.
7. Run end-to-end checks and prepare the first stable release.

Roadmap items will be marked complete only after implementation and testing.

## Compatibility

- Target: Microsoft Excel 2013 or later.
- The workbook uses Excel formulas and worksheet-based workflows.
- Recalculate formulas in Excel after structural or formula changes. For a full recalculation, use **Ctrl + Alt + F9**, save the workbook, and verify key reports and date scenarios.

Compatibility with other spreadsheet applications is not guaranteed.

## Repository and releases

Development is maintained in this repository. Changes should be documented through commits, and stable milestones may be published as tagged releases. Older releases will remain part of the project's version history.

The accounting financial year represented by sample data is separate from the software version number.

## Data protection

Never publish real business records in this repository. Before sharing a workbook, remove or replace:

- Customer and vendor names, addresses, phone numbers and tax identifiers
- Real invoices, bills, receipts and payment records
- Bank details, credentials and other confidential information
- Any third-party content that is not permitted to be redistributed

Public examples should use synthetic demonstration data only. Check the complete Git history before making a repository public; deleting sensitive data from the latest version does not necessarily remove it from earlier commits.

## Limitations and disclaimer

Project Six is an educational and portfolio project under active development. It is supplied as-is, without a guarantee that it is suitable for a particular business, statutory filing, tax computation or financial decision.

Users are responsible for checking formulas, source records, tax treatment and outputs against applicable requirements and obtaining professional advice where needed. Always test on a copy of the workbook and retain independent backups.

## Contributions and feedback

Feedback, reproducible bug reports and suggestions are welcome. Please describe the workbook version, the relevant worksheet, the steps to reproduce the issue and the expected versus actual result. Do not include confidential business or personal data in an issue.

See [CONTRIBUTING.md](./CONTRIBUTING.md), [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md), [SUPPORT.md](./SUPPORT.md), [SECURITY.md](./SECURITY.md), the [workbook test plan](./docs/WORKBOOK_TEST_PLAN.md), and the [release checklist](./docs/RELEASE_CHECKLIST.md). Maintainer preparation for the OpenAI programme is documented in [Codex for OSS readiness](./docs/CODEX_FOR_OSS_READINESS.md). External contributions remain restricted until a project licence is selected and added.


## Development demo workbook

A Stage 5 development demo workbook has been added for review:

- [Download PROJECT_SIX_DEMO_PREVIEW.xlsx](./PROJECT_SIX_DEMO_PREVIEW.xlsx)

**Preview status:** This is a development preview, not a stable release. It has not passed the complete Excel functional test plan or final privacy review. Do not use it for live business accounting, statutory filing or financial decisions. The repository remains private while these release gates are completed.

## Licence

No open-source licence has been applied yet. A licence will be added after confirming that the workbook, included assets, templates and any embedded code can legally be redistributed under the selected terms.
