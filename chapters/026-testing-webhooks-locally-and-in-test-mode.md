# Chapter 26: Testing Webhooks Locally and in Test Mode

## Test the receiver, not just the checkout

A working payment screen does not prove your webhook endpoint is correct. Test valid signatures, invalid signatures, duplicate event IDs, malformed payloads, slow handlers, and transient database failures. Use Test Mode and non-sensitive sample data.

A local endpoint usually is not reachable by an external provider. Use a secure development tunnel only for test data and a short-lived test secret. Do not expose production credentials or real customer payloads through a public tunnel.

## Test sequence

1. Configure a test webhook endpoint and select the event types required.
2. Trigger a documented test event or a safe test-mode payment.
3. Confirm raw-body signature verification succeeds.
4. Confirm the event is persisted and acknowledged quickly.
5. Deliver it again and prove no duplicate side effect occurs.
6. Simulate a processing failure and confirm retry or recovery works.
7. Inspect redacted logs and remove temporary endpoint access.

Use the official dashboard test-delivery feature when available. Its exact controls can change; consult current docs.

## Exercises and answers

1. Which secret should a local webhook test use?
   Answer: The test webhook secret configured for that endpoint.

2. Why deliberately send the same event twice?
   Answer: To verify deduplication and repeat-safe business effects.

## Challenge and answer

Challenge: Write three automated test cases for a webhook handler.

Answer: Valid signed event updates one payment; invalid signature returns an error and changes no business record; duplicate valid event is acknowledged but creates no second fulfilment action.

## Key takeaway

Test security and failure paths as deliberately as the happy path.

## References

- [Razorpay webhooks validation and testing](https://razorpay.com/docs/webhooks/validate-test/)
