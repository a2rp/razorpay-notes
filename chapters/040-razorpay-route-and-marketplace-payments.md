# Chapter 40: Razorpay Route and Marketplace Payments

## Platforms have more than one payee

A marketplace may collect from a buyer and distribute funds to linked sellers or service providers. Razorpay Route is a platform product for supported transfer and split-payment workflows. It is different from a normal customer payment and different from RazorpayX payouts. Availability, onboarding, settlement rules, and API capabilities must be verified for the account.

Map the money flow before coding: who is the merchant of record, who owns refunds, how fees are represented, which seller account receives a transfer, and how reversals or disputes affect the platform. These questions can involve contractual and regulatory requirements; get qualified advice for the business model.

## Example marketplace booking

A customer pays ₹2,000 for a booking. The platform has an internal booking record, a provider order/payment, and a seller account reference. If the supported Route flow allows a split, store each transfer ID and amount alongside the payment. A later refund or reversal must follow the documented relationship and business policy.

## Exercises and answers

1. Is Route identical to a RazorpayX bank payout?
   Answer: No. They are distinct products and operations.

2. Should the client choose the destination seller account?
   Answer: No. The backend should validate the seller relationship and permitted transfer.

## Challenge and answer

Challenge: Design records for a buyer payment split between two sellers.

Answer: Store booking/order ID, verified payment ID, platform fee calculation, linked account IDs, each transfer ID and amount, transfer status, and reversal/refund references. Reconcile total allocations against the captured amount and documented rules.

## Key takeaway

Marketplace money movement requires explicit ownership, linked records, and careful treatment of refunds and disputes.

## References

- [Razorpay Route](https://razorpay.com/docs/route/)
