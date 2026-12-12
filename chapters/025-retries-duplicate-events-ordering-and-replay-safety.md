# Chapter 25: Retries, Duplicate Events, Ordering, and Replay Safety

## Design as if delivery can repeat

Webhook delivery may be retried when a receiver is unavailable or fails to acknowledge. Your business code must expect duplicates and events that arrive later than related events. A payment event should not trigger a second shipment simply because it was delivered twice.

Persist the provider’s event identifier with a unique constraint. In one transaction, record receipt and enqueue work. A worker should be safe to run again. If events arrive out of order, do not blindly overwrite a newer state with an older snapshot; check a valid transition or fetch current entity status through the API.

## Example

The receiver stores event E-81 and queues an update. Before the worker finishes, E-81 is delivered again. The unique event record detects the duplicate. Return a successful acknowledgement after safe acceptance, and let only one work item fulfil the order. Keep a dead-letter or retry path for processing failures.

Razorpay’s delivery retry schedule and replay features are product-specific and may change. Check current webhook documentation for timing and dashboard recovery options.

## Exercises and answers

1. What is a practical deduplication key?
   Answer: The provider’s unique webhook event ID, stored with a uniqueness constraint.

2. Should an old payment.failed event overwrite a later captured state automatically?
   Answer: No. Apply valid state transitions or reconcile current status.

## Challenge and answer

Challenge: A worker crashes after recording paid but before sending a confirmation email.

Answer: Use a transactional outbox or durable job record so the email can be retried without repeating fulfilment. Give the email job its own idempotency key and reconcile the payment state.

## Key takeaway

At-least-once delivery means duplicate-safe processing, durable jobs, and state-aware updates.

## References

- [Razorpay webhook validation and duplicate events](https://razorpay.com/docs/webhooks/validate-test/)
