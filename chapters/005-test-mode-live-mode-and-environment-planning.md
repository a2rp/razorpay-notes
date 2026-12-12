# Chapter 5: Test Mode, Live Mode, and Environment Planning

## Keep test and real money separate

Test Mode is for learning and integration checks. Live Mode processes real customer activity. Treat them like separate systems: their keys, configuration, webhook endpoints, data, and operational consequences differ. Never test a new flow by improvising with a live customer transaction.

Keep environment values outside source code. A local development configuration might contain placeholders such as:

    RAZORPAY_KEY_ID=rzp_test_example
    RAZORPAY_KEY_SECRET=stored-in-local-secret-manager
    RAZORPAY_ENV=test

The strings above are examples, not working credentials. Put real secrets in a secret manager or protected deployment settings. Never commit them.

## A safe promotion path

1. Build the flow with test credentials.
2. Test success, failure, cancellation, delayed responses, and webhook delivery.
3. Review amounts and currency conversions.
4. Confirm the server verifies the payment and fulfils only once.
5. Obtain the production keys through the account’s supported Dashboard process.
6. Deploy production configuration separately and make a small monitored verification.

Use separate settings for development, staging, and production. Configuration should make it hard to accidentally send a test key to a live frontend or a live secret to logs.

## Exercises and answers

1. A staging server loads a live secret from a shared environment file. What should change?
   Answer: Separate environment-specific secrets, restrict access, and rotate the exposed key if it was shared insecurely.

2. Where do real charges happen?
   Answer: In Live Mode.

## Challenge and answer

Challenge: Define a release gate before switching an integration to production.

Answer: Require passing test-mode cases, signature verification, webhook validation, duplicate-event handling, secret scanning, monitoring, rollback steps, and approval from the business owner. Verify current Razorpay activation and production requirements in official documentation.

## Key takeaway

Test thoroughly with test credentials and promote configuration deliberately. Never copy secrets between environments casually.

## References

- [Razorpay test and live modes](https://razorpay.com/docs/payments/dashboard/account-settings/api-keys/)
