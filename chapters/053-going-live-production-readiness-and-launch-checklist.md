# Chapter 53: Going Live: Production Readiness and Launch Checklist

## Do not treat the key switch as the launch

A production launch changes a real-money system. Confirm business activation and current Razorpay requirements in the Dashboard and official docs. Review both the customer journey and operations that will support it.

## Launch checklist

- Test-mode success, failure, cancellation, timeout, refund, and webhook cases pass.
- Server computes amount and currency from trusted data.
- Checkout signature and webhook signature are verified separately.
- Secrets are server-side, environment-specific, and absent from source and logs.
- Duplicate events and retries do not create duplicate fulfilment or payouts.
- Refund, settlement, support, and reconciliation owners are assigned.
- Monitoring, alert routing, rollback, and incident contacts are ready.
- Terms, refund policy, support details, and customer messages are clear.
- Production keys and webhook settings are independently reviewed.

Deploy the server configuration and public Checkout configuration together. Start with a small monitored release and compare your internal records against provider records. Keep a rollback plan that does not erase valid transactions.

## Exercises and answers

1. What must never be present in frontend production code?
   Answer: The API key secret or webhook secret.

2. Why keep reconciliation ready before launch?
   Answer: It helps detect missed events and differences between provider and internal records.

## Challenge and answer

Challenge: A release passes test mode but has no webhook alert owner. Is it ready?

Answer: No. Assign an owner and alert path, test it, then launch only when failures will be noticed and handled.

## Key takeaway

Production readiness includes people, monitoring, recovery, and support—not only code.

## References

- [Razorpay security checklist](https://security.razorpay.com/security/checklist/)
