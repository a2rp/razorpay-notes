# Chapter 38: QR Codes and In-Person Collections

## QR is a presentation of a payment flow

A QR code can help a customer open a supported payment experience by scanning a code. It may be associated with a fixed amount or a reusable collection setup, depending on the product. Use Razorpay’s documented QR product and payload; do not generate a payment QR by guessing its contents.

For a fixed-order QR, create the internal order and provider entity through the supported flow. Display the amount, merchant context, and expiry information accurately. Confirm the payment on your backend before handing over goods or marking an invoice paid.

## Example shop flow

A café creates a ₹320 collection request. The server stores order CAFE-72 and the QR reference. The customer scans and pays. The cashier sees a pending state, then the application updates only when the verified provider event or status check confirms payment. If the customer retries, the cashier checks the original request first.

Never ask a customer to share a UPI PIN or approve an unexpected collect request.

## Exercises and answers

1. Does a cashier’s screenshot of a QR payment prove capture?
   Answer: No. Verify using the merchant’s provider records and backend status.

2. What should happen if QR payment is delayed?
   Answer: Keep the request pending and check status before creating another collection.

## Challenge and answer

Challenge: A reusable QR is displayed at a counter. How can the shop avoid assigning an unknown payment to the wrong sale?

Answer: Use the product’s supported reference/notification flow, reconcile incoming payment details, and require a cashier confirmation or matching amount/reference rule before marking a sale paid. Follow current QR product constraints.

## Key takeaway

A QR code changes how the payer starts a transaction; verification and reconciliation remain essential.

## References

- [Razorpay QR codes](https://razorpay.com/docs/payments/payment-methods/upi/)
