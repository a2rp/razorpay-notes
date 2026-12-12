# Chapter 23: Webhook Setup, Event Selection, and Endpoint Design

## Subscribe only to useful events

A webhook subscription tells Razorpay which event types should be delivered to your endpoint. Start by listing the business transitions your system needs: payment confirmed, refund updated, settlement information, subscription state, or other product events. Subscribe only to the events you can process and monitor. Exact event names depend on product and current docs.

Use separate endpoints or clearly separated configuration for Test Mode and Live Mode. Configure HTTPS, a stable path, a secret stored securely, and an owner who receives operational alerts. Do not use a public request-bin service for production secrets or real customer payloads.

## Build a receiver contract

Your endpoint should accept POST, preserve the raw bytes, validate the signature, store the event ID and payload safely, then enqueue processing. Return a success response only after the event is durably accepted. Business processing can happen asynchronously. Keep the handler fast and protect it from unbounded payloads or traffic.

## Exercises and answers

1. Why not subscribe to every available event?
   Answer: Unneeded events add noise, processing load, and more chances for mistakes.

2. What protocol should a production webhook URL use?
   Answer: HTTPS.

## Challenge and answer

Challenge: Your app needs to update captured payments and refunds. Define a minimal event subscription plan.

Answer: Subscribe to the documented payment and refund events needed by the integration, record the chosen event names and owner, configure a test endpoint first, validate signatures, and confirm current event payloads in official docs before enabling live delivery.

## Key takeaway

A webhook subscription is an operational integration: define the event contract, endpoint owner, security, and monitoring.


## References

- [Razorpay webhook setup](https://razorpay.com/docs/webhooks/)
