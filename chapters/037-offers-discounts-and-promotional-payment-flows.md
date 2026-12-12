# Chapter 37: Offers, Discounts, and Promotional Payment Flows

## Be precise about who calculates the discount

An offer may be applied by your own store, by a supported provider feature, or by an eligible payment method. Decide which system is authoritative. For a store discount, calculate it on the backend from trusted rules and product data. Do not accept a discounted total sent only by the browser.

Display conditions clearly: eligible dates, minimum amount, eligible product or method, and any usage limits. Actual offer support and payment-method eligibility can vary, so check current product docs and account setup.

## Example

A promotion gives 10% off a ₹2,000 course, capped at ₹150. The discount is ₹150, so the payable amount is ₹1,850 or 185,000 paise for an INR request. The backend checks the cap, dates, customer eligibility, and whether the promotion has already been redeemed. It stores both original and final amounts for audit.

## Exercises and answers

1. Who should verify a promo code and calculate the final amount?
   Answer: The trusted backend.

2. Why store both list price and discounted amount?
   Answer: To explain the charge, enforce the promotion, and reconcile or refund accurately.

## Challenge and answer

Challenge: A browser sends total ₹100 for a ₹1,000 cart and a code claiming 90% off. How should the server respond?

Answer: Ignore the browser’s claimed total; load product prices and promotion rules on the server; validate eligibility and calculate the approved total; create the provider order only from that result.

## Key takeaway

Promotions are business rules that must be validated server-side and explained transparently.

## References

- [Razorpay offers](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/)
