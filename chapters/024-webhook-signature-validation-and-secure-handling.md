# Chapter 24: Webhook Signature Validation and Secure Handling

## Verify the exact bytes received

Razorpay webhook signatures are validated with HMAC-SHA256 using the configured webhook secret and the raw request body. The signature arrives in the documented request header. Verify it before parsing JSON or performing any business action. Parsing and serializing JSON again may change whitespace or property representation and therefore change the bytes.

Conceptually:

    raw_body = request bytes exactly as received
    expected = HMAC_SHA256(webhook_secret, raw_body)
    compare expected to X-Razorpay-Signature safely

Use a maintained helper where available. Keep the webhook secret separate from the API key secret unless your documented setup explicitly says otherwise. Compare signatures in constant time.

## Framework middleware matters

Many frameworks parse JSON automatically. Configure the webhook route to retain the raw body before middleware transforms it. Do not “fix” a mismatch by signing a newly generated JSON string. Check the configured endpoint secret, mode, header, and body bytes.

After verification, parse the event, validate its shape, deduplicate it, and apply an allowed state transition. A valid signature does not guarantee that the event is new or belongs to an unprocessed business action.

## Exercises and answers

1. Should JSON parsing happen before HMAC verification?
   Answer: No. Verify the original raw body first.

2. Does webhook verification use the Checkout payment signature formula?
   Answer: No. They are distinct signatures with different inputs and secrets.

## Challenge and answer

Challenge: Signature validation fails only in production after a JSON middleware upgrade. What do you inspect?

Answer: Confirm the configured webhook secret; capture and compare the raw body handling before and after middleware; inspect the actual signature header; ensure no parse/reserialize step occurs; use a safe test event and do not disable validation.

## Key takeaway

Preserve and verify the exact raw request body before parsing or changing records.

## References

- [Razorpay webhook signature validation](https://razorpay.com/docs/webhooks/validate-test/)
