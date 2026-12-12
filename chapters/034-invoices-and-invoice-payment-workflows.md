# Chapter 34: Invoices and Invoice Payment Workflows

## Invoice state and payment state are related

An invoice describes a bill; a payment record describes money received. An invoice may be issued, partially paid, paid, overdue, or cancelled according to the product’s supported lifecycle. A payment can be refunded later, so preserve the history instead of rewriting the invoice as if the transaction never happened.

If using a hosted invoice product, confirm current fields, tax behavior, notification rules, and payment methods in the official documentation. For legal tax requirements, use qualified local guidance; this chapter does not determine what an invoice must legally contain.

## Example

A service invoice is ₹4,000. Your system records invoice ID INV-17, due amount ₹4,000, and customer reference C-5. The customer pays through the hosted flow. Your backend verifies the payment and applies it to the invoice. If a partial-payment feature is supported and enabled, keep the remaining balance explicit; do not mark fully paid after an amount smaller than the total.

## Exercises and answers

1. Should an invoice record be deleted after a refund?
   Answer: No. Retain the invoice, payment, and refund relationship for the audit trail.

2. Who should validate tax rules?
   Answer: A qualified accountant or legal/tax professional using current local requirements.

## Challenge and answer

Challenge: An invoice for ₹4,000 receives a verified payment of ₹1,500. What is the remaining balance in a simple partial-payment example?

Answer: ₹2,500, provided the product and invoice configuration support partial payments. Record the payment and outstanding amount separately and confirm current product behavior.

## Key takeaway

Keep invoice, payment, and refund records distinct and verify the product’s current billing capabilities.

## References

- [Razorpay Invoices API](https://razorpay.com/docs/api/invoices/)
