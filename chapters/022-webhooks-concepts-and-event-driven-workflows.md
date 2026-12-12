# Chapter 22: Webhooks: Concepts and Event-Driven Workflows

## A webhook is an asynchronous message

A webhook is an HTTP notification sent from Razorpay to your server when a subscribed event occurs. It helps your system learn about updates even if the customer closed Checkout or the browser never returned. It is different from a browser callback: a webhook is server-to-server and can arrive later or more than once.

Use webhooks to update payment, refund, settlement, subscription, or other records that your integration supports. The payload represents an event snapshot; your system should verify its signature, identify the event, and safely update local state.

## Design a receiver

A webhook endpoint should:
1. accept HTTPS POST requests;
2. retain the raw request body for signature verification;
3. validate the signature using the configured webhook secret;
4. record the event identity and processing status;
5. respond promptly after safely accepting the work;
6. process business effects in a durable, idempotent worker.

Never trust a webhook solely because it reached a URL that is hard to guess. Verify it.

## Example

If payment confirmation is delayed, the webhook can update an order to verified-paid. If a browser handler already updated it, the duplicate event should not send a second shipment. Webhook and Checkout signature validation are separate checks with different messages and secrets.

## Exercises and answers

1. Is a webhook a replacement for the Checkout browser handler?
   Answer: No; they serve different purposes and should coordinate through server state.

2. Why can events be processed asynchronously?
   Answer: It keeps the HTTP receiver fast and allows durable retries for business work.

## Challenge and answer

Challenge: Describe what your server does when the same valid event arrives twice.

Answer: Validate each delivery, detect the stored event identity, acknowledge the repeat, and avoid repeating the business side effect. Reconcile current provider status if event ordering leaves uncertainty.

## Key takeaway

Webhooks are valuable asynchronous signals, but require signature validation, deduplication, and resilient processing.

## References

- [Razorpay webhooks](https://razorpay.com/docs/webhooks/)
