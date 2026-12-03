# Tally MIS India

A no-code monthly finance MIS workflow for Indian CAs, CMAs and financial analysts. Use TallyPrime exports as the only source of reported figures. Use official Indian publications for any legal references.

## Report prompts and Indian law

- [Copy-paste Claude prompts by report](REPORT-PROMPTS.md) includes the Tally exports to upload and the expected result for each example.
- [Indian law in plain English](INDIAN-LAW-EXAMPLES.md) includes examples and a legal review prompt.

## Run the sample

1. Create a private Claude Project. Paste [PROJECT-INSTRUCTIONS.md](PROJECT-INSTRUCTIONS.md) into its project instructions, or provide it with the first message if your interface has no instructions field.
2. Add [Tally-shaped sample data](examples/monthly-pl.csv), [the report template](MIS-TEMPLATE.md) and [official sources](SOURCES.md). The sample is synthetic and contains two months of normalised P&L data.
3. Send: “Prepare the April 2026 monthly management MIS for Demo India Pvt Ltd in INR. Compare with March 2026. Stock 0 in this example is already reflected in Cost of sales. Show controls and mark unavailable sections. Use only the supplied documents.”
4. Compare against [the expected output](examples/EXPECTED.md). Send the report for reviewer sign-off before circulation.

## Run a real month

Open each report in TallyPrime, set the correct month or month-end date, and export it to Excel using Alt+E. Export the prior month on the same accounting basis. Convert each selected sheet to CSV if needed. Keep detail and subtotal rows distinguishable and retain source sheet names and row references.

| TallyPrime report | Use |
| --- | --- |
| Profit & Loss A/c | Current and prior month income, costs and margins |
| Trial Balance | Debit/credit balance and ledger mapping |
| Balance Sheet | Closing position and cash/bank tie-out |
| Bills Receivable and Bills Payable | Invoice-level ageing as at month end |
| Stock Summary | Closing inventory if applicable |
| GSTR-1 and GSTR-3B reports | Optional books-side GST review for the same GSTIN and return period |

Provide the entity, reporting period, INR units, legal form, GST scope if applicable, and ledger mapping to Claude. Use one reporting chat per entity and period. Keep live exports out of GitHub. For Claude uploads use only data permitted by your organisation and remove unnecessary identifiers and account numbers.

This workflow produces management reporting and flags review items. The reviewer handles filings, statutory statements and compliance conclusions separately.
