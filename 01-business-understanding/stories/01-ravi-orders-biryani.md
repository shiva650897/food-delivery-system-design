# Story 01 — Ravi Orders Five Biryanis

## The story
Ravi opens the food delivery app for dinner. He enters his delivery address and sees restaurants that serve it. He opens one restaurant and adds five chicken biryanis to his cart.

At checkout, the app checks current item price, restaurant availability, delivery fee, taxes, and discounts. Ravi confirms the order and completes payment.

The restaurant receives the order but has only three biryanis available. It proposes fulfilling three and marking two unavailable. The app tells Ravi the revised quantity and total. Ravi approves.

The restaurant prepares three biryanis and marks the order ready for pickup. The platform assigns a delivery partner. The partner accepts, reaches the restaurant, verifies the order, and picks it up.

Ravi tracks the delivery. The partner reaches his address and completes the handover. The app records delivery completion and asks for feedback.

The platform records the restaurant's payable amount and the delivery partner's earnings. Those balances enter their settlement cycles.

## What happens behind the story?

| Story moment | System responsibility | Learning concept |
|---|---|---|
| Ravi signs in | Verify identity and session | Authentication |
| Enters address | Store and validate address | Customer profile |
| Finds restaurants | Find restaurants serving address | Geospatial/serviceability search |
| Selects biryani | Read menu and availability | Catalog and caching |
| Adds five | Maintain selected items | Cart |
| Checks out | Revalidate and calculate amount | Pricing and order creation |
| Pays | Verify provider outcome | Payment integration |
| Restaurant sees order | Deliver order to restaurant workflow | Events |
| Only three available | Propose item-level quantity change | Partial fulfillment |
| Ravi approves | Record revised order and adjustment | State transition |
| Restaurant prepares | Track readiness | Fulfillment |
| Driver accepts | Allocate delivery work | Matching |
| Driver picks up | Confirm custody | Delivery state |
| Ravi receives food | Record handover evidence | Proof of delivery |
| Balances calculated | Record amounts owed | Ledger and settlement |

## Business rules
1. Restaurant cannot silently reduce quantity after customer confirmation.
2. Customer must see revised total before approving partial fulfillment.
3. Preserve original requested quantity and final agreed quantity.
4. Financial adjustment must be traceable to original payment.
5. Delivery should be planned when order is eligible for pickup planning.
6. Earnings must follow documented rules and eligible events.

## Failure scenarios
- Payment provider times out, but payment may have succeeded.
- Restaurant does not respond before deadline.
- Customer declines partial fulfillment.
- No delivery partner accepts the job.
- Driver arrives before food is ready.
- Driver cannot contact customer.
- Payout provider reports failed transfer.

## Questions
- Should payment be authorized before restaurant acceptance?
- Should restaurant reserve inventory when accepting?
- What if Ravi does not respond to the partial fulfillment proposal?
- Which service owns authoritative order status?
- How can the platform avoid two delivery jobs for one order?

## Summary
One simple customer story crosses several business domains. System design assigns clear ownership, defines reliable interactions, and handles failures across those domains.
