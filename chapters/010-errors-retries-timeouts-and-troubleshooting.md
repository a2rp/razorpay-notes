# Chapter 10: Errors, Retries, Timeouts, and Troubleshooting

## A timeout is an unknown outcome

If a request times out, you may not know whether the provider processed it. Blindly sending a new operation can create duplicates. First identify what operation was attempted, save its local business ID, and use the endpoint’s documented safe retry or lookup process. Retry rules vary by operation.

Use bounded timeouts and a retry policy with backoff for transient failures. Do not retry every error: malformed requests, invalid credentials, and permission problems need correction rather than repetition. Respect provider guidance and avoid rapid retry loops.

## Debug with a checklist

1. Is the request using the right environment and key pair?
2. Is the URL, method, and payload correct for this endpoint?
3. Are amount units and currency correct?
4. What status code and safe error fields were returned?
5. Could the operation have succeeded despite the lost response?
6. Can the entity be fetched by a known provider ID?

Log a correlation ID and a redacted summary. Never log secrets or sensitive payment details.

## Worked example

Your server asks to create an order but the connection drops before the response arrives. Mark the local attempt as outcome_unknown, not automatically failed. Follow the documented order lookup or reconciliation strategy for your integration. Do not charge the customer again just because your own HTTP call timed out.

## Exercises and answers

1. Should an invalid-credential response be retried repeatedly?
   Answer: No. Fix credentials or mode configuration.

2. What does a timeout tell you about provider processing?
   Answer: It tells you that your client did not receive a timely answer; it does not prove the operation failed.

## Challenge and answer

Challenge: Propose a retry policy for a transient read request.

Answer: Use a short timeout, a small bounded number of retries with exponential backoff and jitter, stop on non-transient errors, and log a redacted correlation ID. For writes, obey the operation’s specific idempotency contract.

## Key takeaway

Handle uncertainty explicitly. A timeout is not the same as a failed business operation.

## References

- [Razorpay API errors](https://razorpay.com/docs/api/errors/)
