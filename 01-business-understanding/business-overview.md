# Business Overview

A food delivery platform connects customers who want meals with restaurants that prepare them and delivery partners who transport them. The platform coordinates discovery, ordering, payment, fulfillment, delivery, feedback, and settlement.

## Main participants
- **Customer:** discovers restaurants, selects food, pays, tracks an order, and gives feedback.
- **Restaurant:** manages its profile and menu, accepts or rejects orders, prepares food, and receives settlement.
- **Delivery partner:** sets availability, accepts jobs, collects orders, and delivers them.
- **Platform operations:** manages onboarding, support, quality, policies, and disputes.
- **Payment/banking providers:** process payment, refund, and payout transactions.

See [Actors and Responsibilities](actors-and-responsibilities.md).

## Business capabilities

| Capability | Outcome |
|---|---|
| Customer onboarding | Customer can use the platform |
| Restaurant onboarding | Eligible restaurant can sell |
| Discovery | Customer finds serviceable restaurants |
| Cart and checkout | Customer confirms purchase |
| Payment | Platform collects payment |
| Restaurant fulfillment | Restaurant confirms and prepares food |
| Logistics | Delivery partner completes delivery |
| Earnings | Platform calculates amounts owed |
| Settlement | Platform transfers payable balances |
| Support and feedback | Problems are resolved and quality measured |

## Typical order journey
1. Customer enters a delivery address.
2. Platform shows restaurants serving that address.
3. Customer selects menu items and adds them to a cart.
4. Checkout validates prices, availability, fees, taxes, and discounts.
5. Payment is processed according to the chosen policy.
6. Restaurant confirms availability and prepares food.
7. Delivery partner is assigned at an appropriate time.
8. Partner picks up the order and travels to the customer.
9. Customer receives the order.
10. Platform records earnings and later settles payable balances.

## Important distinctions
- **Order vs delivery:** order is the commercial purchase; delivery is physical movement.
- **Payment vs settlement:** payment collects from customer; settlement pays beneficiaries.
- **Menu price vs order price:** preserve the price snapshot accepted at checkout.
- **Order status vs item status:** partial fulfillment needs item-level outcomes.
- **Earning vs payout:** earning is accrued; payout is a transfer attempt and result.

## Initial learning scope
Start with one customer, one restaurant, one order, and one delivery partner. Later extend to multi-restaurant carts, group orders, subscriptions, batched deliveries, and dispatch optimization.

## Open business questions
When is payment captured? What happens when only some items are available? What are cancellation rules? How long may a restaurant take to respond? When should a driver be assigned? What proves delivery? How often are balances settled?

These are business decisions; architecture should support the chosen policies.
