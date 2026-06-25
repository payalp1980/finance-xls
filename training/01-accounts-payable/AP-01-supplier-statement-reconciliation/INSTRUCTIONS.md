# AP-01: Supplier Statement Reconciliation

## Business context
Your company receives a supplier statement from a major vendor at month-end. The accounts payable ledger should match the supplier statement, but there are discrepancies. Your role is to reconcile the supplier statement against the purchase ledger, identify unmatched items, and flag duplicates or incorrect records.

## Exercise scope
- Use the provided `scenario-data.xlsx` file.
- There are two worksheets: `SupplierStatement` and `PurchaseLedger`.
- Identify:
  - invoices on the supplier statement not in the ledger
  - ledger invoices not on the supplier statement
  - credit notes or payments that explain the differences
  - duplicate invoice numbers or amounts
- Prepare a reconciliation summary on a new worksheet named `ReconciliationSummary`.

## Deliverables
1. Reconciliation summary worksheet showing:
   - Total supplier statement balance
   - Total ledger balance
   - Difference and explanation
   - Count of unmatched supplier items
   - Count of unmatched ledger items
   - Duplicate/exception items found
2. A clean list of unmatched supplier statement items and unmatched ledger items.
3. A short notes section describing any data quality issues you found.

## Assessment criteria
- Reconciliation completeness
- Correct matching logic
- Identification of duplicates and discrepancies
- Ability to explain differences clearly
- Use of Excel functions/setup in a practical way

## Time guideline
- Suggested completion time: 60 minutes
