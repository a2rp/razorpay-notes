# Chapter 28: Full and Partial Refunds

## A refund is a separate operation

A refund returns some or all of a captured payment through a supported flow. It does not erase the original payment. Record a refund entity linked to the payment and internal order, including requested amount, status, reason, actor, and timestamps as appropriate.

A full refund equals the refundable captured amount. A partial refund returns a smaller amount. Validate the remaining refundable balance on the server and prevent concurrent requests from exceeding it. Use integer minor units and the payment currency.

## Safe refund workflow

1. Authorize the staff or business action.
2. Load the verified captured payment.
3. Check the amount and remaining refundable balance.
4. Call the documented refund endpoint with a stable business reference.
5. Store the returned refund ID and status.
6. Process the documented refund webhook or fetch state later.
7. Update customer communication and accounting records.

Razorpay documents operation-specific idempotency for supported refund APIs. Follow the current header, key format, and retry rules for the exact endpoint; do not infer them from payout or payment APIs.

## Exercises and answers

1. Does a refund remove the captured payment record?
   Answer: No. Keep the payment and refund linked.

2. Can two concurrent partial refunds exceed the captured amount?
   Answer: They can unless the application serializes or atomically checks the remaining balance.

## Challenge and answer

Challenge: A ₹1,000 payment already has a ₹300 refund. What is the maximum additional refund in this simple example?

Answer: ₹700, assuming no other adjustments and the provider reports that amount as refundable. Calculate 70,000 paise for an INR amount API and confirm current endpoint rules.

## Key takeaway

Treat refunds as auditable money operations with authorization, balance checks, repeat safety, and status tracking.

## References

- [Razorpay Refunds API](https://razorpay.com/docs/api/refunds/)
