# Chapter 32: Payment Failures, Declines, and Customer Support

## A failed attempt is not the whole story

A payment can fail because of a bank decision, customer cancellation, network issue, validation error, or another reason. The exact error codes and descriptions are documented by the provider and can change. Show customers a calm, actionable message; never expose raw internal errors, credentials, or sensitive risk signals.

Keep the purchase order separate from the payment attempt. A customer may retry using another method, but first check whether the previous attempt could still complete. The order should not be fulfilled twice even if multiple attempts exist.

## Support workflow

Ask for a safe reference such as the internal order number and approximate time. Look up provider IDs from your backend, inspect the verified status, and check webhook or reconciliation records. Share only information appropriate for the customer and support role. Do not ask customers to send full card numbers or PINs.

## Example messages

- Confirmed: “Payment received for order A-204.”
- Pending: “We are checking the payment. Please do not pay again yet.”
- Failed: “This attempt did not complete. You can try another method after we confirm the order status.”

## Exercises and answers

1. A customer sees a failure page but the payment may be delayed. What should support do?
   Answer: Check the backend and provider status before advising a repeat payment.

2. What reference should support avoid requesting?
   Answer: Full card data, CVV, UPI PIN, or any secret credential.

## Challenge and answer

Challenge: Write a support checklist for a missing confirmation.

Answer: Verify the caller and internal order; inspect linked attempts; fetch current payment status; check webhook processing and settlement/reconciliation evidence if needed; record an auditable resolution; send a clear message without sensitive data.

## Key takeaway

Treat failures as payment-attempt outcomes, investigate uncertainty, and communicate safely.

## References

- [Razorpay payment errors](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/)
