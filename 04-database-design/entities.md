# Domain Entities — First Pass

This is a conceptual catalogue, not a final physical schema. Attributes and cardinalities will be refined as workflows are studied.

## Customer
- Customer: identity and profile.
- CustomerAddress: saved delivery location and instructions.

## Restaurant and catalog
- Restaurant: business profile, address, operating state, service configuration.
- RestaurantDocument: onboarding evidence.
- RestaurantAgreement: effective dates and commercial terms.
- CommissionRule: commission configuration with effective dates and scope.
- Menu, MenuCategory, MenuItem: catalog structure.
- MenuItemPrice: price history or effective-dated price.
- MenuItemAvailability: current availability.

## Cart and order
- Cart and CartItem: temporary selection.
- Order: confirmed commercial purchase and current state.
- OrderItem: item snapshot, quantity, agreed unit price, fulfillment result.
- OrderStatusHistory: append-only transition record.

## Payment
- Payment: logical payment for an order.
- PaymentAttempt: individual attempt and provider outcome.
- Refund: full or partial refund request and provider result.

## Restaurant fulfillment
- RestaurantOrder: restaurant-facing fulfillment work.
- FulfillmentItem: accepted, unavailable, or substituted quantity and decision.

## Logistics
- Driver: delivery partner profile and eligibility.
- DriverAvailability: online/available state.
- DeliveryRequest: request to fulfill an order delivery.
- DeliveryJob: assignment and execution record.
- DriverLocation: time-stamped location observations.
- ProofOfDelivery: evidence of handover.

## Finance
- FinancialLedgerEntry: auditable debit/credit movement.
- DriverEarning: earning components for eligible work.
- RestaurantEarning: proceeds and deductions.
- Settlement and SettlementItem: beneficiary settlement and included entries.
- PayoutTransaction: transfer attempt and provider reference.

## Cross-cutting
- Notification: delivery attempt and outcome.
- Rating: customer feedback.
- SupportTicket: issue and resolution history.
- IdempotencyRecord: request key and recorded outcome where needed.

## Modelling principles
1. Use stable primary keys and explicit foreign keys.
2. Store money as integer minor units (for example paise) with currency.
3. Store timestamps in UTC and display in user's local timezone.
4. Preserve order-time snapshots of names, quantities, and prices.
5. Keep status history for important transitions.
6. Never store raw card credentials; use provider tokens/references.
7. Treat driver location as high-volume time-series data.
8. Correct financial history with reversal/adjustment entries.
