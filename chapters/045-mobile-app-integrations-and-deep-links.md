# Chapter 45: Mobile App Integrations and Deep Links

## Mobile adds app switching and uncertain returns

A mobile customer may move from your app to Checkout or a UPI app and back through a callback or deep link. The return can be delayed, interrupted, or triggered more than once. Persist the internal order and attempt on the backend; do not rely on in-memory app state alone.

Never ship a Razorpay API secret in an iOS or Android app. Mobile binaries can be inspected. The app should ask your backend to create the provider order, then use the supported mobile SDK or Checkout flow with only documented client-side values. Send the result back to the server for verification.

## Example return flow

    App requests checkout session from backend
    Backend creates and saves provider order
    App opens supported Checkout/UPI flow
    App resumes through approved callback
    App asks backend for order status
    Backend verifies payment; app displays that result

Register links carefully so another application cannot spoof a sensitive return action. Treat deep-link parameters as untrusted input.

## Exercises and answers

1. Can a mobile app safely hide the secret through obfuscation?
   Answer: No. Keep secrets on the server.

2. What should happen if the app is killed during payment?
   Answer: On relaunch, load the internal order from the backend and check verified status.

## Challenge and answer

Challenge: A deep link says payment succeeded but the app has no matching local order.

Answer: Do not fulfil. Send the reference to the backend, validate that it belongs to the signed-in customer and a known attempt, verify provider status, then display the backend’s result.

## Key takeaway

Mobile callbacks help navigation; server verification controls the payment outcome.

## References

- [Razorpay mobile integrations](https://razorpay.com/docs/payments/payment-gateway/mobile-integration/)
