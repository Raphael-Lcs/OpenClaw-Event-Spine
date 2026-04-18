# V1 Acceptance

## Acceptance summary

V1 can be accepted as a baseline event spine.

### A. Architecture boundary
- relay does not own the long-lived controller
- owner is orchestrator
- relay does not directly dispatch Hermes

### B. Core chain
The following chain was implemented and exercised:

`controlled handoff -> controlled execution entry -> next-stage run -> consumer receipt -> execution record -> completion record`

### C. Basic steady-state guarantees
- lifecycle complete
- basic idempotency
- basic replay protection
- state / audit writeback exists

### D. Explicitly not included
- independent agentization
- multi-run concurrency fabric
- complex policy engine
- deeper Hermes automation

## Real event-driven validation

A real review event was injected through the relay-facing entrypoint.
That event automatically triggered orchestrator reevaluation and produced a real new state/decision update.
The resulting decision was a lawful steady-state noop, which still demonstrated that the event spine reacted automatically to a new event.
