# Chapter 50: Access Control, Audit Trails, and Team Practices

## Make sensitive actions traceable

Creating a refund, changing a webhook, rotating a key, or approving a payout should be attributable to a person or service. Use unique accounts, strong authentication, least privilege, and separate roles where available. Avoid shared Dashboard logins because they make investigations difficult.

For each sensitive action, record who or which service acted, when, which internal/provider record was affected, what decision was made, and the result. Do not store secrets or excessive personal details in the audit log. Keep audit records tamper-resistant and restrict modification access.

## Example review

If an employee issues a ₹5,000 refund, the system records staff user ID, payment and refund IDs, amount, reason code, approval reference, timestamp, and final status. A second reviewer may be required above an internal threshold. Thresholds are organization policy, not universal Razorpay rules.

## Exercises and answers

1. Why use individual accounts instead of one shared account?
   Answer: It supports accountability, access removal, and reliable incident investigation.

2. What is unsafe to include in an audit record?
   Answer: API secrets, CVV, PINs, and unnecessary raw customer credentials.

## Challenge and answer

Challenge: Create an access matrix for developer, finance, and support roles.

Answer: Developers need test configuration and logs; finance needs settlement/refund reports; support needs limited transaction lookup. Reserve key management, production approvals, and account administration for explicitly authorized roles. Adjust according to the account’s available controls.

## Key takeaway

Use least privilege and auditable individual actions for money-related workflows.

## References

- [Razorpay security checklist](https://security.razorpay.com/security/checklist/)
