# Chapter 7: REST API Basics and Request Structure

## What an API request contains

An HTTP request has a method, URL, headers, and sometimes a body. A GET commonly reads data; a POST commonly creates or changes data. Razorpay exposes REST APIs, but each endpoint defines its own exact method, fields, limits, and response. Always consult that endpoint’s current reference.

A simplified order request illustrates the pieces:

    POST https://api.razorpay.com/v1/orders
    Authorization: Basic <credentials>
    Content-Type: application/json

    {
      "amount": 125000,
      "currency": "INR",
      "receipt": "cart-204"
    }

Here ₹1,250 is represented as 125,000 paise. The server should calculate the amount from trusted prices. The request uses a placeholder for authentication; never paste a real secret into a tutorial or terminal history.

## Build requests safely

Validate data before calling the provider. Use an HTTP client that supports TLS, timeouts, and structured errors. Set a timeout so a slow network does not leave a worker blocked forever. Preserve the provider’s response ID and status in your database, but do not treat a response alone as proof that your internal order is ready to fulfil.

When debugging, record request correlation IDs and safe metadata. Redact secrets, full card data, and unnecessary personal details.

## Exercises and answers

1. Which component should send an authenticated server API request?
   Answer: Your backend, using credentials stored securely.

2. What does Content-Type describe?
   Answer: The format of the request body, such as JSON.

## Challenge and answer

Challenge: Your cart has two items at ₹400 each and shipping of ₹50. Compute the amount in paise for an INR request.

Answer: ₹850 equals 85,000 paise. The server should compute this total and validate the quantities before creating the provider order.

## Key takeaway

Understand method, URL, headers, body, timeout, and response. Endpoint-specific documentation is the contract.

## References

- [Razorpay API documentation](https://razorpay.com/docs/api/)
