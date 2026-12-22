# High-Level Design

## Goal
Describe main components and responsibilities without prematurely committing to a large microservices deployment.

## Logical components

| Component | Responsibility |
|---|---|
| API gateway/backend entry | Authentication integration, routing, throttling |
| Customer | Profiles and addresses |
| Restaurant/catalog | Restaurant profile, menus, availability |
| Discovery | Search and serviceability |
| Cart | Temporary item selection |
| Order | Checkout orchestration and commercial order lifecycle |
| Payment | Payment attempts, provider integration, refunds |
| Fulfillment | Restaurant acceptance and preparation |
| Logistics | Driver matching, delivery jobs, tracking |
| Finance | Earnings, ledger, settlement, payout |
| Notification | Push, SMS, email, in-app messages |

These are logical boundaries, not a requirement to deploy every component separately.

## Recommended first deployment
Start with a modular monolith: one deployable backend, clear modules, PostgreSQL, Redis only where useful, background workers, and a message broker when asynchronous integration is needed.

## Evolution path
Extract a module only when evidence shows independent scaling needs, different availability/deployment requirements, clear team ownership, or a need for failure isolation. Possible later candidates: location ingestion, notifications, discovery indexing, and dispatch.

## Communication
Use synchronous APIs when the caller needs an immediate decision, such as checkout validation. Use asynchronous events for independent work such as notifications, analytics, search indexing, and downstream earnings calculation.

Events should have stable IDs, event types, schema versions, timestamps, and aggregate identifiers.

## Trade-off
Microservices improve independent scaling and deployment but introduce network failures, distributed tracing, schema evolution, eventual consistency, and operational overhead. Understand these trade-offs before choosing deployment topology.
