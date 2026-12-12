# Chapter 55: Performance, Reliability, and Graceful Failure Handling

## Fast is useful; correct is essential

Checkout should respond quickly, but a fast incorrect “paid” screen is worse than a clear pending state. Keep slow operations off the browser request path where possible. Persist webhook events quickly, acknowledge only after durable acceptance, and process complex tasks in workers.

Use connection and request timeouts. Add bounded retries with backoff for transient problems, and respect endpoint-specific rules. Protect the provider and your own systems from retry storms with rate limits, queues, and circuit breakers where appropriate.

## Graceful states

- Provider unavailable before order creation: explain that checkout could not start; no charge should be assumed.
- Response lost after a write: mark outcome unknown and reconcile.
- Webhook worker behind: show pending until current status is confirmed.
- Email service down after payment: keep the payment confirmed and retry the email separately.

Separate payment state from fulfilment, notification, and analytics state so one downstream outage does not rewrite a valid payment.

## Exercises and answers

1. Should email failure turn a captured payment into failed?
   Answer: No. Notification and payment states are separate.

2. Why limit retries?
   Answer: To avoid duplicate operations and overload during an outage.

## Challenge and answer

Challenge: Your queue is delayed by 10 minutes. What should the customer page show?

Answer: A truthful pending/checking state with a safe refresh path. The backend should reconcile and fulfil once after verification; notify operations about the backlog.

## Key takeaway

Design for partial failure and preserve accurate state while dependent systems recover.

## References

- [Razorpay API documentation](https://razorpay.com/docs/api/)
