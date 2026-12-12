# Chapter 9: Responses, Pagination, and Data Formats

## Read the response as structured data

API responses are typically JSON. A response may include an entity ID, amount, currency, status, timestamps, and related fields. Treat the documented schema as authoritative: optional fields can be absent, new fields can appear, and an entity can change over time. Parse only what your application needs and tolerate unknown fields.

For example, your application might keep:

    provider_order_id
    provider_payment_id
    amount_minor
    currency
    provider_status
    last_checked_at

Store amounts as integer minor units where the API uses them. Keep the currency alongside the amount. Avoid converting money to binary floating-point and later guessing how to round it.

## Lists and pagination

A list endpoint may return one page at a time. If you need a full report, follow the endpoint’s pagination mechanism and stop when there are no more results. Do not assume the first response contains every record. Use a bounded date range and persist a checkpoint so a failed sync can resume.

## Example: safe parsing

    if response contains "items":
        for each item:
            save its documented id and status
    else:
        record a safe diagnostic and handle the unexpected shape

Do not crash a whole webhook worker because an optional display field was missing.

## Exercises and answers

1. Why keep currency next to the integer amount?
   Answer: The same numeric amount can represent different currencies and minor-unit rules.

2. Is an API list response necessarily complete?
   Answer: No. It may be paginated.

## Challenge and answer

Challenge: Design a daily sync that can recover if it stops halfway through a page range.

Answer: Query a bounded time window, follow documented pagination, upsert records by stable provider ID, and store the last completed cursor or checkpoint only after records are saved. Make repeated runs safe.

## Key takeaway

Parse defensively, respect the documented schema, and design list processing for pagination and recovery.

## References

- [Razorpay API documentation](https://razorpay.com/docs/api/)
