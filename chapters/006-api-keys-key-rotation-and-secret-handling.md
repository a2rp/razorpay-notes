# Chapter 6: API Keys, Rotation, and Secret Handling

## A key pair is a credential

A Razorpay API key ID identifies the key used by an integration; its secret proves that the caller is authorized. The key ID may be used by client-side Checkout where documented. The secret must stay on a trusted server. Anyone who obtains a secret may be able to make authorized API calls within the account’s access.

Store secrets in environment configuration or a secrets manager. Do not put them in frontend JavaScript, a mobile app bundle, a README, chat, logs, screenshots, or Git history. Hiding a secret in minified code does not protect it.

## Example configuration

    # Safe pattern: read credentials from the process environment
    key_id = environment["RAZORPAY_KEY_ID"]
    key_secret = environment["RAZORPAY_KEY_SECRET"]

Do not use a real secret as a code default. In development, fail clearly when a required environment variable is missing rather than silently switching to a live key.

## Rotation plan

If a key may have leaked, treat it as compromised: restrict access, rotate or regenerate it through the supported account workflow, deploy the replacement securely, verify calls, and remove the old credential when safe. Review repository history and logs; deleting a visible line does not invalidate a copied secret. Follow current Dashboard guidance for key lifecycle and avoid assuming that an old key can be recovered.

## Exercises and answers

1. Is the key secret safe in browser code if the page is HTTPS?
   Answer: No. HTTPS protects transport, not secrets shipped to every browser.

2. What is wrong with logging an Authorization header after an API error?
   Answer: It can expose credentials in application logs.

## Challenge and answer

Challenge: Write a credential checklist for a pull request.

Answer: No secret is hard-coded; the client receives only values explicitly intended for it; server credentials come from protected configuration; logs redact authorization data; test and live configurations are separate; rotation steps are documented.

## Key takeaway

Protect the secret as a password for API access. If it leaks, rotate it; do not rely on deleting the text.

## References

- [Razorpay API keys](https://razorpay.com/docs/payments/dashboard/account-settings/api-keys/)
