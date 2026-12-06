# Velocity Calculation

| Story | Completion | Counted points |
|---|---:|---:|
| Enrol in a course | 100% | 5 |
| View course dashboard | 100% | 5 |
| Track lesson completion | 100% | 8 |
| Take a graded assessment | 80% | 0 |
| View completion percentage | 100% | 3 |

Sprint velocity = **21 points**. The 8-point assessment is not counted because partially done work is not a Done increment. It carries over or is re-estimated according to the team’s policy; points are earned only when the Definition of Done is met.

# Retrospective — Start, Stop, Continue

| Start | Stop | Continue |
|---|---|---|
| Start API-contract refinement before Sprint Planning | Stop accepting unbounded launch requests without a swap | Continue thin vertical slices and visible progress demos |

| SMART action | Owner | Measure | Due |
|---|---|---|---|
| Publish API contract templates | Scrum Master | 100% of next-sprint API stories have schemas | Next Planning |
| Add certificate acceptance tests | Priya | All S6/S7 scenarios automated | Day 8 |
| Run a 20-minute scope-risk check | Product Owner | Every mid-sprint request has impact decision recorded | Every sprint Day 5 |

# Automation and the Definition of Done

Unit tests verify business rules, linting catches style and simple defects, and the CI pipeline runs build, test, security checks, and review gates. A merge is allowed only when these checks pass, so the Definition of Done is evidence-backed rather than a manual claim.
