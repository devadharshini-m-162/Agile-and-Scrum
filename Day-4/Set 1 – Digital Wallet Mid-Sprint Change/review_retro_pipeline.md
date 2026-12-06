# Sprint Review

1. Restate the Sprint Goal and show the funded wallet and balance.
2. Demonstrate merchant payment, receipt generation, and failure handling.
3. Demonstrate refund-to-wallet using an approved refund and show the idempotency response.
4. Compare completed points with the burndown and collect stakeholder feedback.

# Retrospective

## Went well

- The team delivered the core payment slice before the change.
- The Product Owner clarified the refund outcome quickly.

## Improve

- Confirm external provider contracts before Sprint Planning.
- Reserve explicit capacity for integration and regression testing.

| Action | Owner | Due |
|---|---|---|
| Create a provider contract checklist | Arun | Next Sprint Planning |
| Add a refund sandbox test suite | Priya | Day 3 of next sprint |

# Definition of Done mapped to pipeline

| DoD item | Pipeline stage |
|---|---|
| Code compiles and lint passes | Build |
| Unit and integration tests pass | Test |
| Acceptance criteria verified | Test |
| Peer review approved | Review |
| Branch merged with checks green | Merge |
| Product Owner accepts the increment | Post-merge review |

## Burndown interpretation

The line starts at 23 points and reaches zero on Day 10. The flat Day 4 reflects the mid-sprint scope negotiation; the later steady decline indicates the team recovered after removing S7 and adding the refund slice.
