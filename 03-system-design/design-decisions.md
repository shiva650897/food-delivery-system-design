# Design Decisions and Trade-offs

Record decisions and reasoning here. Revisit them when assumptions change.

## ADR-001 — Start with a modular monolith
**Status:** Accepted for the learning baseline.

**Context:** No measured scale requirements or independent team boundaries exist yet.

**Decision:** Model clear business modules in one deployable application before extracting services.

**Consequences:** Simpler development and transactions, but modules must not access each other's data arbitrarily. Distributed-system challenges will be introduced deliberately later.

## ADR-002 — Separate order, payment, fulfillment, and delivery
**Status:** Accepted.

**Context:** These concepts have different lifecycles. A paid order can still be rejected; prepared food can still wait for a driver.

**Decision:** Model them as separate domain concepts with explicit relationships and state transitions.

**Consequences:** More entities and coordination, but clearer ownership, retries, and exception handling.

## ADR-003 — Preserve financial history
**Status:** Accepted.

**Decision:** Record financial movements and adjustments as auditable entries. Do not silently overwrite historical amounts.

**Consequences:** Reconciliation is possible; corrections require compensating entries.

## ADR-004 — Use events for asynchronous side effects
**Status:** Proposed baseline.

**Decision:** Publish durable events for asynchronous consumers, using an outbox or equivalent reliable mechanism.

**Consequences:** Consumers must be idempotent, event schemas need versioning, and eventual consistency must be monitored.
