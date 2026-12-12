# Chapter 36: Customers, Saved Cards, and Recurring Mandates

## Keep identity and payment authorization separate

A customer record identifies who is purchasing. A mandate or saved-method reference represents permission or a provider-managed way to support future charges. Creating a customer object does not itself authorize recurring billing. The customer must complete the supported consent and authentication flow.

Use the provider’s documented customer and mandate entities. Store their IDs with your internal customer, but do not store raw card data, CVV, UPI PIN, or bank credentials. If the customer withdraws consent or a mandate changes state, update your local record and stop future billing as required.

## Example data relationship

    Customer C-12
      -> provider_customer_id
      -> Subscription S-88
          -> mandate_reference
          -> recurring charge attempts

This is a conceptual relationship. Exact fields and flows differ across product and payment method.

## Privacy and support

Show only a masked display value that the provider permits. Restrict access to saved-method metadata. Provide a clear customer path to manage recurring authorization, and follow current account, network, and legal requirements.

## Exercises and answers

1. Does storing a provider customer ID mean you can charge later?
   Answer: No. A valid supported authorization or mandate is separately required.

2. What sensitive card value must not be stored?
   Answer: CVV, and raw card credentials should not be stored by an ordinary application.

## Challenge and answer

Challenge: A mandate becomes inactive but the subscription is marked active. What should your system do?

Answer: Stop or pause charges according to the documented state rules, update the subscription view, notify the customer where appropriate, and reconcile provider status before allowing another recurring attempt.

## Key takeaway

Customer records identify people; mandates represent separate payment permissions. Handle both securely.

## References

- [Razorpay customers API](https://razorpay.com/docs/api/customers/)
