# Chapter 29: Settlements, Settlement Lifecycle, and Reports

## Payment is not settlement

A captured payment and a settlement to the merchant are different stages. Settlement records help explain when funds are transferred and which transactions, fees, adjustments, or refunds are included. Timing, deductions, holidays, and report fields depend on the account and current provider arrangements. Do not promise a fixed arrival time based on a generic tutorial.

Use Dashboard settlement details and the documented settlement APIs or reports. Store settlement IDs and references so finance can trace a payment to a batch. Keep the gross payment amount separate from fees, taxes, refunds, and net settlement.

## Example accounting view

    Captured payments:       ₹10,000
    Fees and applicable tax:   ₹250
    Refund adjustments:        ₹500
    Net settlement example:  ₹9,250

This arithmetic is illustrative only; actual settlement calculation and timing come from the account’s statement and contract. Never estimate a customer’s refundable amount from net settlement alone.

## Exercises and answers

1. Is the captured payment amount always equal to the bank deposit?
   Answer: No. Fees, adjustments, refunds, and settlement grouping may affect net payout.

2. Where should finance verify an actual settlement?
   Answer: In the merchant’s current Dashboard reports and official settlement records.

## Challenge and answer

Challenge: Reconcile one payment to a settlement.

Answer: Match the payment ID and amount in the payment record; identify its settlement ID; compare gross amount, fee/tax and any adjustments; record the net figure from the official settlement report; flag unmatched or duplicated rows for review.

## Key takeaway

Use authoritative settlement records and keep gross, adjustment, and net values distinct.

## References

- [Razorpay settlements](https://razorpay.com/docs/payments/settlements/)
