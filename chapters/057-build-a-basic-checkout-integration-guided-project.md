# Chapter 57: Build a Basic Checkout Integration — Guided Project

## Goal

Build a small shop checkout that creates an internal order, opens Standard Checkout, verifies the result, and fulfils once. Use Test Mode and follow the current official integration guide for exact SDK and option names.

## Project steps

1. Create a Product table with server-owned names and prices in integer minor units.
2. Create an Order table with customer ID, total, currency, and pending status.
3. Add a backend endpoint that authenticates the customer, recalculates the cart, and creates a Razorpay Order.
4. Save the provider order ID and return only the public key ID, amount, currency, and provider order ID.
5. Open Checkout in the frontend and submit returned identifiers to a verification endpoint.
6. Load the expected provider order ID from the database; verify signature with the server secret; check required payment status.
7. Atomically mark paid and enqueue one fulfilment job.
8. Add webhooks, event deduplication, logs, and a status page.

## Sample amount test

Two items at ₹450 each total ₹900, or 90,000 paise for this INR example. The browser must not be allowed to replace that total.

## Exercises and answers

1. Where is the secret used?
   Answer: Only on the backend for authenticated calls and signature verification.

2. What stops a second callback from shipping twice?
   Answer: An atomic paid/fulfilled transition plus an idempotent fulfilment job.

## Challenge and answer

Challenge: Add a cancelled payment and retry path.

Answer: Keep the internal order pending, inspect current status before another attempt, create a distinct attempt as allowed, link it to the same business order, and fulfil only after one verified eligible payment.

## Key takeaway

Build the smallest safe flow first: server amount, provider order, server verification, single fulfilment.

## References

- [Razorpay Standard Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/build-integration/)
