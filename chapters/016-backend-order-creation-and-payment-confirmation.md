# Chapter 16: Backend Order Creation and Payment Confirmation

## Let the backend own the money decision

The backend validates the user’s cart, calculates price and tax using trusted data, creates a Razorpay Order, and records the result. After Checkout, the backend verifies the returned payment signature using the expected provider order ID saved in its own database and the secret held server-side. Then it checks payment status as required by the chosen integration.

Never accept the amount, internal order ID, or provider order ID as proof merely because the browser sent it. Load the expected values from your database and compare them.

## Verification outline

    expected = database.findAttempt(internalOrderId)
    verifySignature(
        orderId = expected.providerOrderId,
        paymentId = request.paymentId,
        signature = request.signature,
        secret = serverSecret
    )
    if valid and statusAllowsFulfilment:
        markPaidAndEnqueueFulfilmentOnce()

Use Razorpay’s maintained SDK helper where available and follow its current instructions. The status check and capture behavior depend on account configuration and payment flow.

## Transaction safety

Update payment state and create a fulfilment job atomically or through a durable outbox. This avoids showing paid while losing the fulfilment action after a process crash. Make the job safe to retry with a unique internal order key.

## Exercises and answers

1. Where should the expected provider order ID come from during signature verification?
   Answer: The backend’s saved record, not an untrusted browser value.

2. Why should fulfilment be idempotent?
   Answer: Verification, webhooks, or job retries may repeat; the customer must not receive duplicate fulfilment.

## Challenge and answer

Challenge: A valid signature is received, but the payment is still authorized. What next?

Answer: Follow the integration’s documented capture configuration and verify the required final status before fulfilment. Do not treat signature validity alone as proof that funds are captured.

## Key takeaway

Verify against server-owned values, check the relevant payment state, and make fulfilment repeat-safe.

## References

- [Razorpay Orders API](https://razorpay.com/docs/api/orders/)
