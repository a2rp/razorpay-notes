# Chapter 44: Plugins and E-commerce Platform Integrations

## Plugin or custom integration?

A maintained plugin for a platform such as an e-commerce CMS can reduce custom code. It may handle checkout and order updates, but it still needs correct account configuration, secure credentials, compatible versions, and testing. A custom integration offers more control but adds responsibility for payment verification, webhook processing, upgrades, and support.

Before installing, check the plugin publisher, official compatibility list, release history, required platform version, and security advisories. Install from a trusted source. Avoid editing vendor files directly because upgrades can overwrite changes.

## Test a plugin safely

Use a staging shop and Test Mode. Verify successful payment, failure, cancellation, refund, webhook delivery, order status, email, and duplicate notification behavior. Confirm the plugin does not log secrets and that the public key and secret are entered in the correct settings. Back up configuration and test an upgrade before production.

## Exercises and answers

1. Does a plugin remove the need to maintain the store platform?
   Answer: No. Keep the platform and plugin patched.

2. Where should real secret keys be entered?
   Answer: In the protected plugin/server configuration, never in a public theme file.

## Challenge and answer

Challenge: A plugin says the order is paid but Razorpay Dashboard says the attempt failed.

Answer: Pause fulfilment; check the environment, payment ID, order mapping, webhook verification, and plugin logs with secrets redacted; fetch current provider status; escalate through official support if records conflict; document the resolution.

## Key takeaway

Plugins reduce implementation effort but require careful verification, updates, and operations.

## References

- [Razorpay integrations](https://razorpay.com/docs/payments/payment-gateway/ecommerce-plugins/)
