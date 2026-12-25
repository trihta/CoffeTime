# Requirements and traceability matrix

Target capabilities, not implemented behavior. Phase is proposed first workstream. [Roadmap](roadmap.md) defines the narrower first release slice. The verification column is the acceptance scenario for each ID. Carry the ID into matching domain tests and reviews. All tests pending.

| ID | Phase | Requirement | Verification |
|---|---:|---|---|
| IAM-01 | 1 | Support local and Entra sign-in concurrently. Require privileged MFA, lockout, timeout, reauthentication, session revocation and audited emergency access. | Matching email never silently links accounts. Revoked access fails in both apps. |
| IAM-02 | 1 | Administrator, planner, shift manager, team leader, observer and employee permissions by action, field, hierarchy and/or domain. | Out-of-scope employee denied by direct API, export and live channel. Observer cannot edit. |
| ORG-01 | 2 | Separate effective company, division, unit, domain, planning group, membership and qualification. Single company first. | Test unit-only, approved borrowing and multi-group membership without double allocation. |
| EMP-01 | 2 | Version contract fraction, obligations, availability, balances, seniority, experience, restrictions and owned extensions. Restrict contact and emergency details. | Past roster resolves historical contract. Planner sees operational limitation only, never diagnosis. |
| QUAL-01 | 2 | Permanent or dated levels, combinations, equivalence, airline, aircraft, equipment, zone, recent practice, evidence, suspension, renewal and expiry forecast. | Reject expiry during duty and revoked permission even with matching skill. |
| TRN-01 | 8 | Training stages, instructor proximity and ratios, hours, assessments, renewals, opportunities and productivity credits. | Partial trainee capacity cannot meet mandatory certified count. Reduce instructor productivity. |
| RST-01 | 3 | Manual monthly, weekly and daily views of fixed, flexible, rotating, dynamic, split and overnight shifts. Group, contract and individual patterns. | Overnight edit appears once across periods. Display granularity never rounds eligibility. |
| RST-02 | 3 | Sequential position segments, directional transfer, access, prep, cleanup, collection, mobility, vehicle and handover allowances. | Check-in to gate and sorting to loading need feasible transfers. Reject concurrent duties. |
| RST-03 | 3 | Locations, zones, opening hours, closure and capacity. | Closing one site flags affected assignments. No silent reassignment. |
| RST-04 | 3 | Concurrent editing, presence, locks, revision comparison, undo and bulk changes. | A stale save or solver result cannot overwrite a newer edit. |
| BRK-01 | 4 | Fixed or flexible staggered breaks, thresholds, paid status, replacements, location capacity and interruption history. | Delayed break shows overdue status and uncovers the position unless relieved. |
| ACC-01 | 4 | Separate planned, actual and recognized accounts across rolling, daily to annual periods. Include night, weekend, holiday, overtime, absence, travel, standby, training, carry and rounding. | A corrected overnight shift reconciles once across both days. Preserve previous balance. |
| RUL-01 | 4 | Templates, visual authoring and restricted NCalc expressions. Source, version, approve, simulate, explain, clone and exchange packages. | Reject unsupported function, unbounded work and incomplete source. Reproduce earlier result. |
| RUL-02 | 4 | Global to individual inheritance, contract, group, season and date overrides. Hard, conditional, warning, preference and information classes. | Conflicting mandatory rules block approval. Authorized exception has reason, expiry and audit. No mandatory bypass. |
| DEM-01 | 3 | Baseline staffing by interval and position with exceptions and fixed or proportional reserve. | One person cannot simultaneously meet active and reserve minima. |
| PUB-01 | 5 | Draft, generated, reviewed, approved, published, active, closed, archived revisions. Configurable optional stages and expedited path. | Skipped optional steps preserve mandatory checks and audit. Employees see published revisions only. |
| ESS-01 | 5 | Mobile schedule, kiosk session reset, preferences, availability, requests, vacation, partial absence and status. | Next kiosk user sees no prior data. A submitted request is not an approval. |
| ESS-02 | 8 | Recurring preferences, positions, overtime, colleague restrictions, consecutive days, private reasons and fairness history. | Explain allocation without exposing another person's preference. |
| SWP-01 | 8 | Direct, partial, multiparty and cross-group exchanges, market offers, giveaways, volunteering, quotas, expiry and withdrawal. | Revalidate all participants atomically. Concurrent acceptance produces one winner. |
| MSG-01 | 8 | In-app, email, SMS, Teams, browser push, webhooks and optional revocable personal calendar feed. | Delivery, acknowledgement and consent remain distinct. Revoked feed stops returning events. |
| OPT-01 | 6 | Generate, fill gaps, compare alternatives and repair locally with locks, stable assignments, fairness, overtime and preferences. | Infeasible case lists shortage, never relaxes mandatory constraints. Show reasons without AI. |
| OPT-02 | 6 | On-site, home, floating, dedicated, volunteer and external reserves. Forecast depletion, arrival, borrowing, overtime and training options. | Late reserve cannot cover earlier shortage. Compare alternatives before applying. |
| AIR-01 | 7 | Flight-driven arrival, departure and turnaround templates, offsets, dependencies, skills, aircraft, route, airline, border, stand, workload, service and season. | Replay changed demand. Additive, maximum, pooled, threshold and historical methods respect caps and margins without duplication. |
| INT-01 | 7 | AODB, timekeeping, HR and absence exchange under field ownership and configurable mapping. | Duplicate files have no second effect. Missing flight is not a cancellation. |
| OPS-01 | 8 | Disruption modes 0–4 from monitoring to constrained automatic repair. Freeze windows, tolerance, approval and notifications. | Delay, cancellation, reinstatement, diversion or gate change preserves locked work and shows impact. |
| OPS-02 | 8 | Attendance, task progress, delays, assistance, incidents, unstaffed work, supervisor handover and optional map. | Unconfirmed attendance stays unknown. Handover retains unresolved alerts. |
| REP-01 | 9 | Coverage, compliance, balances, absence, fairness, utilization, qualifications, reserves, demand, audit, cost and planned versus actual dashboards. Scheduled exports and optional BI. | Totals reconcile to revision. Unauthorized costs absent from export. |
| REP-02 | 9 | Multi-year FTE, recruitment, retirement, training, vacation, growth, productivity and equipment scenarios. | Scenario changes never alter live rosters. |
| EXT-01 | 10 | Optional assets, capacity, substitution, maintenance, authorized operators, vehicle location, status, charge and faults. | Stale telemetry never proves availability. |
| EXT-02 | 10 | Optional local AI globally disabled by default, per-rule enablement, versioned prompts and test interface. | Disable or disconnect model and still validate deterministically. Suggestions cannot publish. |
| EXT-03 | 10 | Versioned extensions for integrations, rules, optimization, reports, notifications, auth, UI, workflows, industry and AI. | Reject incompatible or unauthorized plugin. Core works without optional modules. |
| NFR-01 | 1 | Version from 1 visible in both apps and API. Declare file, API, schema and plugin compatibility. | Unsupported version rejected before mutation. |
| NFR-02 | 1 | Masked append-only audit of access, decisions, changed values, reason, actor, time, rule and input versions. Retention by category, hold, archive, anonymization and offboarding. | Reconstruct publication without raw sensitive logs. Hold prevents deletion. |
| NFR-03 | 1 | Security, recoverability and operations controls in architecture. | Rehearse restore and failure recovery before operational use. Verify unauthorized requests fail. |
| NFR-04 | 3 | Responsive accessible English UI with external language resources and saved views. | Keyboard and touch complete core tasks. No color-only warnings or clipped controls. |
| NFR-05 | 3 | Zone-aware time and exact elapsed duration. | Test skipped hour, both repeated hours, month end and leap day. |
| NFR-06 | 6 | Reference load and latency budget in architecture. | Report percentile, hardware, concurrent workload, solver time and unresolved demand together. |
| IND-01 | 0 | Model work, qualifications, resources, location transitions and ordered duties for four industries. | Walk through all four [model checks](industry-sdk.md) before committing to a schema. |
| IND-02 | 1 | Isolate industry terms, import mappings and specialist workflows. | Airport-only installation has no factory, warehouse or crew navigation. Core has no module dependencies. |
| IND-03 | 10 | Document and ship versioned third-party contracts, sample, packaging guide and conformance tests. | External author builds a sample without core edits. Missing mandatory validator blocks affected publication. |
| OPT-03 | 0 | Proposed synthetic automatic generation and repair experiment. | Run [demo cases](demo.md) against an independent enumeration. Show shortages explicitly. |
