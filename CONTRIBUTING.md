# Contributing to Project Six

Thank you for taking an interest in Project Six. Please follow the [Code of Conduct](./CODE_OF_CONDUCT.md) and read [Support](./SUPPORT.md) guidance before opening a discussion. The project is under active development, and contribution guidance may evolve as the workbook and repository mature.

## Before contributing

- Read the project README and check the current development status.
- For substantial changes, open an issue first to discuss the problem and proposed approach.
- Keep changes focused and explain why they are needed.
- Do not submit real customer, vendor, employee, bank or transaction data.
- Do not include passwords, access tokens, tax identifiers or other confidential information.

## Reporting a bug

When reporting a problem, include:

1. The workbook version or commit/release being tested.
2. The worksheet and relevant cell/range, where applicable.
3. Clear steps to reproduce the issue.
4. Expected behaviour and actual behaviour.
5. The Excel version and environment used.
6. A small synthetic example, if it helps explain the issue.

Remove confidential information before attaching screenshots or sample files.

## Proposing a change

Describe the accounting or workflow problem first, then explain the proposed change. For formula changes, include the logic, assumptions, affected reports and test cases.

Changes should preserve the project's stated Excel 2013 compatibility target unless the proposal explicitly discusses a change to that target.

## Workbook testing expectations

Where relevant, test:

- Normal transactions and boundary cases.
- Date and financial-year transitions.
- Blank, zero and duplicate values.
- Links between source registers and downstream reports.
- Formula recalculation and report totals.
- Effects on existing worksheets and workflows.

After formula or structural changes, recalculate in Excel, save the workbook and verify affected outputs. Test on a copy and retain a backup.

## Pull requests

A pull request should:

- Explain the reason for the change.
- List affected worksheets, formulas or documentation.
- Describe tests performed and their results.
- Identify any known limitations or follow-up work.
- Contain no confidential or third-party material that cannot be redistributed.

## Licensing

Until a project licence is added, do not assume that the repository content is available for reuse, modification or redistribution. Check with the project maintainer before submitting third-party material or contributions that depend on external assets.
