# Input: Jira Ticket

**Ticket ID:** UMB-4821  
**Project:** Unified Mobility Back-office (UMB)  
**Type:** Bug  
**Priority:** High  
**Status:** Open  
**Reporter:** Priya Nair  
**Assignee:** Unassigned  
**Created:** 2024-11-14  
**Sprint:** Sprint 43

---

## Summary

Payment processing fails silently for inter-operator transfers when the originating operator's balance drops below the minimum threshold

## Description

When a rider uses a Clipper 2 card to make an inter-operator transfer (e.g., BART → Muni), the payment processing service checks the operator's settlement balance before approving the transfer. If the originating operator's balance has dropped below the configured minimum threshold (`MIN_OPERATOR_BALANCE_CENTS`, currently set to 50000 cents / $500), the transaction is rejected at the settlement layer.

**The problem:** The rejection is not surfaced to the rider or the front-end system. The API returns HTTP 200 with a `transaction_status: "pending"` flag, but the transaction is silently placed in a dead-letter queue and never retried or resolved. Riders see a successful tap on the gate but are subsequently charged incorrectly, or the transfer is not logged in the operator's reconciliation report.

## Steps to Reproduce

1. Set `MIN_OPERATOR_BALANCE_CENTS` to a value above the current operator balance in the staging environment
2. Initiate an inter-operator transfer via the Clipper 2 test card (card ID: TEST-7741)
3. Observe the API response: HTTP 200, `transaction_status: "pending"`
4. Check the dead-letter queue: transaction appears with error code `BALANCE_THRESHOLD_BREACH`
5. Check the operator reconciliation report: transaction absent

## Expected Behaviour

The system should either:
- Return a meaningful error to the front-end so the rider can be notified, OR
- Place the transaction in a retry queue with exponential backoff and alert the operations team

## Actual Behaviour

HTTP 200 returned. Transaction silently fails. Rider is not notified. Reconciliation report is incomplete.

## Impact

- **Rider impact:** Incorrect charges or missing transfer credits affecting an estimated 200–400 daily inter-operator trips on the BART–Muni corridor
- **Operator impact:** Reconciliation reports are incomplete; finance team manually reconciles at month-end
- **Compliance risk:** Silent failures may violate AFC audit requirements under the Clipper 2 SLA

## Acceptance Criteria

- [ ] API returns HTTP 422 with error code `BALANCE_THRESHOLD_BREACH` and a human-readable message when the threshold is breached
- [ ] Transaction is placed in a monitored retry queue, not a dead-letter queue
- [ ] Operations team receives a Slack/email alert when a threshold breach occurs
- [ ] Reconciliation report correctly reflects failed and retried transactions
- [ ] Unit tests cover the threshold breach scenario end-to-end

## Linked Issues

- UMB-4210 (inter-operator transfer architecture)
- UMB-3998 (Clipper 2 settlement service)

## Notes

Santosh confirmed this is a known gap in the settlement service error-handling layer. Kapil has flagged this for the next SA review. Estimated fix: 3–5 dev days.
