# Sprint Plan — E-Learning Platform

## Original plan

Velocity is 30 points. The selected commitment is S1 (5), S2 (5), S3 (8), S4 (8), and S5 (3) = **29 points**, leaving one point of contingency.

**Sprint Goal:** Enable enrolled learners to complete lessons and assessments while seeing reliable progress toward course completion.

## Day 6 scope change

The Product Owner requests certificate download for an upcoming launch. S6 (5) and S7 (3) are added as a coherent minimum certificate slice. To protect the Sprint Goal, S5 (3) and the deferred S8 (5) are removed from the sprint; S4 remains because assessment completion is required for both learning value and certificate eligibility. The Product Owner decides priority; Developers confirm feasibility and negotiate the swap.

| Item | Action | Reason |
|---|---|---|
| S6 Download certificate | Add | Launch-critical customer outcome |
| S7 Verify certificate eligibility | Add | Required safety rule for S6 |
| S5 View completion percentage | Swap out | Useful but not essential to the Sprint Goal |
| S8 Share certificate link | Wait | Follow-up enhancement after the minimum download flow |

The Sprint Goal stays focused on reliable learning completion; certificate generation is added as a thin vertical slice, not as unrelated infrastructure work.

## Blocked stand-up and follow-up

**Developer:** Yesterday I completed the assessment result model. Today I will connect the completion event to certificate eligibility. I am blocked because the certificate API contract is missing its response schema and error codes.

**Scrum Master action:** Contact the API owner immediately, schedule a 15-minute contract clarification, record the agreed schema, and provide a mock response so the developer can continue without waiting for the full service.
