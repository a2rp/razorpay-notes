# Chapter 43: Payout APIs, Approvals, and Payout Webhooks

## Make payout requests repeat-safe

Payout creation is a high-impact write. Validate beneficiary, fund account, amount, currency, purpose, permissions, balance, and approval policy before calling the endpoint. Razorpay documents payout-specific idempotency for supported payout APIs; the current API contract defines its required header, key format, and retry rules. Never reuse an idempotency rule from a refund or Route transfer.

Persist a unique internal payout intent before sending it. If the response is lost, retry or query according to the documented payout procedure using the same intent identity and payload. Do not create a second payout because the first response timed out.

## Webhooks and approvals

Subscribe to relevant payout events supported by the account. Verify webhook signatures, store event IDs, and make status transitions idempotent. Approval workflows may differ by account configuration; keep the requester and approver audit trail.

A successful API response can mean the request was accepted, not necessarily that funds reached the beneficiary. Use the final documented payout status and reconciliation records.

## Exercises and answers

1. What should a retry do after an uncertain payout response?
   Answer: Follow the payout contract with the same stored idempotency identity and request; first determine whether the original operation exists.

2. Are payout webhook events trusted before signature validation?
   Answer: No.

## Challenge and answer

Challenge: A payout remains pending and a second request is raised by the user.

Answer: Find the original internal payout intent and provider ID; inspect current status; prevent a duplicate request; explain pending state; resume only according to documented retry and approval rules.

## Key takeaway

Treat every payout as a uniquely tracked, authorized, auditable operation.

## References

- [RazorpayX Payout API](https://razorpay.com/docs/api/x/payouts/)
