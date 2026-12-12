# Chapter 15: Frontend Checkout Integration

## Show Checkout without trusting the browser

The frontend collects customer interaction and opens Checkout with data prepared by your server. It may display a public key ID, provider order ID, amount, currency, and safe customer-facing details. The secret must never be sent to the browser.

A simplified client flow:

    const order = await fetch("/api/checkout-order", { method: "POST" }).then(r => r.json())
    openCheckout({
      key: order.publicKeyId,
      order_id: order.providerOrderId,
      amount: order.amount,
      currency: order.currency
    })

This is pseudocode to explain data flow. Use the current Checkout library and exact option names from Razorpay’s official guide. The server endpoint should authenticate the customer, load the cart, compute the total, and create the provider order.

## Handle every user outcome

The customer can complete, cancel, close the dialog, lose connectivity, or retry. Show clear progress and a neutral pending state when the outcome is unknown. Do not display “paid” merely because a JavaScript callback fired. Send the returned identifiers to your backend and wait for the server’s verification result.

Protect against double clicks by disabling the submit action while a request is in flight, but do not rely on that UI control for duplicate safety. The backend must enforce its own rules.

## Exercises and answers

1. Which credential belongs in browser code?
   Answer: Only values documented as public, such as the Checkout key ID; never the secret.

2. What should the UI show if the verification request times out?
   Answer: A pending or “checking payment” state and a way to refresh status safely.

## Challenge and answer

Challenge: Add a loading state, cancellation message, and retry behavior.

Answer: Disable repeated submissions while creating the order; show Checkout; on cancellation explain that no confirmation was received and fetch current server status before offering a retry; after success submit identifiers for verification; show success only after the backend confirms.

## Key takeaway

Frontend code handles interaction, not payment authority.

## References

- [Razorpay Standard Checkout integration](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/build-integration/)
