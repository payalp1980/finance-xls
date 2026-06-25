# AR-01: Customer Reconciliation

## Business context
Your company needs to reconcile key customer accounts after month-end. Cash receipts were posted in the customer ledger, but there are several unapplied amounts and suspected short payments. Your task is to reconcile invoices against payments for the selected customer group.

## Exercise scope
- Use the provided `scenario-data.xlsx` file.
- There are two worksheets: `CustomerInvoices` and `CustomerReceipts`.
- Identify:
  - invoices still outstanding
  - unapplied payments or deposits
  - short payments and overpayments
  - any mismatched or duplicate document references
- Create a reconciliation summary worksheet named `CustomerReconciliationSummary`.

## Deliverables
1. Reconciliation summary with:
   - total invoiced amount
   - total payments applied
   - unapplied cash
   - outstanding balance
   - count of short payments and overpayments
2. A clean table of outstanding invoices with aging buckets.
3. A separate list of unapplied payments and any exceptions.
4. Notes on issues found, including any suspicious entries.

## Assessment criteria
- Accuracy of reconciliation and outstanding balance
- Correct identification of unapplied cash and exceptions
- Ability to flag short payments or overpayments
- Practical Excel layout and formulas

## Time guideline
- Suggested completion time: 60 minutes
