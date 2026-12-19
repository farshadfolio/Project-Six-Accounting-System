# Project Six – Workbook Test Plan

**Applies to:** Stage 5 development preview  
**Status:** Test protocol; execution evidence has not yet been recorded  
**Target application:** Microsoft Excel 2013 or later

## 1. Before testing

1. Download the workbook from the repository.
2. Save an untouched backup.
3. Open the working copy in desktop Microsoft Excel.
4. If Excel displays a repair, compatibility, link, macro, or security warning, stop and record the exact message. Do not ignore or bypass it.
5. Confirm that all expected worksheets are present and that no unexpected external data connection or macro prompt appears.

## 2. Recalculation

1. Open the workbook in Excel.
2. Press **Ctrl + Alt + F9** to force a full recalculation.
3. Save, close and reopen the working copy.
4. Check key totals and reports again after reopening.
5. Record any formula errors, unexpected blanks, changed totals or broken navigation.

## 3. Functional test areas

| Area | Test |
|---|---|
| Navigation | Follow the Home page links to each major worksheet and back. |
| Masters | Check customer, vendor and product lookups using valid, blank and invalid IDs. |
| Sales | Test invoice dates, multiple line items, quantities, rates, discounts and invoice totals. |
| Purchases | Check purchase line calculations and vendor references. |
| Receipts | Test full, partial, excess and unapplied receipts; verify customer balances. |
| Payments | Test full and partial supplier payments; verify vendor balances. |
| AR/AP ageing | Check current and overdue items around period-end and ageing bucket boundaries. |
| Statements | Compare customer/vendor statement movements and closing balances with source registers. |
| Inventory and costing | Reconcile opening stock, purchases, sales, returns, adjustments and closing valuation. |
| GST working | Confirm period selection and source-data mapping; do not treat the workbook as a filed return. |
| Reports | Reconcile gross profit, P&L and dashboard totals to underlying registers when implemented. |

## 4. Boundary and regression cases

Test at minimum:

- First and last day of a financial year.
- Transactions immediately before and after a reporting cut-off.
- Zero quantity, zero rate, blank reference and duplicate reference.
- Partial settlement, full settlement and overpayment.
- Sales return or purchase return against a settled and an unsettled invoice.
- No-transaction period and a period with multiple transactions on one date.
- A customer/vendor with no opening balance and one with an outstanding balance.

Use synthetic records only. Do not enter real customer, vendor, employee, bank or tax data into test copies intended for sharing.

## 5. Evidence to record

For each test, record:

- Workbook filename and version/commit.
- Excel edition and version.
- Worksheet and test case.
- Expected result and actual result.
- Pass/fail and reproducible steps.
- Screenshot with all personal and business information removed, if useful.

## 6. Release gate

A release should not be labelled stable until:

- The workbook opens and saves in the declared Excel compatibility target.
- Full recalculation completes without unexplained formula errors.
- Core register-to-report reconciliations pass.
- Privacy and embedded-content reviews are complete.
- Known limitations are documented.
- The exact released workbook is tested and its checksum/version recorded.

**Important:** This test plan is not evidence that these tests have passed. Results must be recorded only after the tests are actually performed.
