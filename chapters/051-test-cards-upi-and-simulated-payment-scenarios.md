# Chapter 51: Test Cards, UPI, and Simulated Payment Scenarios

## Use provider-approved test values

Test Mode simulates supported payment outcomes without charging real funds. Test card numbers, UPI test instructions, and simulated failures are specific to Razorpay’s current test environment. Use only the official test values and scenario guidance; never invent credentials or try real customer payment details.

A test matrix should cover more than success:
- successful authorization and capture;
- failure or decline;
- customer cancellation;
- browser closed before callback;
- delayed or lost response;
- duplicate webhook;
- invalid signature;
- refund and refund update;
- unsupported or unavailable method.

## Record expected outcomes

For each test, write the initial state, action, expected provider result, expected internal state, and evidence to inspect. For example: create a ₹100 test order, complete the official success scenario, verify the payment ID and status, confirm one fulfilment job, and confirm a duplicate event does not create another.

## Exercises and answers

1. Where should test card details come from?
   Answer: Current official Razorpay testing documentation.

2. What should a duplicate successful webhook do?
   Answer: Update or confirm state once and avoid repeated fulfilment.

## Challenge and answer

Challenge: Test an uncertain network result.

Answer: Simulate a lost client response after the backend creates the order; verify the internal attempt remains pending/unknown; use the documented fetch or webhook flow; ensure retry does not create a duplicate charge or order.

## Key takeaway

Test realistic failures and recovery paths with official test-mode scenarios, never live credentials.

## References

- [Razorpay test mode](https://razorpay.com/docs/payments/payment-gateway/test-card-upi-details/)
