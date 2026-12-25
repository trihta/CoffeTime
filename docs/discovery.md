# Discovery · build decision

The objective is operational fit, adoption and flexibility. Compare elapsed time to a usable workflow and the cost of changing it later. Ownership includes ongoing maintenance. Lower cost and faster delivery remain hypotheses.

| Route | Advantage | Cost or question to test |
|---|---|---|
| Extend the incumbent | Preserve operating procedures and existing exchanges | Can planners change eligibility and see the impact without a vendor release? |
| [RosterLab](https://help.rosterlab.com/en/articles/11925777-how-and-when-to-use-skills) | Evaluate built-in skill mix | Demonstrate travel, expiry and changing roles inside a shift |
| [INFORM GroundStar](https://www.inform-software.com/en/solutions/aviation-ground-operations/ground-handling-resource-management) | Airport resource management focus | Verify effort to tailor the workflow and reuse file contracts |
| [DELMIA](https://www.3ds.com/products/delmia/logistics-workforce/airport-operations) | Airport workforce planning alternative | Verify deployment, training and local control of rules |
| Build CoffeTime | Direct control of planner interactions and rule explanations | Small team owns correctness, continuity, performance and support |

No vendor has been scored in a hands-on trial. Owner direction C authorizes discovery toward a foundation and vertical slices. Keep replacement undecided. Run the same delayed flight, absence, transfer and expired credential cases in each viable option. Record invalid acceptances, unresolved gaps, planner minutes, manual edits and time to change one rule. Prefer extension if it matches the safety and usability goals with less operational burden.

## First falsification check

The risk is counting a person in two places or beyond eligibility. Enumerate all six permutations of A, B and C in each of two blocks, giving 36 pairs per case. Slots in order are check-in, baggage, reserve then gate, baggage, reserve. Lock A at check-in. Only A qualifies at gate and only B at baggage. All may cover reserve. A needs ten minutes to transfer. Gate duration is 30 minutes. Use half-open intervals.

| Transfer gap | Gate validity from start | Expected complete pairs | Observed by enumeration |
|---:|---:|---:|---:|
| 15 | 35 | 1 | 1 |
| 10 | 30 | 1 | 1 |
| 9 | 30 | 0 | 0 |
| 10 | 29 | 0 | 0 |

Repeat by retaining pairs with first slot A and second slot B in both blocks, gap ≥ 10 and validity ≥ 30. Only ABC followed by ABC survives when feasible. This checks an illustrative predicate, independent of any product implementation. It says nothing about optimizer speed, actual policy or demand quality. Next compare a candidate scheduler to an independent exhaustive oracle on small randomized instances, then replay at reference scale. Reject any silent violation.
