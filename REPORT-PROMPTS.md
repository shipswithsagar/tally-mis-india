# Copy-paste Claude prompts by Tally report

Use with [Project Instructions](PROJECT-INSTRUCTIONS.md). Replace [Entity], [Period], [Prior Period], and [Month End]. Use INR. Each example is synthetic and independent, except the monthly MIS example, which uses the repository CSV.

## 1. Profit & Loss A/c

**Upload:** P&L for both months and a ledger export for any material movements you want to explain.

> Prepare the P&L for [Entity], [Period] vs [Prior Period]. Show revenue, cost of sales, gross profit, operating expenses and operating profit. Show change in INR and percent, and gross and operating margins. List the three largest absolute movements across comparable detail rows. Cite workbook and row for each amount. Flag unexplained drivers and missing independent tie-outs.

**Example:** Revenue ₹10,00,000 vs ₹9,00,000. Expected change +₹1,00,000 (+11.11%). With cost of sales ₹6,00,000, current gross profit is ₹4,00,000 and gross margin is 40%.

## 2. Trial Balance

**Upload:** Detailed trial balance with debit and credit columns, ledger names and dates.

> Check the [Entity] trial balance as at [Month End]. Sum debit and credit detail independently, excluding subtotals. Show total debit, total credit and difference. Flag duplicate and unmapped ledger rows and unexpected balances for review. If unbalanced, give me the strongest evidence and leave downstream reports provisional.

**Example:** Debits ₹1,50,000 and credits ₹1,48,000. Expected exception: debit excess ₹2,000. Request the relevant ledger details.

## 3. Balance Sheet and cash/bank

**Upload:** Closing Balance Sheet, matched Trial Balance and cash/bank ledger summaries.

> Prepare the management Balance Sheet snapshot for [Entity] as at [Month End]. Show assets, liabilities, equity and cash/bank. Reconcile assets to equity plus liabilities and map the Tally grouping of the current-period result. Reconcile cash/bank to the corresponding closing ledger balances and show overdrafts separately. Identify differences and state whether external bank reconciliation evidence was supplied.

**Example:** Assets ₹12,00,000, liabilities ₹7,50,000 and equity ₹4,50,000. Expected difference ₹0. Cash ₹20,000 plus bank ₹80,000 gives ₹1,00,000 in book balances.

## 4. Bills Receivable

**Upload:** Invoice-level receivables, due dates, open amounts and receivables control balance.

> Age [Entity] open customer invoices as at [Month End] using due dates. Break out not due, 1–30, 31–60, 61–90, over 90 and unknown due date. Show totals and top overdue parties by coded ID. Show customer advances and unallocated credits separately and reconcile to the comparable ledger balance.

**Example:** Invoice A has ₹20,000 open, due 15 April, assessed 30 April. Expected result: 15 days overdue and ₹20,000 in the 1–30 bucket.

## 5. Bills Payable

**Upload:** Invoice-level payables, due dates, open amounts and payables control balance.

> Age [Entity] open supplier invoices as at [Month End]. Show the same overdue buckets as receivables and a separate total falling due within the next 7 calendar days (day 1 to day 7). Show supplier advances and unallocated credits separately. Reconcile to the comparable ledger balance. Flag date gaps for the reviewer.

**Example:** ₹15,000 due 5 May as at 30 April is ₹15,000 in not due and in the next-7-days subtotal. Count it once in total payables.

## 6. Stock Summary

**Upload:** Stock Summary with quantity, unit, value and valuation method. Add the inventory GL if the entity maintains a comparable balance.

> Summarise [Entity] stock as at [Month End] by item or group. Show quantity, unit and closing value with the stated valuation method. Flag negative quantities, unusual values and missing valuation details. Reconcile the total to the comparable inventory ledger if available. Use movement or ageing data only when provided.

**Example:** 100 units at ₹120 per unit gives ₹12,000 closing stock. If the comparable ledger is ₹12,500, show stock less ledger = −₹500 and request a bridge.

## 7. GSTR-1 books-side review

**Upload:** Tally GSTR-1 report plus outward invoice and credit/debit note details.

> For [Entity], [GSTIN alias] and [Period], reconcile the Tally outward supply registers to the Tally GSTR-1 report. Compare taxable value and CGST, SGST/UTGST, IGST and cess separately. Show credits, amendments, timing and excluded or unresolved items separately. Return a difference table with invoice references. Use the legal notes for context and label portal filing status “Not verified” when evidence is unavailable.

**Example:** Comparable taxable sales ₹1,00,000 and recorded downward credit note ₹5,000 give ₹95,000. If the corresponding Tally summary is ₹96,000, show a ₹1,000 summary excess and check the underlying rows.

## 8. GSTR-3B books-side review

**Upload:** Tally GSTR-3B and GSTR-1 reports, GST ledgers and supporting Tally vouchers.

> For [Entity], [GSTIN alias] and [Period], compare equivalent outward tax amounts in Tally GSTR-1 and the Tally GSTR-3B view by tax head. Show reverse charge, ITC, reversals and other adjustments separately if supported. List differences and evidence required. Leave portal amounts, filing status and final ITC eligibility unverified without supporting evidence.

**Example:** Comparable outward IGST is ₹18,000 in the Tally GSTR-1 report and ₹17,500 in the Tally GSTR-3B report. Expected difference (3B less 1) −₹500. Review the source vouchers before drawing a conclusion.

## 9. Monthly management MIS

**Upload:** The relevant Tally exports plus [MIS template](MIS-TEMPLATE.md).

> Prepare the [Period] MIS for [Entity] against [Prior Period] using MIS-TEMPLATE.md. Complete the input inventory and reconcile each area before drafting your summary. Include P&L, working capital, cash, material movements and actions only where supported. Give the calculated values, source references, open differences and draft sign-off fields.

**Example:** Use [the sample CSV](examples/monthly-pl.csv) for April vs March 2026. Expected operating profit ₹1,50,000 vs ₹1,30,000. Cash, ageing and GST are unavailable. See [full sample result](examples/EXPECTED.md).

## 10. Cash flow and cash reconciliation

**Upload:** Tally Cash Flow, Cash/Bank Book or cash and bank ledgers with voucher detail, and opening/closing Trial Balance or Balance Sheet. Set the same period and confirm which accounts count as cash and cash equivalents.

> Build a direct-method management cash flow for [Entity] for [Period] using actual cash and bank movements. Show customer collections, operating payments, investing flows, financing flows and unclassified movements with source references. Exclude and reconcile transfers between in-scope cash and bank accounts so they do not inflate receipts and payments. Exclude non-cash entries. Reconcile opening cash plus net movement to closing cash, showing any separately evidenced FX effect and any unexplained difference. Keep unsupported classifications unclassified. Show the prior period only if comparable data exists.

**Example:** Opening cash ₹1,00,000. Customer collections ₹80,000 less operating payments ₹50,000 yield ₹30,000 operating inflow. Equipment purchase ₹20,000 and loan proceeds ₹10,000 give net cash increase ₹20,000. Expected closing cash ₹1,20,000. A ₹5,000 transfer from bank to petty cash within scope has zero effect on total cash. If the book closing balance is ₹1,19,500, flag a ₹500 shortfall.

[TallyHelp — Cash Flow report](https://help.tallysolutions.com/tally-prime/accounting-financial-reports/cash-flow-and-projection-report-tally/)

## 11. Sales summary

**Upload:** Detailed Sales Register and relevant Credit Note Register for both periods, plus P&L sales ledger totals for reconciliation. Include item, units and customer identifiers only if needed for the requested breakdowns.

> Build the net sales summary for [Entity] for [Period] versus [Prior Period]. Show invoice count, invoiced sales excluding GST after invoice-level discounts, returns and sales credits excluding GST, net sales, movement in INR and percent, and GST separately where supported. Count unique posted invoices and avoid subtracting credits twice if the register already nets them. Exclude cancelled, optional and non-sales vouchers. Separate sales from collections. Show top customers and items by net sales only where invoice detail supports and reconciles the breakdown. Tie net sales to comparable P&L sales ledgers, explain documented scope differences, and flag the residual.

**Example:** Three posted invoices total ₹1,00,000 excluding GST after invoice discounts. A separate ₹5,000 sales return gives ₹95,000 net sales. Prior net sales ₹90,000 gives growth of ₹5,000 (+5.56%). If comparable P&L sales are ₹94,500, flag a ₹500 difference (register less P&L).

[TallyHelp — Sales Register](https://help.tallysolutions.com/how-to-work-with-sales-register-in-tallyprime/) · [Credit Note Register](https://help.tallysolutions.com/credit-note-register/)

For a legal question, use the [legal notes and review prompt](INDIAN-LAW-EXAMPLES.md).
