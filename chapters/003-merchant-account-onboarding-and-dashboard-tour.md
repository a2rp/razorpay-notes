# Chapter 3: Merchant Account Onboarding and Dashboard Tour

## Why account setup matters

A merchant account connects your business identity, enabled products, payment methods, team access, and operational settings. The Dashboard is where authorized team members manage these settings and inspect transactions. Exact onboarding steps and eligibility depend on the business, product, location, and current Razorpay requirements; treat the Dashboard and official help pages as the source for your account.

Before integrating, make sure you can identify:
- which account and business profile you are using;
- whether you are in Test Mode or Live Mode;
- where API keys and webhook settings are managed;
- where payment, refund, and settlement records appear;
- who on your team is allowed to change settings.

## Safe orientation exercise

In a development account, locate the environment selector, API key area, webhook settings, and transaction list. Do not copy a live secret into a notebook or screenshot. Give each team member only the access needed for their work, enable strong account protection such as two-factor authentication, and remove access when a team member no longer needs it.

Create an operational map:

    Developer: test integrations and inspect logs
    Finance: review settlement and reconciliation reports
    Account owner: manage account access and business settings

This is an example of role separation, not a recommendation for exact Dashboard role names.

## Example incident

A developer says, “Checkout stopped working after I changed the key.” First record whether the failure is in Test Mode or Live Mode. Then check which key pair the server uses, whether the matching public key ID is passed to Checkout, and whether the key belongs to the intended account. Never paste a secret into a ticket. Rotate a compromised secret through the supported Dashboard process and deploy the replacement securely.

## Exercises and answers

1. Where should a team confirm which environment they are viewing?
   Answer: In the Dashboard’s environment or mode indicator, and in their application configuration.

2. Should every developer receive account-owner access?
   Answer: No. Grant the minimum access needed for each role.

3. What should you do if a secret appears in a public repository?
   Answer: Treat it as compromised, rotate it using the official process, remove it from active code, and review access and logs.

## Challenge and answer

Challenge: Write a five-step pre-integration checklist.

Answer: Confirm the business account and product access; identify test mode; assign least-privilege team access; locate key and webhook settings without exposing secrets; document where payments, refunds, and settlements will be reviewed.

## Key takeaway

Good onboarding includes both technical access and operational responsibility. Account availability and requirements can vary, so verify them in official Razorpay resources.

## References

- [Razorpay Dashboard](https://razorpay.com/docs/)
