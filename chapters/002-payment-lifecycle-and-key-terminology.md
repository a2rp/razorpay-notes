# Chapter 2: Payment Lifecycle and Key Terminology

## One purchase can have several states

A customer journey and a payment record are related, but they are not the same object. Your application creates its own order, usually creates a Razorpay Order for Checkout, and may see one or more Payment attempts. A payment can be authorized before it is captured. A failed attempt does not necessarily mean the customer abandoned the overall order; they may try again. A refund is a later operation and should be recorded separately.

A useful lifecycle to learn is:

    cart -> internal order -> Razorpay Order -> Payment attempt
         -> authorized -> captured -> settlement
         -> optional refund or dispute

Not every payment follows every step. Status names and available transitions depend on product and configuration, so consult the API reference for the exact endpoint.

## Example: distinguish attempt from purchase

Suppose internal order O-52 is for ₹500. The first payment attempt fails. The customer retries and the second attempt is captured. Your order should link to both attempts, but fulfil only once after the successful payment is verified. If a refund happens later, preserve the original captured payment and attach the refund record to it.

A record design could be:

    Order: O-52, amount_due=50000, fulfilment=pending
    Attempt A: payment_id=pay_example_1, status=failed
    Attempt B: payment_id=pay_example_2, status=captured
    Refund: refund_example_1, payment_id=pay_example_2, amount=50000

These are fictional IDs for teaching.

## Common words

- Authorized: the payment method approved the transaction, but the money may not yet be captured.
- Captured: the payment has been captured according to the configured flow.
- Settlement: the later movement of funds to the merchant according to settlement arrangements.
- Refund: a request to return some or all of a captured amount.
- Reconciliation: comparing provider records with your own records to find mismatches.

## Exercises and answers

1. A customer has two attempts, one failed and one captured. How many internal purchases should be fulfilled?
   Answer: One, after verifying the captured attempt.

2. Is settlement the same as payment authorization?
   Answer: No. Authorization is a payment-stage result; settlement concerns later fund movement.

3. Should a refund erase the original payment record?
   Answer: No. Keep both records linked for an accurate audit trail.

## Challenge and answer

Challenge: Propose fields for storing an order and its attempts.

Answer: Store an internal order ID, expected amount and currency, customer reference, fulfilment state, and timestamps. Store each attempt separately with provider order ID, payment ID when available, status, amount, and verification result. Link refunds and disputes to their payment. Add unique constraints so webhook retries cannot trigger duplicate fulfilment.

## Key takeaway

Model orders, attempts, captures, refunds, settlements, and disputes as related records with separate lifecycles.

## References

- [Razorpay payment lifecycle](https://razorpay.com/docs/payments/payment-gateway/)
