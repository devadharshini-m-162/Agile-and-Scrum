# Refinement — Next Sprint Top Five

| Story | Original | Refinement decision |
|---|---:|---|
| Purchase seat upgrade end-to-end | 13 | Split into payment authorisation (5) and upgrade confirmation (5) |
| Multi-airport itinerary check-in | 8 | Keep, clarify acceptance criteria |
| Special-assistance request | 5 | Keep |
| Offline boarding pass | 5 | Keep |
| Add passport validation | 3 | Keep |

The oversized story is split vertically into two customer outcomes, not UI/API/database tasks.

# Sprint Review Agenda and Demonstration

1. Explain the goal and show a booking retrieved by PNR.
2. Enter valid passenger details and show validation failure for a mismatch.
3. Select an available seat and demonstrate that an unavailable seat cannot be selected.
4. Generate the boarding pass and show the emailed copy.
5. Review the blocked upgrade story honestly and record the dependency decision.

# Async stand-up — distributed team

**Priya (IST):** Yesterday I completed PNR retrieval tests. Today I will finish passenger validation. Impediment: waiting for the final identity-field contract.

**Lucas (EST):** Yesterday I implemented seat-map rendering. Today I will add seat-lock expiry tests. Impediment: payment sandbox remains unavailable for the upgrade story.

**Mei (SGT):** Yesterday I generated the boarding-pass barcode. Today I will connect email delivery. Impediment: none.

The async format records updates in one shared thread across time zones and supports focused follow-up. A live stand-up gives faster clarification and richer discussion, but can exclude people who are offline or turn into a status meeting; unresolved items should still move to separate conversations.
