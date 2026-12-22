# Order Lifecycle

The order lifecycle describes the commercial purchase from checkout through restaurant fulfillment. Physical delivery is tracked separately.

## Happy path
1. Customer submits checkout.
2. Platform validates cart, address, restaurant, prices, and availability.
3. Order is created with stable ID and item-price snapshots.
4. Payment is processed according to policy.
5. Restaurant receives the order request.
6. Restaurant accepts and provides preparation estimate.
7. Restaurant prepares food.
8. Restaurant marks order ready for pickup.
9. Logistics handles physical delivery.
10. Order is completed after delivery confirmation.

## Suggested order states
`PENDING_PAYMENT`, `PAYMENT_CONFIRMED`, `AWAITING_RESTAURANT`, `ACCEPTED`, `PREPARING`, `READY_FOR_PICKUP`, `OUT_FOR_DELIVERY`, `DELIVERED`, `CANCELLATION_REQUESTED`, `CANCELLED`, `REJECTED`, `PAYMENT_FAILED`.

This is a proposed learning model, not a universal standard. Exact states depend on payment policy and partial fulfillment.

## Partial fulfillment
An order item should capture ordered quantity, accepted quantity, unavailable quantity, agreed unit price, and fulfillment outcome.

Example: ordered quantity 5; restaurant can provide 3; unavailable 2. Restaurant proposes the change. Customer approves or rejects according to product policy. Platform recalculates payable amount and records adjustment. History retains original request and final agreed quantity.

## Ownership boundaries
- Order management owns commercial order and order state.
- Payment owns attempts, provider references, captures, and refunds.
- Restaurant fulfillment owns preparation and item availability decisions.
- Logistics owns assignment, pickup, route progress, and proof of delivery.
- Finance/ledger owns financial entries and settlement balances.

Services publish events about their own state changes; other services should not directly edit their databases.

## Reliability rules
- Use an idempotency key for checkout.
- Persist order and event intent reliably using an outbox or equivalent.
- Treat provider callbacks as duplicated and potentially out of order.
- Reconcile uncertain payment outcomes with provider.
- Keep append-only order status history.
- Define timeout and compensation behavior for external dependencies.
