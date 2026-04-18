# OpenClaw Event Spine

OpenClaw Event Spine is a lightweight, orchestrator-owned event spine for OpenClaw-style workflows.

It packages a minimal event-driven control loop with:

- event ingestion
- dispatcher / decision loop
- action executor
- event pump
- controlled handoff boundary
- controlled execution entry
- next-stage run lifecycle
- audit trail
- basic replay protection

## V1 scope

This repository captures the V1 baseline that was validated in a real event-driven acceptance test.

Included V1 capabilities:

- orchestrator-owned control plane
- relay/front-end as event emitter only
- controlled handoff → execution entry → next-stage run chain
- run lifecycle: `ready -> accepted -> consumed -> completed`
- audit trail output
- basic replay protection / duplicate-blocking

Explicitly not included in V1:

- multi-run large-scale concurrency
- complex policy engine
- deeper autonomous Hermes execution
- legacy cron/script autopilot restoration

## Repository layout

```text
openclaw-event-spine/
  README.md
  LICENSE
  docs/
    architecture.md
    v1-acceptance.md
  examples/
    sample-state.json
    sample-run.json
    sample-audit-trail.json
  src/
    event_spine/
      __init__.py
      README.md
      architecture-notes.md
```

## What is being open-sourced here

This package is a cleaned, open-source-facing extraction of the orchestrator-owned event spine work.
It intentionally removes local deployment paths and relay-specific ownership from the public expression.

The current repository content is documentation-first and architecture-oriented, intended to publish the V1 design, boundaries, runtime model, and acceptance evidence.

## Core boundaries

- `owner = orchestrator`
- relay/front-end is an event emitter or signal producer, not the long-lived controller
- relay does not directly dispatch Hermes tasks
- the orchestrator owns state transitions, action decisions, and controlled execution

## Real V1 acceptance signals

The V1 baseline demonstrated:

- a real injected review event
- automatic relay → orchestrator trigger path
- automatic dispatcher reevaluation
- real state update / decision update
- steady-state noop when no further action was legally required

## Status

V1 baseline complete.

## License

MIT
