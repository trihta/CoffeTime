# Week one · Generate and repair a roster

Target 1 January 2027, subject to availability. Budget 20 IT hours and 6 planner hours. Run locally with synthetic data. OPT-03 starts the production codebase. The demonstration uses the real planning screen, API and scheduling code with a small synthetic dataset. The target covers a single day. Monthly optimization, operational clearance and deployment come later.

## Build once

| Location | Week-one deliverable | Later use |
|---|---|---|
| src/Planning | C# model for timed demand, eligibility, availability, travel, locks and assignments. Pure validator returns issues by slot. | Manual edits, generated schedules and publication use the same checks. |
| src/Planning | One scheduling operation accepts a snapshot and optional prior roster. Return proposal, uncovered slots, reasons, changes and completion status. | Repair uses the prior roster. A larger solver can use the same contract and validator. |
| ASP.NET Core 10 host | One stateless planning endpoint. Accept the snapshot in the request and expose version 1. | Add authorized storage and background processing when needed. No temporary database or demo API. |
| web/planning | React and TypeScript view with Generate, Mark unavailable, Repair and a before/after comparison. | Keep the same view as persistence and monthly navigation arrive. All scheduling decisions stay on the server. |
| tests/Planning and planning UI tests | Synthetic scenarios, independent exhaustive reference for tiny cases, API checks and a browser workflow. | Keep as regression tests for every future algorithm. Never ship the reference enumerator as the scheduler. |

Use one bounded scheduling strategy. Prefer a simple feasible assignment followed by local repair. Independently validate every result. An unresolved gap after limited search is not proof of infeasibility. Report search limits separately from proven conflicts. Avoid building a plugin loader, generic solver framework or mock integrations this week.

## What the planner does

1. Open a one-day planning view with an empty roster except one locked assignment. Select **Generate roster**. Inspect the people assigned, coverage and why each worker qualifies.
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

Run a second fixture through the same screen and endpoint with changed worker IDs, times and an additional eligible worker. Require no source edits. Check that the added worker can fill a previously uncovered slot. Verify that a deliberately invalid proposal is rejected by the validator. Generate assignments from inputs. Hard-coded example outputs do not count. Compare the implementation against a separately written exhaustive check of this small fixture. Have a planner change one input without coaching.

## Time box

| Work | IT hours | Planner hours |
|---|---:|---:|
| Scaffold the real solution and freeze fixture expectations | 3 | 2 |
| Implement generation, repair and validation | 6 | 1 |
| Connect API and planning view, show differences and reasons | 7 | 1 |
| Independent comparison, review, walkthrough and fixes | 4 | 2 |

Start with an accessible time-ordered table that also serves as the compact planning view. Add a graphical timeline only if time permits. Retain generation, repair and validation. Use loopback only with synthetic inputs. Defer real data, internet exposure, authentication, persistence, large-scale optimization, external integrations and operational release. Keep the endpoint inaccessible outside local development until access controls are reviewed. Record failures, elapsed time, token use and planner feedback. Re-estimate before expanding.
