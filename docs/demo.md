# One-week proposal · Generate and repair a roster

Target 1 January 2027, subject to availability. Budget 20 IT hours and 6 planner hours. Run locally with synthetic data. This is a feasibility prototype for OPT-03, separate from the operational monthly optimizer.

## What the planner does

1. Open a one-day timeline with an empty roster except one locked assignment. Select **Generate roster**. Inspect the people assigned, coverage and why each worker qualifies.
2. Mark the baggage worker unavailable for the second block. Select **Repair roster**. Compare before and after, including the number of changed assignments.
3. Shorten the transfer by one minute. Inspect the uncovered position, reason and possible remedies. Undo to the previous scenario.

## Reproducible fixture

All times UTC on one synthetic day. First block 08:00–09:00 requires check-in, baggage and reserve. Second block 09:10–09:40 requires gate, baggage and reserve. Each slot needs one distinct person per block.

| Worker | Eligibility | Additional facts |
|---|---|---|
| A | Check-in, gate | Locked at check-in. Gate credential valid until 09:40 exclusive. Transfer takes ten minutes. |
| B | Baggage | Available both blocks initially |
| C | Reserve | Available both blocks |
| D | Baggage | Available only in second block |

Prefer full coverage, then fewest changes to the prior roster, then continuity between blocks. Break remaining ties by worker ID. Never relax eligibility, absence, travel, overlap or locks. If cover is impossible, label the result incomplete and identify missing slots. No publish action.

| Independent case | Expected result |
|---|---|
| Initial generation | A, B, C then A, B, C in the listed position order |
| B absent in block two | Replace only B with D in block two |
| Gate starts 09:09, ends 09:40 | Gate uncovered by one person because only nine transfer minutes remain |
| Gate credential ends 09:39 | Gate uncovered even with a ten-minute transfer |
| B and D absent in block two | Baggage uncovered. Reserve stays intact. |

Generate assignments from inputs. Hard-coded example outputs do not count. Compare the implementation against a separately written exhaustive check of this small fixture. Have a planner change one input without coaching.

## Time box

| Work | IT hours | Planner hours |
|---|---:|---:|
| Confirm fixture and sketch timeline | 3 | 2 |
| Implement local generation and checks | 6 | 1 |
| Add timeline, repair, differences and explanations | 7 | 1 |
| Independent comparison, review, walkthrough and fixes | 4 | 2 |

If time runs short, simplify visual polish and use a table. Retain generation, repair and validation. No real data, internet exposure, authentication, persistence, production solver, external integrations or operational release. Record failures, elapsed time, token use and planner feedback. Re-estimate before expanding.
