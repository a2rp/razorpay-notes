# Chapter 21: Payment Signature Verification

## What the signature check proves

In the standard Checkout flow, the backend verifies the signature returned with payment identifiers. Razorpay’s documented Checkout signature uses an HMAC-SHA256 over the server-known order ID, a separator, and the payment ID, keyed with the API secret. Follow the exact current documentation or the official SDK helper.

Critical rule: load the expected order ID from your own database. Do not trust an order ID supplied only by the browser. Keep the secret on the backend. Compare signatures using a constant-time comparison when implementing the check yourself.

Conceptual pseudocode:

    message = saved_order_id + "|" + returned_payment_id
    expected = HMAC_SHA256(api_secret, message)
    valid = constant_time_equal(expected, returned_signature)

This is a teaching outline; prefer the official utility for your language.

## Signature is one check, not the entire workflow

A valid signature confirms the signed Checkout data matches the expected formula. Your application still needs to confirm the payment belongs to the intended order and amount and has a status appropriate for fulfilment. Capture behavior may depend on account settings.

## Exercises and answers

1. Where does the expected order ID come from?
   Answer: The server’s saved order record.

2. Does a valid signature alone prove the payment is captured?
   Answer: No. Check the required payment status and capture flow.

## Challenge and answer

Challenge: Why is it dangerous to sign the order ID sent back by the browser without checking your database?

Answer: An attacker could substitute a different order ID and ask the server to verify a payment against the wrong business purchase. Bind the payment attempt to server-owned order data.

## Key takeaway

Use the documented Checkout signature formula, trusted server-side values, and a status check before fulfilment.

## References

- [Razorpay signature verification](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps/)
