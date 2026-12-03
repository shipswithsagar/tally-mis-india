# Tally MIS India

A no-code monthly finance MIS workflow for Indian CAs, CMAs and financial analysts. Use TallyPrime exports as the only source of reported figures. Use official Indian publications for any legal references.

## Start here

Open the [Claude Projects setup guide](claude-projects/00-SETUP.md). Pick a workflow, paste its instructions into a private Claude Project, then attach the Tally exports for the report you want.

| Claude Project | Reports | First run |
| --- | --- | --- |
| [Monthly MIS](claude-projects/01-monthly-mis.md) | MIS, P&L, trial balance, balance sheet, cash flow | Use the [synthetic P&L CSV](examples/monthly-pl.csv) and compare the result with the [expected output](examples/EXPECTED.md) |
| [Sales and working capital](claude-projects/02-sales-and-working-capital.md) | Sales summary, receivables, payables, stock | Try a sales summary or ageing example from the project page |
| [GST books review](claude-projects/03-gst-books-review.md) | Books-side GSTR-1 and GSTR-3B comparisons | Try the IGST difference example from the project page |

You can also use the [all-in-one project instructions](PROJECT-INSTRUCTIONS.md) and [full report prompt playbook](REPORT-PROMPTS.md). For statutory context, see [Indian law examples](INDIAN-LAW-EXAMPLES.md) and the [official source register](SOURCES.md).

## Run a real month

Open each report in TallyPrime, set the correct month or month-end date, and export it to Excel using Alt+E. Export the prior month on the same accounting basis. Convert each selected sheet to CSV if needed. Keep detail and subtotal rows distinguishable and retain source sheet names and row references.

| TallyPrime report | Use |
| --- | --- |
| Profit & Loss A/c | Current and prior month income, costs and margins |
| Cash Flow and Cash/Bank Book | Actual receipts and payments and opening-to-closing cash reconciliation |
| Sales Register and Credit Note Register | Net sales, credits and period changes |
| Trial Balance | Debit/credit balance and ledger mapping |
| Balance Sheet | Closing position and cash/bank tie-out |
| Bills Receivable and Bills Payable | Invoice-level ageing as at month end |
| Stock Summary | Closing inventory if applicable |
| GSTR-1 and GSTR-3B reports | Optional books-side GST review for the same GSTIN and return period |

Provide the entity, reporting period, INR units, legal form, GST scope if applicable, and ledger mapping to Claude. Use one reporting chat per entity and period. Keep live exports out of GitHub. For Claude uploads use only data permitted by your organisation and remove unnecessary identifiers and account numbers.

This workflow produces management reporting and flags review items. The reviewer handles filings, statutory statements and compliance conclusions separately.

## Reference

The project-by-project setup was inspired by [EurthTech’s Claude for CA](https://github.com/eurth/claude-for-ca). This repository is an export-based toolkit for Indian finance reporting.
