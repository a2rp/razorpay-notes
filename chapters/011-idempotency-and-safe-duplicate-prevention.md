# Chapter 11: Idempotency and Safe Duplicate Prevention

## The duplicate problem

A client can lose a response after the server has sent a request. If it blindly repeats a money-moving action, the same business intent may happen twice. Idempotency is a way to identify repeated attempts at one logical operation where the specific API supports it. It is not a magic header that applies to every Razorpay endpoint.

For a supported operation, follow that operation’s exact contract: key format, required header, retention period, payload rules, and response behavior. Reuse the same key only for retries of the same intent, with the same meaningful request. A genuinely new refund or payout needs a new intent and key.

## Your own database still needs protection

Even when a provider supports idempotency, prevent duplicate fulfilment locally. Give your internal order a unique ID; store the provider event or operation ID; make the transition from unpaid to fulfilled atomic; and reject a second fulfilment attempt.

Example:

    if order.payment_verified and not order.fulfilled:
        mark order fulfilled inside a database transaction
        enqueue fulfilment with a unique order key

## Product-specific caution

Razorpay documents different idempotency behavior for some payout, refund, and transfer operations. Webhook deduplication uses the incoming event identity and is a separate concern. Confirm the current endpoint reference; do not assume standard payment creation has the same header or rules.

## Exercises and answers

1. The response to a supported refund request is lost. Should a retry use a new key?
   Answer: No. Follow the refund endpoint contract and reuse the same operation identity and request.

2. A webhook arrives twice. Is outbound API idempotency enough?
   Answer: No. Deduplicate webhook events and make local business effects idempotent.

## Challenge and answer

Challenge: Describe a safe retry for an uncertain payout.

Answer: Persist the payout intent and documented idempotency key before sending it. On timeout, query or retry according to the payout contract using the same key and payload. Do not create a new payout until the first intent’s outcome is known.

## Key takeaway

Use operation-specific idempotency and independently make your own fulfilment safe to repeat.

## References

- [Razorpay idempotency guidance](https://razorpay.com/docs/api/)
