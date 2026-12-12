# Chapter 60: Common Integration Recipes and Troubleshooting Guide

## Recipe: Checkout remains pending

Check the internal order and provider order IDs; inspect the payment attempt; verify webhook delivery and raw-body signature handling; fetch current status through the documented API; reconcile before asking the customer to pay again.

## Recipe: Checkout signature mismatch

Confirm the order ID comes from the server’s saved attempt; confirm the payment ID and signature were passed unchanged; ensure the correct API secret and environment are used; prefer the official SDK helper; compare using a safe method. Do not disable validation.

## Recipe: Webhook signature mismatch

Verify the configured webhook secret for that endpoint; retain the raw request bytes before JSON middleware; check the signature header; do not parse and reserialize the body before HMAC calculation. Use a test event to diagnose.

## Recipe: Duplicate order or fulfilment

Search by internal order ID and provider IDs; check frontend double submissions, browser retries, webhook duplicates, and worker retries; add database uniqueness and atomic state transitions. Product-specific idempotency must follow the endpoint contract.

## Recipe: Refund or payout outcome unknown

Keep the operation in an unknown/pending state; find its stored operation ID and idempotency key if supported; query or retry according to that product’s documented rules; do not create a new intent until the first outcome is known.

## Exercises and answers

1. What is the safest first action when the result is uncertain?
   Answer: Preserve the attempt and fetch/reconcile the current state, rather than immediately creating another money operation.

2. What should never be pasted into a support ticket?
   Answer: API secrets, webhook secrets, authorization headers, CVV, PIN, or full card data.

## Challenge and answer

Challenge: Create a short incident note for a failed webhook deployment.

Answer: Include incident window, affected endpoint and environment, safe event IDs, customer/order impact, root cause, recovery action, reconciliation results, owner, and follow-up controls. Exclude secret values and unnecessary personal data.

## Key takeaway

Diagnose by matching IDs, environment, signatures, and current provider state. Preserve uncertainty until it is resolved.

## References

- [Razorpay API errors](https://razorpay.com/docs/api/errors/)
