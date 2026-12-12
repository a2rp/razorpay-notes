# Chapter 35: Subscriptions, Plans, and Recurring Payments

## Recurring billing has its own lifecycle

A subscription is more than repeating a payment request. It can have a plan, customer, start time, billing cycles, authorization or mandate steps, charge attempts, pauses, cancellations, and lifecycle events. Product support and allowed payment methods vary, and recurring-payment rules can change. Check current Razorpay documentation and applicable requirements before designing a live billing promise.

Represent subscription state separately from payment state. A subscription can be active while a particular charge is pending or failed. A successful initial authorization does not necessarily mean every future charge will succeed.

## Example

A learning service offers ₹600 per month. The backend creates a subscription using the supported plan, shows the customer the terms and consent step, then waits for provider events. Each recurring charge is linked to the subscription and a billing period. If a charge fails, the application follows its retry and customer-notification rules without creating a second subscription.

## Exercises and answers

1. Is subscription state identical to latest payment state?
   Answer: No. They are related records with distinct lifecycles.

2. What must be clear to the customer?
   Answer: Price, billing frequency, relevant terms, and how to manage or cancel the subscription under current rules.

## Challenge and answer

Challenge: Design a monthly membership record.

Answer: Store internal subscription ID, provider subscription ID, customer reference, plan and amount, currency, billing period, provider status, consent/authorization result, next due information when available, and linked payment attempts. Update it from verified events or fetches.

## Key takeaway

Recurring billing requires clear customer terms, lifecycle tracking, and event-driven handling of each charge.

## References

- [Razorpay Subscriptions](https://razorpay.com/docs/payments/subscriptions/)
