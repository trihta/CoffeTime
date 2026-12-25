# Work item 001 · Define and price a synthetic roster pilot

| Field | Record |
|---|---|
| Status | Open, 2026-12-25 |
| Owner and contributor | Repository owner trihta, AI drafting assistant |
| Authority | Owner selected C, foundation first with vertical slices, requested discovery consolidation and cost estimate. Generic public documentation only. No app, profile change, merge, actual data or live connection. |
| Baseline | Profile 1 at 7a700b7adb50c9d6116c4413e00a39a16709f67a, Strict. AEIV da2f22bc3c830f17b6d0c12f606aaa3475c7705d. All five Git blobs match profile. |
| Risk | High conservatively. Future eligibility and publication controls depend on these specifications. No behavior changes. |
| Choice | Explore build through prototype only. Compare reuse and extension before committing to replacement. |
| Gaps | Profile lists SQL Server only. Owner alignment needed before PostgreSQL implementation. Named rule authorities, exact policies and interface contracts pending. Pause affected implementation. |

## Expectations before drafting

Synthetic two-block check. One locked check-in worker must move to gate, one baggage worker stays, one reserve stays. Only the locked worker can cover gate. Gate duty lasts 30 minutes. Travel requires ten minutes.

| Case | Expected complete allocations |
|---|---|
| Normal, 15 minutes available | 1 |
| Boundary, 10 minutes available and credential expires at finish | 1 |
| Invalid, 9 minutes available or credential expires one minute early | 0 in each case |

## Candidate and checks

Documentation only. No running version, schema or compatibility change. Withdraw branch to recover. No data recovery rehearsal applicable.

| Check | Status | Evidence |
|---|---|---|
| Product suite | skipped | No application |
| Required scans | pending | No exclusions |
| Independent review | pending | Include setup, security and organization separately |

## Decision and handover

No approval for merge or delivery. Count all additions and deletions at review. High requires review before main regardless of line count. Next, check the synthetic cases and draft the decision package.

### 2026-12-25 update

[Enumeration](../discovery.md) passed for the four toy cases. [Matrix](../requirements.md) and [estimate](../estimate.md) drafted. Product tests, review and scans remain outstanding. Use the draft PR head and diff totals as candidate manifest. Include the initial setup in independent review. Next safe action is owner review of MVP boundaries, staffing assumptions and storage alignment, then synthetic UX and oracle work.

### 2026-12-25 · Scope amendment before architecture revision

Owner selected E following the industry comparison. Design shared rostering for airport ground operations, manufacturing, logistics and airline crews with a documented third-party industry SDK. Implement airport operations first. This change covers documentation only. Exclude runtime plugins, deployments, new data destinations, business-rule approval and schema changes. High remains appropriate because extension failures could invalidate eligibility decisions.

Expected design checks before schema selection: airport-only configuration exposes only airport features. A transfer at its exact threshold passes if all other rules allow it. Missing mandatory module validation blocks publication. Check each sector without adding aviation-specific fields to the shared model. Review and scans remain pending. Next, run the proposed synthetic contract checks in work item 002 after scope review.

Owner requested a one-week feasibility estimate and clarification on automatic rostering. The demo is a proposal, with no change to operational release scope. A generator should find full cover when feasible, respect exact transfer boundaries and report infeasibility when the only eligible worker is removed.

### 2026-12-25 · Owner decision on OPT-03

Owner approved the week-one direction with a reuse condition. Build the first increment of the application. Keep synthetic inputs and exhaustive reference calculations in tests or development fixtures. No throwaway app. This amendment updates the plan only. High review remains pending. Before implementation record a separate work item with the approved scope and cases. Verify a second fixture without source edits, exact-boundary success and explicit shortage on a one-minute shortfall. No operational approval.
