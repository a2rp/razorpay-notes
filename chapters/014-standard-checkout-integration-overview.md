# Chapter 14: Standard Checkout Integration Overview

## The pieces of a Checkout integration

Standard Checkout provides the customer-facing payment selection interface, while your backend remains responsible for trusted order creation and payment verification. A typical integration has a frontend, a backend, a database, Checkout, and a webhook receiver.

    Browser -> backend: request checkout for internal order
    Backend -> Razorpay: create provider order
    Browser -> Checkout: open using order details and public key ID
    Checkout -> browser handler: return payment identifiers/signature
    Browser -> backend: submit result for server verification
    Razorpay -> webhook endpoint: asynchronous event

The browser callback improves user experience; it should not be the only signal your backend trusts. A webhook may arrive before or after the browser returns.

## Plan before coding

Document your routes, data ownership, key storage, amount unit, status transitions, and retry behavior. Decide how the UI handles cancellation and delayed confirmation. Make webhook processing idempotent and record event IDs.

Use the official integration guide for current Checkout script/package, configuration options, supported methods, and signature-verification instructions. Do not copy old examples without checking their version.

## Exercises and answers

1. Which side creates the trusted provider order?
   Answer: The backend.

2. Why use both a Checkout handler and a webhook?
   Answer: The handler gives immediate browser feedback; the webhook provides an asynchronous server-to-server event for reliable synchronization.

## Challenge and answer

Challenge: Draw a sequence diagram and mark where a secret may be used.

Answer: The backend uses the secret for API calls and verification. The browser may receive the documented key ID and order data, but never the key secret. The backend verifies the result, updates its database, and fulfils once.

## Key takeaway

Checkout is one piece of a server-owned payment workflow. Keep secrets and final decisions on the backend.

## References

- [Razorpay Standard Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/)
