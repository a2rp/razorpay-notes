# Chapter 33: Payment Links and Link-Based Collections

## A hosted request to pay

A Payment Link lets a business create a shareable payment request without embedding a full checkout experience in its own application. The business can specify details supported by the current product, share the link through an approved channel, and track its status. Exact expiry, reminders, partial-payment, and notification features depend on current configuration and product rules.

Create links from trusted server or Dashboard workflows. Validate amount, currency, customer details, and business purpose before sharing. Treat the URL as sensitive enough to avoid posting it publicly if it is intended for one customer.

## Example workflow

A tutor requests ₹2,500 for a course. The application creates an internal invoice/order record, creates a Payment Link for that amount, stores the returned provider link ID and URL, and sends it to the intended customer. When paid, a verified event updates the internal record. The link status should be checked through supported APIs or Dashboard, not inferred from a screenshot.

## Exercises and answers

1. Does creating a Payment Link prove it has been paid?
   Answer: No. Payment status must be verified.

2. What should be stored to connect the collection to your system?
   Answer: An internal order/reference plus the provider link ID and verified payment records.

## Challenge and answer

Challenge: A link is paid but the application still shows due.

Answer: Locate the internal reference and provider link ID; inspect the payment records and webhook delivery; verify payment status and amount; reconcile the event; update the invoice state once and notify the customer appropriately.

## Key takeaway

A hosted link simplifies the collection interface but still needs secure references, verification, and reconciliation.

## References

- [Razorpay Payment Links API](https://razorpay.com/docs/api/payment-links/)
