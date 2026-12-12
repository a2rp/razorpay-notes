# Chapter 48: HTTPS, Input Validation, and Common Integration Risks

## Protect transport and validate meaning

Use HTTPS for customer pages, API calls, and webhook endpoints. TLS protects traffic in transit, but it does not validate the business meaning of a request. Your backend must still check the user, order, amount, currency, state, and permitted action.

Validate types and boundaries: quantity must be a positive integer; currency must be supported; amounts must be computed from trusted prices; IDs must refer to records the caller may access. Use parameterized database queries and framework protections against cross-site scripting and request forgery where applicable.

## Common risky patterns

- Trusting a total submitted by the browser.
- Marking an order paid from a redirect parameter.
- Disabling signature validation to “fix” a webhook.
- Retrying a money-moving request with a new identity after a timeout.
- Logging Authorization headers.
- Exposing a secret in frontend or mobile code.

Use a test environment and security review to catch these before launch.

## Exercises and answers

1. Does HTTPS make a client-supplied amount trustworthy?
   Answer: No. Recalculate it on the server.

2. Should invalid webhook signatures be accepted if the payload looks correct?
   Answer: No. Reject and log a redacted security event.

## Challenge and answer

Challenge: A browser can submit an amount of zero or a negative value. What controls do you add?

Answer: Validate product and quantity types, enforce positive allowed quantities, compute the total from server-side prices, check currency and business limits, and reject invalid orders before calling Razorpay.

## Key takeaway

HTTPS protects the channel; server validation and authorization protect the transaction logic.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
