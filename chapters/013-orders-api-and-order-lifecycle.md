# Chapter 13: Orders API and Order Lifecycle

## What an Order does

In a Checkout flow, a server-created Razorpay Order connects the amount your application expects with the payment attempt. Your own application should also have an internal order record. Store the relationship between the two IDs. Never let the browser choose an arbitrary amount and create the authoritative provider order itself.

A simplified request for ₹999:

    POST /v1/orders
    {
      "amount": 99900,
      "currency": "INR",
      "receipt": "shop-order-2048"
    }

The amount is in minor units for this INR example. Check the current API reference for required fields, amount constraints, notes, and receipt rules.

## A reliable sequence

1. Validate the cart and compute the total on the backend.
2. Save an internal order in a pending state.
3. Create a Razorpay Order using the computed amount and currency.
4. Save the returned provider order ID against the internal order.
5. Send only the needed checkout data to the client.
6. Verify the completed payment on the server before fulfilment.

If the create request times out, do not assume no order was created. Follow the endpoint’s documented lookup or recovery process and retain enough local context to investigate.

## Exercises and answers

1. Who determines the authoritative amount?
   Answer: The backend, from trusted catalog and order data.

2. Why store both internal and provider order IDs?
   Answer: The internal ID represents the business purchase; the provider ID links it to Razorpay’s payment flow.

## Challenge and answer

Challenge: What should happen if the customer changes cart quantity after a Razorpay Order was created?

Answer: Recalculate and validate the cart. Do not silently reuse an order with a stale amount. Create or update the payment flow according to the current API contract, and retain a clear internal order/attempt relationship.

## Key takeaway

Create payment orders server-side, persist the IDs, and verify the resulting payment before fulfilling.

## References

- [Razorpay Orders API](https://razorpay.com/docs/api/orders/)
