# Chapter 59: Build a Payment Reconciliation Workflow — Guided Project

## Goal

Build a daily job that compares internal orders and attempts with Razorpay payments, refunds, and settlement records. Use test data first. The workflow should identify differences, not silently rewrite records.

## Suggested tables

    InternalOrder: order_id, expected_amount, currency, state
    PaymentAttempt: provider_order_id, payment_id, status, amount
    Refund: refund_id, payment_id, amount, status
    SettlementLine: settlement_id, payment_id, gross, fee, adjustment, net
    ReconciliationIssue: type, record_ids, detected_at, resolution

Use stable provider IDs and integer minor units.

## Build steps

1. Choose a bounded date window and documented APIs/reports.
2. Fetch all pages and save a checkpoint.
3. Upsert rows by stable provider ID.
4. Match payments to provider orders and internal orders.
5. Compare amount, currency, and final status.
6. Match refunds to captured payments and compute remaining balance.
7. Match settlement lines and compare documented fees/adjustments.
8. Flag unmatched, duplicate, or inconsistent records.
9. Require an authorized, auditable resolution.
10. Rerun the same window and verify no duplicate records appear.

## Example issue

Internal order says ₹900; provider payment says ₹90.00 because the application divided by 100 twice. Flag the amount mismatch; do not mark the payment paid for that order until the amount and currency are understood.

## Exercises and answers

1. What makes a reconciliation run rerunnable?
   Answer: Stable unique keys, upserts, bounded checkpoints, and idempotent issue handling.

2. Should an unresolved mismatch auto-correct the ledger?
   Answer: No. Preserve evidence and send it for review.

## Challenge and answer

Challenge: A captured payment has no internal order match.

Answer: Search by provider order and metadata reference; inspect the correct environment and date window; record it as unmatched; verify ownership and amount; only link it after an auditable review. Never guess based only on amount.

## Key takeaway

Reconciliation detects and explains differences; it should preserve evidence and require controlled resolution.

## References

- [Razorpay settlements](https://razorpay.com/docs/payments/settlements/)
