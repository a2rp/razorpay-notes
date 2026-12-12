# Chapter 56: Deployment Patterns and Environment Configuration

## Configure by environment

Development, staging, and production should use separate credentials, callback URLs, webhook secrets, data stores, and alert destinations. Store settings in protected deployment configuration or a secret manager. Keep only variable names and safe defaults in the repository.

A production configuration might require:

    RAZORPAY_KEY_ID
    RAZORPAY_KEY_SECRET
    RAZORPAY_WEBHOOK_SECRET
    APP_ENV
    DATABASE_URL

Validate required values during startup without printing their contents. Fail closed when production secrets are missing; never fall back to test or demo credentials silently.

## Deploy and rotate safely

Use a staged rollout: deploy code compatible with old and new config, add new secret, verify a test/staging flow, switch production configuration, monitor, then retire old credentials according to the official rotation process. Use HTTPS termination correctly and ensure webhook raw-body capture survives proxy and middleware layers.

Keep database migrations backward-compatible and prepare rollback instructions. A code rollback should not reverse already confirmed payments.

## Exercises and answers

1. What happens if staging and production share a webhook secret?
   Answer: The environments are no longer isolated; a misrouted event or leak can affect both. Separate them.

2. Should an app print missing secret values to help debugging?
   Answer: No. Log variable names and environment safely, never secret values.

## Challenge and answer

Challenge: Production deployment succeeds but webhook signatures fail.

Answer: Confirm the production endpoint’s configured webhook secret, raw body bytes through proxy/framework, correct environment, and signature header. Do not disable validation; use a controlled test event and roll back if business processing is unsafe.

## Key takeaway

Environment separation, safe secret injection, and rollback planning are part of payment correctness.

## References

- [Razorpay API keys](https://razorpay.com/docs/payments/dashboard/account-settings/api-keys/)
