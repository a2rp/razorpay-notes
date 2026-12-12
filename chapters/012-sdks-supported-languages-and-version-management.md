# Chapter 12: SDKs, Languages, and Version Management

## SDK or direct HTTP?

An SDK wraps API calls in language-specific methods. It can simplify authentication, request construction, and signature helpers. Direct HTTP gives you control but requires careful handling of headers, encoding, timeouts, and errors. Either way, the API reference defines the behavior.

Before adopting an SDK, check that it is published by Razorpay or another trusted source, supports your runtime, is maintained, and exposes the endpoints you need. Read its changelog before upgrades. Do not assume an SDK automatically verifies every business rule.

## Example workflow

For a Node.js service, a typical process is:

    1. Install the official package using the package manager.
    2. Pin an approved version in the lockfile.
    3. Read the key ID and secret from protected configuration.
    4. Initialize one client in server code.
    5. Add integration tests for the exact endpoint and error cases.
    6. Upgrade deliberately and rerun those tests.

The package name and method signatures can change. Use the official installation guide for the current release rather than copying a version from an old blog post.

## Version hygiene

Keep dependencies patched. Review release notes, test in a non-production environment, and deploy behind a rollback plan. Avoid mixing examples from different SDK versions: method names and supported parameters may differ.

## Exercises and answers

1. Does using an SDK remove the need to verify a payment?
   Answer: No. The application must still follow the integration’s verification and fulfilment steps.

2. Why keep a lockfile?
   Answer: It records resolved dependency versions so environments install a reproducible set.

## Challenge and answer

Challenge: Plan a safe SDK upgrade.

Answer: Review the official changelog; update the version and lockfile; run unit and test-mode integration cases; check auth, order creation, signature validation, and webhooks; deploy to staging; monitor; then roll out with rollback instructions.

## Key takeaway

Choose a maintained SDK, pin dependencies, and validate its behavior against current API documentation.

## References

- [Razorpay SDKs](https://razorpay.com/docs/payments/server-integration/)
