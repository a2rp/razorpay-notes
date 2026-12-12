# Chapter 1: Payments and Razorpay Overview

## The idea

A payment gateway connects your checkout to payment methods and financial institutions. Razorpay provides products and APIs that let a business accept and manage payments. Your application still owns important business decisions: what the customer is buying, what amount is due, whether an order may be fulfilled, and how your records are updated.

A simple online purchase has four participants:

1. A customer chooses a product.
2. Your application calculates the amount and creates an internal order.
3. Your server asks Razorpay to create a payment order.
4. Checkout collects a payment method; your server verifies the result before fulfilling the purchase.

Razorpay moves payment information through its payment flow. Your database should remain the source of truth for your own order and fulfilment records.

## Worked example: a notebook costing ₹799

Represent currency carefully. In an API request that expects the smallest currency unit, ₹799 is sent as 79,900 paise. Do not accept the amount from a browser as authoritative: the server should calculate it from trusted product prices and quantities.

A simplified server-side order request looks like this:

    POST /v1/orders
    Authorization: Basic key_id:key_secret
    Content-Type: application/json

    {
      "amount": 79900,
      "currency": "INR",
      "receipt": "order-notebook-1042"
    }

This illustrates the shape of an order request, not a substitute for the current API contract. Keep credentials on the server and check the official API reference for required fields and limits.

## Build a mental model

A product such as Checkout is an interface. An Order is a payment attempt context. A Payment is a specific attempt. A webhook is an asynchronous notification. A refund changes the money returned, while your own order may remain marked paid. These records answer different questions, so do not collapse them into one boolean called paid.

## Exercises and answers

1. Who should calculate the final amount?
   Answer: The trusted server, using validated product and quantity data.

2. What is ₹799 in paise?
   Answer: 79,900 paise.

3. Does a successful-looking browser screen alone prove fulfilment is safe?
   Answer: No. Verify the payment result on the server and update your internal records.

## Challenge and answer

Challenge: Draw the flow for a ₹1,250 purchase and label which steps happen in the browser and which on your server.

Answer: Browser selects item and opens Checkout; server validates cart, computes 125,000 paise, creates the Razorpay Order, and stores its ID; browser completes Checkout; server verifies the returned signature and payment status; server marks the internal order paid and fulfils it. A webhook can later help reconcile asynchronous updates.

## Key takeaway

Treat payment integration as a coordinated workflow, not a button. The server owns amounts, verification, and fulfilment decisions.

## References

- [Razorpay Payment Gateway documentation](https://razorpay.com/docs/payments/)
