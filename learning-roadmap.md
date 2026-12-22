# Learning Roadmap

## 1. Business understanding
- [ ] Actors and responsibilities
- [ ] Customer and restaurant onboarding
- [ ] Discovery, menu, cart, checkout
- [ ] End-to-end order story and business rules

## 2. Workflows
- [ ] Onboarding and discovery
- [ ] Cart and checkout
- [ ] Payment success, failure, retry, refund
- [ ] Restaurant acceptance, rejection, partial fulfillment
- [ ] Driver assignment, pickup, delivery
- [ ] Cancellation, earnings, settlement, payout

## 3. Core system design
- [ ] Functional and non-functional requirements
- [ ] Context and component diagrams
- [ ] Domain boundaries
- [ ] Database entities and ER diagram
- [ ] API contracts and state machines
- [ ] Capacity estimation

## 4. Distributed systems
- [ ] Synchronous vs asynchronous communication
- [ ] Events, message brokers, schema evolution
- [ ] Idempotency and duplicate delivery
- [ ] Transactional outbox/inbox
- [ ] Eventual consistency and reconciliation
- [ ] Retries, timeouts, circuit breakers, dead-letter queues
- [ ] Caching and invalidation

## 5. Scale and real-time systems
- [ ] Driver location ingestion and geospatial search
- [ ] Driver matching and ETA
- [ ] Database scaling and hot partitions
- [ ] Observability, alerting, SLOs
- [ ] Security, privacy, abuse prevention

For each topic, write a plain-language explanation, story, diagram, relevant data/API examples, failure scenarios, and trade-offs. Complete it only when you can explain the happy path and at least two failure scenarios.
