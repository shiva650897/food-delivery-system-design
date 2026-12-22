# Food Delivery System Design Lab

A story-driven system design learning project for understanding a food delivery platform—from onboarding and discovery to ordering, delivery, earnings, and settlement.

## Start here
- [Learning roadmap](learning-roadmap.md)
- [Business overview](01-business-understanding/business-overview.md)
- [Actors and responsibilities](01-business-understanding/actors-and-responsibilities.md)
- [Story 01: Ravi orders five biryanis](01-business-understanding/stories/01-ravi-orders-biryani.md)
- [Order lifecycle](02-workflows/order-lifecycle.md)
- [Requirements](03-system-design/requirements.md)
- [High-level design](03-system-design/high-level-design.md)
- [Domain entities](04-database-design/entities.md)

## Learning method
For every topic: tell a simple story, identify requirements and business rules, draw the workflow, model data and APIs, explain architecture, then discuss failure cases and trade-offs.

## Design philosophy
Start with a modular monolith and clear domain boundaries. Introduce microservices only when scaling, reliability, ownership, or deployment needs justify their complexity.

Diagrams are maintained as Mermaid source in `diagrams/`. This is a learning/documentation project, not a production implementation.
