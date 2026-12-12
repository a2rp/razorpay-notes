# Chapter 30: Reconciliation and Matching Payment Records

## Why reconciliation is necessary

Your order database, Razorpay payment records, refund records, settlement reports, and bank statements describe related but different events. Reconciliation compares them so missed webhooks, duplicate processing, failed fulfilment, and accounting differences can be found.

Match records using stable IDs first: internal order ID, provider order ID, payment ID, refund ID, and settlement ID. Amount and timestamp are helpful checks, but should not be the only key. Store currency and amount in integer minor units. Use bounded date ranges and respect pagination.

## A practical daily workflow

1. Fetch or download the provider records for a date window.
2. Normalize field names without losing original IDs.
3. Match each payment to an internal order and attempt.
4. Match refunds and adjustments to the original payment.
5. Compare settlement totals with the official settlement report.
6. Place unmatched, duplicated, or amount-mismatched rows in a review queue.
7. Save the time window and checkpoint for repeatable runs.

Make the process rerunnable: upsert by provider ID rather than inserting duplicate rows.

## Exercises and answers

1. Why are amount and timestamp weak as the only match key?
   Answer: Different transactions can share an amount and close timestamps.

2. What should happen to an unmatched payment?
   Answer: It should be flagged for investigation, not silently discarded or assigned arbitrarily.

## Challenge and answer

Challenge: Your database has an order with no webhook, but the provider report shows a captured payment with the matching provider order ID.

Answer: Fetch the payment, verify order, amount, currency, and status, record the evidence, update the internal state through an auditable reconciliation action, and ensure fulfilment occurs once.

## Key takeaway

Reconciliation is a repeatable control process, not a one-time spreadsheet exercise.

## References

- [Razorpay settlements and reconciliation](https://razorpay.com/docs/payments/settlements/)
