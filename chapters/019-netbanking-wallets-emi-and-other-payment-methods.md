# Chapter 19: Netbanking, Wallets, EMI, and Other Payment Methods

## Build a method-neutral checkout

Netbanking may redirect to a bank page; a wallet may require a wallet-specific confirmation; EMI options can depend on issuer, amount, card, and account configuration. The checkout experience and final status can differ, but your application should maintain one dependable internal order and payment state model.

Prefer the provider’s supported Checkout interface instead of implementing bank or wallet credential forms yourself. Availability and eligibility can change by merchant, customer, transaction, and product. Display options returned by the supported flow rather than promising every customer every method.

## Example: payment redirect

The customer selects a method, leaves your site to authorize it, and returns later. Your browser can show a confirmation screen, but the server must verify the resulting payment. If the customer closes the bank tab, keep the order pending until the integration’s status check or webhook resolves it.

For EMI, make clear that final terms are determined by the eligible payment method and provider flow. Do not advertise an installment as guaranteed before the option is confirmed.

## Exercises and answers

1. Why should the backend use a method-neutral payment state machine?
   Answer: Many methods have different user journeys and delays, but all need consistent verification and fulfilment controls.

2. Can a customer-facing banner guarantee EMI eligibility?
   Answer: No. Eligibility depends on the supported transaction and provider rules.

## Challenge and answer

Challenge: Write a safe fallback for a bank redirect that never returns.

Answer: Preserve the pending attempt; let the customer revisit an order-status page; query current status from the backend or process the relevant webhook; allow a new attempt only after checking the earlier one and preventing duplicate fulfilment.

## Key takeaway

Different payment methods change the customer journey. They do not remove server verification.

## References

- [Razorpay payment methods](https://razorpay.com/docs/payments/payment-methods/)
