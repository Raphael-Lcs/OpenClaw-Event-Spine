# Architecture

## Ownership model

OpenClaw Event Spine is organized around an orchestrator-owned event loop.

### Boundary rules

- The orchestrator owns the long-lived control loop.
- The relay/front-end can emit events, but does not own the scheduler.
- Hermes dispatch decisions are made only inside the controlled orchestrator chain.
- Legacy cron/script autopilot is not part of this V1 package.

## Event flow

1. A front-end or relay emits a low-risk event.
2. The event enters the event spine.
3. The event pump syncs/merges inbound events into orchestrator-visible event storage.
4. The dispatcher evaluates state and determines whether a legal action exists.
5. The executor performs the legal action and emits execution/result events.
6. State, lifecycle, and audit outputs are updated.

## Core V1 chain

- controlled handoff
- controlled execution entry
- next-stage run
- consumer receipt
- execution record
- completion record

## Lifecycle

V1 next-stage run lifecycle:

- `ready`
- `accepted`
- `consumed`
- `completed`

## Audit and replay protection

V1 includes:

- run lifecycle state on the run object itself
- audit trail output
- basic replay protection with duplicate-blocking
- basic recovery from existing artifacts

## Not in V1

- multi-run orchestration at scale
- complex strategy engine
- deep autonomous Hermes execution
- independent agentization beyond the current orchestrator-owned chain
