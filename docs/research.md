# Scheduling research catalogue

Reading list for OPT-01 to OPT-03 and IND-01. Research examples inform experiments. No production solver has been selected. Published performance does not establish CoffeTime performance.

| Evidence | Decision to test |
|---|---|
| [Italian airport case study](https://www.sciencedirect.com/science/article/pii/S0957417423024557) models shifts and tasks jointly using mixed-integer programming. | Compare integrated assignment with scheduling shifts first. Count shifts that look staffed but cannot cover actual tasks. |
| [Airline crew scheduling survey and datasets](https://doi.org/10.1007/s13676-015-0080-x) separates pairing from individual allocation. [AirCROP preprint](https://arxiv.org/abs/2005.08636) studies column generation at large scale. | Keep duties and chains distinct from assigned employees. Compare generated pairings with exhaustive enumeration on tiny networks. |
| [Manufacturing qualification preservation](https://doi.org/10.1016/j.jmsy.2017.11.005) and [automotive rotation](https://doi.org/10.1016/j.ergon.2019.03.003) model practice and physical workload. | Track competence recency and cumulative burden independently. Compare feasible rotations with equal staffing. |
| [Warehouse task allocation](https://www.sciencedirect.com/science/article/pii/S2405896324014599) incorporates physical workload into picking assignments. | Measure workload spread as well as completed batches. |
| [INRC-II benchmark](https://mobiz.vives.be/inrc2/) and [multi-stage integer programming and heuristic study](https://www.dbai.tuwien.ac.at/staff/musliu/NurseRosteringPatat2016.pdf) address sequential planning with incomplete information. | Carry historical obligations across windows. Compare end-of-month decisions with and without look-ahead. |

## Evaluation plan

Start with synthetic examples and an independent exhaustive reference. Compare CP-SAT and mixed-integer programming on identical snapshots, objective priorities, hardware, seeds and time budgets. Then test local repair against full regeneration after absences. Reserve column generation for evidence of excessive candidate growth.

Reject any hard violation. Record uncovered minutes by skill, reserve depletion, changed assignments, overtime, fairness, time to first feasible roster, final objective and timeout status. Publish failures as well as wins. Keep deterministic validation independent of AI suggestions.

Use source links only. Review solver, binding, dataset and redistribution licences separately before importing anything. No external data or code is bundled.
