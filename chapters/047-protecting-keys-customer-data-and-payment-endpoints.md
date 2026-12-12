# Chapter 47: Protecting Keys, Customer Data, and Payment Endpoints

## Protect each trust boundary

Payment integrations have several sensitive assets: API secrets, webhook secrets, customer contact details, order values, and endpoints that create refunds or payouts. Give each asset a clear owner and minimum access. Keep secrets in a managed secret store and retrieve them only in backend processes that need them.

A payment endpoint should authenticate the user, check that the internal order belongs to that user, validate the order state, and calculate the amount on the server. An endpoint that accepts any submitted provider order ID and marks it paid is unsafe.

## Example access check

    user = require_signed_in_user()
    order = database.find_order(request.order_id)
    if order.customer_id != user.id:
        return forbidden
    return create_checkout_for_server_calculated_amount(order)

This is pseudocode; use the authorization patterns of your framework.

Redact secrets and unnecessary personal data in application logs. Restrict who can export reports. Rotate credentials promptly if they are exposed.

## Exercises and answers

1. Should a signed-in user be able to create Checkout for another customer’s order by changing an ID?
   Answer: No. The backend must authorize ownership and state.

2. What should be done with exposed API credentials?
   Answer: Treat them as compromised, rotate through the supported process, and review history/logs.

## Challenge and answer

Challenge: Review a refund endpoint for authorization gaps.

Answer: Require an authenticated staff/service role; load the payment from server records; confirm refundable status and balance; check approval limits; store an audit record; call the supported endpoint; never trust a browser-supplied refund amount without server validation.

## Key takeaway

Protect secrets and enforce authorization on every endpoint that can affect payment state.

## References

- [Razorpay security checklist](https://security.razorpay.com/security/checklist/)
