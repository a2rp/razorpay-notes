# Chapter 49: Privacy, Data Retention, and Operational Controls

## Collect only what the workflow needs

Payment systems can generate customer names, emails, phone numbers, billing details, and transaction histories. Decide which fields are needed for fulfilment, support, accounting, and legal obligations. Avoid copying full webhook payloads or reports into places with broad access when a smaller set of fields is enough.

Set retention rules for logs, event payloads, exported reports, and test data. Restrict downloads, encrypt storage where appropriate, and delete or anonymize data when allowed by policy and law. Requirements vary by jurisdiction and business; consult qualified privacy and compliance professionals.

## Example privacy review

For an order, your service may need an internal customer ID, contact channel for receipt, provider payment ID, amount, currency, and status. It generally does not need a customer’s payment PIN or raw card credentials. A support dashboard should show only the details needed by the agent’s role.

## Exercises and answers

1. Why avoid retaining every webhook payload forever?
   Answer: It increases exposure, storage, and access risk without necessarily helping the business.

2. Who decides legal retention periods?
   Answer: The organization with qualified legal/privacy guidance, following applicable requirements.

## Challenge and answer

Challenge: Review a debug log that stores complete request and response bodies.

Answer: Identify secrets and personal fields; redact or remove them; log safe IDs and error codes instead; define access and retention; investigate whether sensitive data has already been exposed; rotate any leaked credentials.

## Key takeaway

Minimize personal data, define retention, and limit access to operational records.

## References

- [Razorpay privacy policy](https://razorpay.com/privacy/)
