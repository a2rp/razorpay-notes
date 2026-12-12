# Chapter 61: Glossary, Review Checklist, and Next Steps

## Glossary

- API: A documented interface that lets software exchange requests and responses.
- Authorization: A payment-stage approval; it may precede capture.
- Capture: The payment operation that confirms collection according to the configured flow.
- Checkout: The customer-facing payment experience.
- Idempotency: Safe handling of repeated requests for the same operation where supported.
- Internal order: Your business record describing the purchase.
- Payment attempt: One effort to pay for an order.
- Provider order: A Razorpay order used in a supported payment flow.
- Reconciliation: Comparing provider, application, and settlement records.
- Refund: A separate operation returning some or all of a captured payment.
- Settlement: Provider-recorded movement of funds to a merchant under account terms.
- Webhook: An asynchronous server-to-server event notification.

## Final review checklist

    [ ] Amount is calculated on the backend in the documented unit
    [ ] API secret and webhook secret remain server-side
    [ ] Test and Live Mode configuration are separated
    [ ] Checkout signature and webhook signature are validated correctly
    [ ] Payment status is checked before fulfilment
    [ ] Duplicate events and retries are safe
    [ ] Refunds, payouts, and Route transfers use distinct workflows
    [ ] Logs redact credentials and unnecessary customer data
    [ ] Monitoring, support, settlement, and reconciliation owners exist
    [ ] Current account and API requirements were checked in official docs

## Exercises and answers

1. What is the central rule for payment authority?
   Answer: The backend verifies provider state against server-owned order data before it fulfils.

2. What should you do when docs differ from an old chapter example?
   Answer: Follow the current official endpoint documentation and update the notes.

## Challenge and answer

Challenge: Explain the payment flow to a new teammate in five sentences.

Answer: The server calculates and saves the order. It creates a Razorpay Order and gives Checkout only the documented public data. The customer completes or abandons a method. The server validates the returned signature and the payment’s required status, while webhooks help synchronize later events. Fulfilment and accounting updates are deduplicated and reconciled.

## Key takeaway

Razorpay integrations are reliable when server-side verification, safe event processing, clear customer communication, and reconciliation work together.

## Next steps

Build the Chapter 57 project in Test Mode; then practise webhook recovery and reconciliation. Review Razorpay’s official documentation for current fields, product availability, security guidance, and account-specific requirements before using any flow in production.


## References

- [Razorpay documentation](https://razorpay.com/docs/)
