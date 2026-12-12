# Chapter 20: Payment Status, Callbacks, and Customer Experience

## Callback is not the whole truth

Checkout can call a frontend handler when it receives a result. The browser may also close, lose network, or reload before your backend records anything. A callback is useful for immediate customer feedback and for sending payment identifiers to your server, but it should not independently authorize fulfilment.

A robust state model includes at least pending, verified-paid, failed, and needs-review states. Use the exact provider statuses relevant to your integration. Avoid changing a final paid record back to failed just because a stale or out-of-order message arrives.

## Example UI flow

    Creating order -> Opening Checkout -> Checking result
    Verified by server -> Show confirmed
    No final result yet -> Show pending with refresh
    Verified failure -> Show retry option after checking prior attempt

Explain what the customer can do next. Do not make them pay again while an earlier attempt may still succeed. Provide a support reference that is safe to share, such as your internal order number, not secrets or full payment credentials.

## Exercises and answers

1. What is the frontend callback good for?
   Answer: Immediate UI response and transmitting the result to the backend for verification.

2. What state should appear if the backend cannot yet confirm?
   Answer: Pending or checking, not falsely successful.

## Challenge and answer

Challenge: A callback reports success but the verification endpoint times out. What does the page show?

Answer: A neutral “We’re checking your payment” state, with a safe status refresh. The server reconciles the attempt; fulfilment waits for verified status.

## Key takeaway

Be honest with the customer while the backend resolves the authoritative payment state.

## References

- [Razorpay payment verification](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/)
