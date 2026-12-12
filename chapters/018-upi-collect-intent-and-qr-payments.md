# Chapter 18: UPI Collect, Intent, and QR Payments

## One payment method, several experiences

UPI can appear as different customer flows, such as a collect request, an app intent, or a QR scan. The exact options available depend on Checkout, account configuration, device, and current provider support. Do not treat “UPI” as one identical interaction.

A mobile intent may open a compatible UPI app and later return the customer to your application. That return is useful for navigation, but it is not proof of payment. Network switching, app closure, or a delayed bank response can leave the customer unsure.

## Design for the return path

Persist the internal order and provider order before launching the UPI experience. When the customer returns, show “checking payment” while the backend looks up verified status. If no final result is available, offer a safe status refresh rather than creating a second charge. For QR flows, display the amount and order context clearly and let server-side status drive fulfilment.

Do not fabricate a QR payload or collect a customer’s UPI PIN. Use the official flow.

## Exercises and answers

1. A customer returns from a UPI app to your success URL. Is that sufficient to fulfil?
   Answer: No. Verify server-side status.

2. What should the interface do when a UPI result is delayed?
   Answer: Show a pending state and refresh the existing attempt safely.

## Challenge and answer

Challenge: Plan a mobile UPI journey that handles the customer switching apps.

Answer: Create the order on the server; open the provider-supported intent; keep the order ID in app state and backend records; on return, query server status; show pending if unresolved; fulfil only after verification and deduplicate webhook updates.

## Key takeaway

UPI intent or QR changes the interaction, not the need for trusted server-side payment status.

## References

- [Razorpay UPI payments](https://razorpay.com/docs/payments/payment-methods/upi/)
