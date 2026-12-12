# Chapter 41: Linked Accounts, Transfers, and Settlements for Platforms

## A platform must map each participant

A platform integration may connect a platform account with linked accounts belonging to sellers or service providers. A transfer directs a portion of an eligible payment through a supported Route workflow. Linked-account onboarding, capabilities, settlement timing, and required fields depend on the product and account approval.

Your database should map internal seller IDs to verified provider account references. Do not accept a destination account ID directly from the browser. Validate that the seller is active and belongs to the order before creating any transfer.

## Example allocation

A ₹3,000 booking might allocate ₹2,700 to a service provider and ₹300 as a platform fee, if the product contract and business terms permit. Record the captured payment ID, transfer IDs, each allocation, status, and any reversal. The allocations must reconcile to the amount and rules documented for the selected Route operation.

## Operational questions

Who handles seller onboarding? Who owns a refund? What happens if a transfer fails or is reversed? Which party handles a dispute? Answer these before launch and confirm legal/accounting terms with qualified professionals.

## Exercises and answers

1. Why store internal seller ID separately from provider linked-account ID?
   Answer: Internal identity belongs to your platform; the provider ID is an external reference that can change or require lifecycle tracking.

2. Can Route transfer behavior be inferred from payout APIs?
   Answer: No. Follow the Route endpoint and current contract.

## Challenge and answer

Challenge: A seller account is suspended after an order payment succeeds. What should happen?

Answer: Pause or route the transfer according to current Route rules and your approved business policy; do not substitute another account automatically; record the event; notify authorized operations staff; reconcile the payment and any pending transfer.

## Key takeaway

Validate linked accounts on the backend and preserve the full payment-to-transfer audit trail.

## References

- [Razorpay Route transfers](https://razorpay.com/docs/route/transfers/)
