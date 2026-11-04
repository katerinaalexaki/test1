# Incident response runbook

Alerts come from **Opsgenie**. The on-call engineer is whoever is listed in the `#on-call` channel topic.

| Severity | Example | Acknowledge within | Updates |
|---|---|---|---|
| Sev1 | Checkout or payments down | **15 minutes** | every 15 min |
| Sev2 | Supplier portal degraded | 1 hour | hourly |
| Sev3 | Minor bug | 3 business days | — |

## Steps
1. Acknowledge the alert.
2. Post in `#incidents` (one shared channel, no per-incident channels).
3. Escalate Sev1 directly to the CEO if not resolved in 1 hour.
4. Postmortem only for Sev1, within 10 business days.
