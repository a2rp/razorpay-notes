# Chapter 58: Build Subscriptions and Webhook Processing — Guided Project

## Goal

Create a learning-service membership with a recurring plan and a resilient webhook receiver. Use only current product capabilities enabled for your account. The project uses Test Mode and fictional users.

## Data model

    Member: internal customer ID and status
    Subscription: internal ID, provider ID, plan, consent state, provider status
    ChargeAttempt: provider payment ID, amount, currency, period, status
    WebhookEvent: event ID, type, received time, processing state

## Build sequence

1. Configure a test plan and subscription using the official current flow.
2. Show price, frequency, terms, and consent step before activation.
3. Save the returned subscription ID.
4. Configure webhook endpoint and preserve the raw body.
5. Verify the webhook signature before parsing.
6. Store the unique event ID and enqueue processing.
7. Update subscription or charge state using allowed transitions.
8. Make duplicate events safe and reconcile unresolved states with documented fetch APIs.
9. Add pause/cancel handling and a customer support view.

Do not infer a successful recurring charge solely from the subscription being active; inspect the relevant payment attempt.

## Exercises and answers

1. Which record tells whether a particular billing cycle was paid?
   Answer: The linked charge/payment attempt with verified status.

2. What prevents a duplicate webhook from granting a second membership period?
   Answer: Unique event storage and an idempotent period/entitlement update.

## Challenge and answer

Challenge: A valid event says a charge failed, but a later fetch shows captured.

Answer: Preserve the event for audit, fetch current provider state, apply a permitted transition based on current authoritative data, and ensure the member receives only one entitlement update. Check event timing and reconcile.

## Key takeaway

Recurring state and individual payment state must both be modeled, verified, and reconciled.

## References

- [Razorpay Subscriptions](https://razorpay.com/docs/payments/subscriptions/)
