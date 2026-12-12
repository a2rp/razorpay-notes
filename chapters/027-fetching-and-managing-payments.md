# Chapter 27: Fetching and Managing Payments

## Fetch to answer a specific question

Payment APIs can retrieve a payment by ID, list payments, retrieve payments associated with an order, and in supported flows change an authorized payment to captured. The Payments API is not a general payment-collection endpoint. Follow the exact operation and current API reference.

Use fetch calls to reconcile uncertain results, support a customer inquiry, or inspect payment state. Verify that the payment belongs to the expected provider order and compare the amount and currency with your own order. Do not expose raw provider responses to customers or logs without filtering.

## Example support lookup

A customer reports an order number, not a Razorpay payment ID. Your server finds the internal order, loads its linked provider order and attempts, then fetches the relevant payment using a server credential. It compares identifiers and status before changing fulfilment. A support agent should not manually mark an order paid based only on a screenshot.

## Exercises and answers

1. Can a fetch response help resolve an unknown timeout outcome?
   Answer: Yes, if you have a trusted entity ID and use the documented lookup path.

2. Should every response field be shown to support staff?
   Answer: No. Display only information needed for the role and protect personal/payment data.

## Challenge and answer

Challenge: A customer says payment succeeded, but your order is pending. Outline the investigation.

Answer: Find the internal order and provider IDs; check server logs with a correlation ID; fetch the relevant payment and compare order, amount, currency, and status; review webhook delivery; update state only through a verified, auditable process.

## Key takeaway

Use payment retrieval for verification and reconciliation, not as a replacement for a well-designed state model.

## References

- [Razorpay Payments API](https://razorpay.com/docs/api/payments/)
