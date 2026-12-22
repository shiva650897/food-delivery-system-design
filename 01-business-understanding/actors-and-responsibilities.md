# Actors and Responsibilities

| Actor | Responsibilities | Information provided or owned |
|---|---|---|
| Customer | Register, manage addresses, browse, order, pay, track, rate | Profile, addresses, preferences |
| Restaurant operator | Manage profile, hours, menu, availability, orders | Restaurant details, menu, preparation estimates |
| Delivery partner | Set availability, accept jobs, collect and deliver orders | Profile, availability, location, delivery status |
| Platform operations | Review onboarding, support, policy exceptions | Operational decisions and audit records |
| Finance operations | Reconcile balances, review adjustments, monitor payouts | Settlement approvals and reconciliation |
| Payment provider | Process payment/refund requests and report outcomes | Provider transaction references and statuses |
| Bank/payout provider | Transfer funds to beneficiaries | Payout references and transfer results |

## System boundary
The platform owns business workflows and records. External payment and banking providers execute financial transactions. The platform reconciles provider outcomes with its own records.

## Important distinction
A team is an organizational responsibility; a service is a software boundary. A finance team may use several services, and one service may support multiple teams.
