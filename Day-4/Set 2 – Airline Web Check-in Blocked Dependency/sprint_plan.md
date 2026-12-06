# Sprint Plan — Airline Web Check-in

## Capacity

Six members × eight working days × 70% focus = `6 × 8 × 0.70 = 33.6 person-days` of focused capacity. Using the previous team velocity or a conservative planning conversion, commit **26 story points** rather than the theoretical maximum; retain roughly 20% contingency for the sandbox dependency.

## Sprint Goal

Enable passengers to retrieve a booking, verify identity, select an available seat, complete check-in, and receive a digital boarding pass.

## Selected stories and DoR

| Story | Points | DoR check |
|---|---:|---|
| Retrieve booking by PNR | 5 | Test PNRs, API contract, and acceptance criteria ready |
| Verify passenger details | 3 | Identity fields and validation rules agreed |
| Choose available seat | 5 | Seat-map data and locking rule available |
| Generate boarding pass | 5 | Boarding-pass format and barcode rule agreed |
| Email boarding pass | 3 | Email template and provider test account ready |
| Check-in confirmation | 2 | Success and failure events defined |
| Total | 23 | Ready commitment |

The 8-point seat-upgrade story is not counted in the commitment while its payment sandbox is unavailable.

## Impediment and removal plan

| Field | Detail |
|---|---|
| Description | Payment-gateway sandbox unavailable for S4 |
| Impact | Blocks upgrade payment integration and acceptance testing |
| Owner | Scrum Master |
| Escalation | Gateway support, Product Owner, and release manager |
| Expected resolution | Sandbox restored or a stable mock contract supplied within 24 hours |

The Scrum Master obtains a written outage ETA, requests a mock endpoint, protects the team from unrelated escalation, and moves S4 behind the ready stories. Developers can complete the seat-selection flow using a contract-tested fake response without pretending the payment story is Done.
