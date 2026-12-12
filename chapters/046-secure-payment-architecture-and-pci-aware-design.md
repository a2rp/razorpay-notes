# Chapter 46: Secure Payment Architecture and PCI-Aware Design

## Reduce the sensitive-data boundary

A safer architecture sends the customer through provider-hosted or supported payment components so your application does not handle raw card data. The less sensitive payment data your systems touch, the smaller the security and compliance burden. Using a hosted component does not automatically determine your compliance obligations; confirm the applicable scope with qualified security/compliance professionals.

A typical boundary is:

    Browser or app -> provider Checkout for payment entry
    Your server -> authenticated APIs and signature verification
    Webhook endpoint -> signature-validated event processing
    Database -> internal order IDs and minimal permitted metadata

Use TLS, restrict server access, rotate secrets, patch dependencies, and avoid storing sensitive authentication data.

## Threat-model example

An attacker edits the amount in browser devtools. The backend must ignore that amount and recalculate from trusted catalog data. An attacker replays a webhook. The receiver must validate the signature and deduplicate the event. A developer publishes a secret. The team must rotate it and inspect exposure.

## Exercises and answers

1. What does data minimization accomplish?
   Answer: It reduces the amount of sensitive data and access paths your systems must protect.

2. Does hosted Checkout eliminate every security obligation?
   Answer: No. Your application still handles accounts, orders, keys, webhooks, and business data.

## Challenge and answer

Challenge: List three assets and a control for each.

Answer: API secret—secret manager and rotation; order amount—server-side calculation and database audit; webhook endpoint—HTTPS, raw-body HMAC validation, event deduplication.

## Key takeaway

Design to minimize sensitive data and verify every trust boundary.

## References

- [Razorpay security checklist](https://security.razorpay.com/security/checklist/)
