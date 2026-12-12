# Chapter 54: Logging, Monitoring, Alerts, and Incident Response

## Observe without leaking

Useful payment logs connect an internal order, provider order, payment/refund/payout ID, and request correlation ID. Record status transitions, timestamps, safe error codes, and retry counts. Redact API secrets, webhook secrets, authorization headers, raw card data, PINs, and unnecessary personal information.

Monitor meaningful signals: API error rates, webhook validation failures, queue backlog, pending payments beyond expected windows, refund/payout failures, and reconciliation mismatches. Set alerts with an owner and a runbook; an alert no one acts on is not an operational control.

## Incident example

If webhook processing stops, keep endpoint verification enabled. Check service health, raw-body configuration, secret rotation history, and queue capacity. Restore processing, replay or reconcile events using documented tools, deduplicate effects, and communicate confirmed outcomes. Do not mark every pending order paid to clear the dashboard.

## Exercises and answers

1. What should a correlation ID help you do?
   Answer: Trace one operation across frontend, backend, provider request, webhook, and worker logs.

2. Should an alert include the secret that caused an authentication error?
   Answer: No. Include a redacted key reference or environment label only.

## Challenge and answer

Challenge: Design an alert for webhook backlog.

Answer: Measure oldest unprocessed event age and queue depth; alert above a tested threshold; include endpoint/environment, runbook link, and on-call owner; avoid exposing payload secrets; provide recovery and reconciliation steps.

## Key takeaway

Log enough to diagnose, monitor business outcomes, and rehearse incident recovery.

## References

- [Razorpay webhooks](https://razorpay.com/docs/webhooks/)
