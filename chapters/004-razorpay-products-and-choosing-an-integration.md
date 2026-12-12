# Chapter 4: Razorpay Products and Choosing an Integration

## Choose for the job

Razorpay offers multiple ways to collect, manage, or move money. The best fit depends on how much control your application needs and what your account is eligible to use. Learn the product boundary before writing code.

- Standard Checkout is a common choice when your application creates an order and opens a payment interface.
- Payment Links can collect payment through a shareable hosted link.
- Invoices combine a billing document with a way to collect payment.
- Subscriptions support recurring billing workflows.
- Payment Pages can provide a hosted collection page.
- Route supports platform or marketplace fund distribution workflows.
- RazorpayX covers business payout and banking workflows; a payout is not the same thing as collecting a customer payment.

Names, access, methods, and API capabilities can change. Check current product documentation and account access before selecting a design.

## A decision example

A small online shop with its own web application may choose Checkout so the cart, order, and fulfilment remain connected. A consultant who needs to request a one-time payment without building a checkout could evaluate a Payment Link or invoice. A platform paying multiple sellers should study Route and the associated compliance and account setup before promising a split-payment feature.

Write down the user journey first:

    Who pays?
    What is being purchased?
    Is payment one-time or recurring?
    Does money need to be distributed to other accounts?
    Who reconciles and supports the transaction?

## Avoid product confusion

Checkout is a user interface within a collection flow. A payment link is a collection artifact. A subscription adds recurring billing state. Route transfers and RazorpayX payouts describe separate money movement use cases. Do not assume APIs or idempotency behavior from one product apply to another.

## Exercises and answers

1. A developer wants a monthly membership charge. Which product area should they investigate first?
   Answer: Subscriptions, while confirming supported methods and account eligibility.

2. A marketplace pays sellers after a customer purchase. Is this automatically just a normal payout?
   Answer: No. Evaluate the platform distribution workflow such as Route; payout products have a different purpose.

3. What should you clarify before choosing an integration?
   Answer: Payer, purchase, one-time versus recurring, distribution needs, and operational ownership.

## Challenge and answer

Challenge: Pick a product for a single ₹2,000 invoice requested by email and explain your choice.

Answer: A Payment Link or an invoice may fit better than building Checkout into a custom cart, because the seller needs a shareable request rather than an embedded purchase journey. Confirm which product supports the required billing details and payment methods for the account.

## Key takeaway

Choose the narrowest product that fits the business workflow, then verify current eligibility and API behavior in official documentation.

## References

- [Razorpay product documentation](https://razorpay.com/docs/)
