# Chapter 52: End-to-End Integration Testing and Checklists

## Test the complete path

Unit tests can check amount calculations and signature helper wrappers. End-to-end tests should also verify the real integration path in Test Mode: internal order, provider order, Checkout, server verification, webhook, status update, and fulfilment. Keep test data isolated and avoid sending real customer notifications.

A practical checklist:

    [ ] Backend calculates amount and currency
    [ ] Provider order is saved against internal order
    [ ] Browser receives no secret
    [ ] Checkout success and failure are handled
    [ ] Server verifies the payment signature
    [ ] Required final payment status is checked
    [ ] Webhook verifies raw body and deduplicates events
    [ ] Refund path and reconciliation are tested
    [ ] Logs redact secrets and personal data

Automate what is stable and keep manual checks for account-specific Dashboard settings.

## Exercises and answers

1. Why do unit tests alone not prove Checkout integration works?
   Answer: They do not exercise real provider communication, configuration, or webhook delivery.

2. Should test events send production emails?
   Answer: No. Keep test side effects isolated.

## Challenge and answer

Challenge: Create an acceptance test for one successful purchase.

Answer: Create a test cart; verify server-calculated amount; create the provider order; complete official test Checkout; submit identifiers; assert server signature/status verification; assert internal state changes once; deliver duplicate webhook; assert fulfilment count remains one.

## Key takeaway

Test the whole lifecycle, including retries and side effects, before production.

## References

- [Razorpay test mode](https://razorpay.com/docs/payments/payment-gateway/test-card-upi-details/)
