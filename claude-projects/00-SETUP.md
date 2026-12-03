# Set up Tally MIS India in Claude

## 1. Pick a workflow

| Project | Use it for |
| --- | --- |
| [Monthly MIS](01-monthly-mis.md) | Close review, trial balance, P&L, balance sheet and cash flow |
| [Sales and working capital](02-sales-and-working-capital.md) | Sales movement, collections, supplier payments and stock |
| [GST books review](03-gst-books-review.md) | Compare Tally's GSTR-1 and GSTR-3B views and investigate differences |

## 2. Configure Claude

Open [Claude Projects](https://claude.ai/projects) and create a project. Set its visibility to private if the option is shown. Copy the **Project instructions** section from your chosen workflow into the project instructions. Add reference files named by the workflow as project context. Attach the reports for the current job in its chat, so it is clear which reporting period you intend to use. Features and labels can vary by Claude interface.

## 3. Export and run

In TallyPrime, open the report, set its period or as-of date, then export to Excel using Alt+E. Include the entity alias, INR units, prior period where needed, and any ledger mapping. Retain column headings and distinguish subtotals from detail. Convert tabs to separate CSVs if Claude cannot read them reliably. Use exports your organisation permits and remove unnecessary personal and bank details. Keep live company reports out of GitHub.

Copy one request from your chosen workflow, replace the placeholders, attach the source exports and send it. Compare the output to Tally before sharing.

## Try the sample in five steps

1. Create a Monthly MIS project using [the project instructions](01-monthly-mis.md#project-instructions).
2. Add the [MIS template](../MIS-TEMPLATE.md).
3. Attach the [synthetic P&L CSV](../examples/monthly-pl.csv).
4. Send: “Prepare April 2026 MIS for Demo India Pvt Ltd and compare it with March 2026. Use INR. Show the P&L movement, explain which check lacks an independent control report, and mark missing areas unavailable.”
5. Compare with the [expected output](../examples/EXPECTED.md). Operating profit should be ₹1,50,000 vs ₹1,30,000.

[Claude Projects help](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) · [Tally export help](https://help.tallysolutions.com/export-data-in-tally/)
