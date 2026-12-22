# System Requirements

## Initial scope
Customers with saved addresses; restaurants with menus and service hours; one restaurant per order; cart and checkout; payment provider integration; restaurant acceptance and preparation; one delivery partner per delivery; earnings and periodic settlements.

Multi-restaurant carts, group ordering, subscriptions, and driver batching are future extensions.

## Functional requirements

### Customer
- Register and authenticate.
- Manage profile and delivery addresses.
- Discover serviceable restaurants and browse menus.
- Manage cart, checkout, and pay.
- View order and delivery progress.
- Cancel where policy allows and rate experience.

### Restaurant
- Submit onboarding details and documents.
- Manage profile, hours, serviceability, menu, prices, and availability.
- Accept, reject, or propose partial fulfillment.
- Update preparation and ready-for-pickup status.

### Delivery partner
- Register and complete verification.
- Set availability.
- Receive and accept/reject delivery offers.
- Update arrival, pickup, and delivery status.
- Share location during active delivery.

### Platform and finance
- Process payment, refund, and reconciliation.
- Assign and reassign delivery jobs.
- Calculate earnings and adjustments.
- Generate settlements and track payout results.
- Support disputes.

## Non-functional requirements to quantify
- Availability: preserve safe browsing and recovery during partial failures.
- Latency: define targets for search, checkout, order updates, and location separately.
- Scalability: handle meal-time and promotion peaks.
- Consistency: strong consistency for critical financial/order decisions; eventual consistency may suit search indexes and location views.
- Reliability: prevent duplicate orders, charges, refunds, and payouts.
- Security: protect personal data, credentials, payment references, and location.
- Observability: correlate requests across order, payment, fulfillment, and delivery.
- Maintainability: keep domain ownership and interfaces clear.

## Capacity-planning inputs
We need explicit assumptions for daily active customers, orders/day, peak orders/second, restaurants, menu items, concurrent drivers, location update frequency, read/write ratio, and data retention. Do not invent these values; document assumptions and calculations.
