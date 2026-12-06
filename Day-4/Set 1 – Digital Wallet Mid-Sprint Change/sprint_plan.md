# Sprint 1 Plan — Digital Wallet

## Capacity and goal

Previous velocities: 21, 24, 23 points. Average velocity = `(21 + 24 + 23) / 3 = 22.67`, rounded to a planning target of 23 points.

**Sprint Goal:** By the end of the 10-day sprint, a verified user can fund a wallet, view the balance, pay a merchant, receive a receipt, and initiate the newly requested refund-to-wallet flow with a visible status.

## Selected sprint backlog

| ID | Epic | Story | Priority | Points | Decision |
|---|---|---|---|---:|---|
| S1 | Wallet Funding and Balance | Add money by UPI | Must | 5 | Selected |
| S2 | Wallet Funding and Balance | View wallet balance | Must | 3 | Selected |
| S3 | Wallet Payments | Pay a merchant | Must | 8 | Selected |
| S4 | Wallet Payments | Payment receipt | Should | 3 | Selected |
| S5 | Refunds and Reversals | Refund to wallet | Must | 5 | Added on Day 4 |
| S6 | Refunds and Reversals | Refund status | Should | 3 | Added if capacity is rebalanced |

The original commitment was S1–S4 plus S7 = 24 points. After the Day 4 request, the Product Owner and Developers renegotiate scope. S7 is removed from the sprint and S5 replaces it; S6 remains in the Product Backlog unless the team confirms capacity. The Product Owner decides value and ordering; Developers decide what is technically feasible without changing the Sprint Goal.

## Three-story task breakdown

| Story | Tasks | Hours |
|---|---|---:|
| S1 Add money by UPI | UPI request model; provider adapter; success/failure callbacks; wallet ledger update; unit/integration tests | 4 + 8 + 4 + 6 + 4 = 26 |
| S3 Pay a merchant | Payment authorisation; debit transaction; merchant response handling; receipt event; automated tests | 6 + 8 + 4 + 3 + 5 = 26 |
| S5 Refund to wallet | Refund eligibility rule; credit ledger transaction; idempotency key; API response; acceptance tests | 5 + 7 + 4 + 3 + 5 = 24 |

## Day 3 stand-up

| Member | Yesterday | Today | Impediment |
|---|---|---|---|
| Priya — Developer | Finished UPI request validation for S1 | Connect the provider callback and add tests | Sandbox callback is intermittently delayed |
| Arun — Developer | Completed merchant debit path for S3 | Add failure handling and receipt event | Waiting for final provider error codes |
| Meena — Developer | Built receipt template for S4 | Integrate receipt event with notification service | Notification test credentials are missing |

## Impediment log

| Date | Impediment | Impact | Owner | Escalation | Expected resolution |
|---|---|---|---|---|---|
| Day 3 | UPI sandbox callbacks delayed | Blocks S1 integration test | Scrum Master | Escalate to payment-provider contact | Day 4 |
| Day 3 | Provider error-code list missing | Blocks S3 negative-path tests | Product Owner | Ask provider and record assumptions | Day 4 |
| Day 4 | Refund acceptance rules need confirmation | S5 scope risk | Product Owner | Confirm refund window and idempotency rule | Same day |
