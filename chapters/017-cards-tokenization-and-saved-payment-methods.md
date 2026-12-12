# Chapter 17: Cards, Tokenization, and Saved Payment Methods

## How card payments fit

Checkout can present card payment options when they are enabled for the merchant and customer. Your application should use the provider’s payment interface and never collect or store raw card numbers or security codes in its own database. Tokenization replaces sensitive card details with a token or reference under defined rules; it does not mean your application can freely reuse a card.

A safe design stores only the identifiers and non-sensitive metadata the integration is permitted to retain. Let the supported Checkout flow handle card entry. Confirm what card-on-file or saved-card experience is available for your account and follow current consent, network, and regulatory requirements.

## Example customer journey

1. Customer chooses a card in Checkout.
2. Checkout and payment partners handle the sensitive entry.
3. Your server verifies the payment result.
4. Your order is marked paid only after the required status is confirmed.
5. If a saved-method feature is enabled, the customer’s consent and provider reference are managed according to its documented flow.

Never invent your own “remember card” checkbox and store card data to implement it.

## Exercises and answers

1. Should an application store a card CVV for future use?
   Answer: No.

2. Does a token automatically remove all consent and compliance responsibilities?
   Answer: No. Follow the provider flow and current requirements for consent and use.

## Challenge and answer

Challenge: Review a checkout database schema for risky card fields.

Answer: Remove raw PAN, CVV, and secret authentication data. Retain only permitted provider IDs and minimal display metadata where documented. Restrict access, encrypt appropriate records, and define retention.

## Key takeaway

Use the supported Checkout/tokenization flow. Keep raw card credentials out of your systems.

## References

- [Razorpay card payments](https://razorpay.com/docs/payments/payment-methods/cards/)
