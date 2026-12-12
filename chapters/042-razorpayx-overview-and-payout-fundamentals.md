# Chapter 42: RazorpayX Overview and Payout Fundamentals

## A payout is a different business action

RazorpayX provides business banking and payout workflows for sending funds to beneficiaries, subject to account access and product rules. A payout is not a Checkout payment, a refund, or a Razorpay Route transfer. Choose the correct product before designing the API flow.

A payout workflow typically includes a business purpose, beneficiary or contact, fund account, amount, mode, approval or control checks, provider payout ID, status updates, and reconciliation. Exact entities and required fields vary by endpoint and setup.

## Example control flow

A finance system requests a ₹5,000 vendor payout. The backend authenticates the employee, checks the vendor record and amount limit, validates the selected fund account, creates a payout using the current API contract, and stores the returned ID. The payout status may be pending, processed, or failed according to documented states; do not mark the bill paid based only on request acceptance.

## Safety controls

Use least-privilege credentials, approval limits, maker-checker controls where configured, beneficiary verification, and audit records. Validate current access and compliance requirements before enabling production payouts.

## Exercises and answers

1. Is a payout the same as refunding a customer payment?
   Answer: No. A refund is linked to a captured payment; a payout sends funds through a separate workflow.

2. When should an internal bill be marked settled?
   Answer: After the relevant payout status is verified according to the business rules.

## Challenge and answer

Challenge: Design a review rule for a payout above ₹1,00,000.

Answer: Enforce a server-side threshold, require an additional authorized reviewer, validate beneficiary and purpose, record both approvers and the payout ID, and reconcile final status. Adjust the threshold to the organization’s actual policy.

## Key takeaway

Payouts are controlled disbursements. Separate them from customer collections and refunds.

## References

- [RazorpayX Payouts](https://razorpay.com/docs/x/payouts/)
