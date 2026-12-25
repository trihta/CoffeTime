# Architecture decision record

## ADR 01 · Domain modules and workers

Use C# and ASP.NET Core 10, React and TypeScript, Docker Compose and a modular monolith. Mirror domain boundaries in src/ and tests/. Keep web/planning/ and web/self-service/ independent. One company initially. Isolate aviation from generic demand. Avoid distributed transactions while the operator team is small. Separate scheduling and exchange workers from interactive requests.

Organization owns units and memberships. People owns effective contracts, credentials and constraints. Demand produces dated position requirements. Planning owns roster revisions containing shifts containing ordered segments. Each segment links worker, place, position and interval. Rules evaluates a frozen input snapshot. Publication binds the revision to its checks, approvals and recipient events. Attendance owns actuals. Accounts reconciles recognized time without rewriting plans.

Proposal for writes: check actor scope and expected revision, validate affected intervals including adjacent periods, commit changes, audit and outgoing events atomically. Deduplicate deliveries. Recheck eligibility on publication. Concurrent changes invalidate a pending solve.

## ADR 02 · Storage and scale

SQL Server via Always On listener is the approved baseline. PostgreSQL is also a requested first-class target. Human profile alignment required before adding it. Propose EF Core, provider-specific migrations, portable revision tokens and identical correctness tests on both. Test failover during commit with idempotent retry and read-back. Record instants, named zone and intended local time. Disambiguate repeated times explicitly.

Start on one host. Database availability alone does not provide application failover. Prepare shared session protection, leases, single migration leader, durable jobs and SignalR scale-out. Use enterprise backup services. Verify restore, schema compatibility and rollback in isolation. Recovery targets await owner approval.

## ADR 03 · Decisions and advisory AI

Use NCalc only for expressions, with parsed allowlist, bounded depth, evaluation budget, typed inputs and no arbitrary calls, network or storage. A failed mandatory evaluation blocks publication. Separate feasibility from scoring. Revalidate every optimizer result independently. Solver selection awaits benchmarks. MIT intended for original work. Verify package versions, redistribution terms and dependencies before adoption.

Optional local model setup proposal for administrators

1. Deploy an approved local endpoint such as Ollama on a restricted network. Register allowed address, model revision, secret reference, timeout, concurrency and token ceiling.
2. Test with synthetic facts, verify egress restrictions and redaction, then enable globally. Enable each advisory rule separately with reviewed prompt and allowed fields.
3. Validate structured responses as untrusted input. Record model, prompt version and disposition. Test offline behavior. Disable globally to revert immediately. Never submit employee records to public AI tools.

## ADR 04 · Exchange contracts

Use preview, validation, staging, deduplication, reconciliation and replay for CSV, XML, JSON and XLSX. Configure mappings, direction, schedule, ownership, schema version, quarantine and retries per interface. Reject unsafe XML and restrict file size and spreadsheet content. Prefer adapting proven file contracts.

| Source | Proposed flow | Contract still required |
|---|---|---|
| AODB | Full XML snapshot every 1–5 minutes. Preserve seasonal and daily schedules, scheduled, estimated and actual times, flight links, aircraft, route, gates, stands, counters, passengers, bags, status and history. Allow future deltas. | Persistent identifier, sequence, missing records, special services and rotation matching |
| Clocking | Export approved schedules and breaks. Import punches and corrections. Reconcile balances, overtime, leave, cost centres, pay codes and training only where supported. | Actual fields, authority, acknowledgements and retry keys |
| HR and leave | Effective people and contract updates. Route external and employee requests by type including partial overnight absences. | Which system approves, cancels and resolves conflicts |
| Vehicle systems | Optional read-only status and tracking adapter | Freshness threshold, permissions, lawful use and retention |

## ADR 05 · Security and operation

Design separate hosts and session policies for eventual internet access. Exposure remains blocked. Require scoped authorization at every endpoint, secure cookies, CSRF defenses, transport and storage encryption, managed secrets, request limits, security headers, audit alerts and monitored privileged access. Test account recovery, cross-scope access and kiosk logout. Review retention and allowed destinations before enabling exports.

Propose signed versioned images in GHCR, offline install option, configuration wizard, environment references, preflight checks, operator-controlled maintenance and rollback without web access to the Docker socket. Monitor versions, database, jobs, cancellations, workers, integrations, model, sessions and plugin health. Support sanitized diagnostics, SIEM, OpenTelemetry, Prometheus and PRTG. CI should build, test domains and responsive interfaces, scan secrets, dependencies and images and generate an SBOM.

## Reference benchmark proposal

Synthetic 2,000 staff, 1,500 scheduled, 20 planners, 300 concurrent employee users and 500 flights/day. Record hardware, network, dataset, cold and warm runs. Proposed p95 budgets: monthly load under 2 s, navigation and drag feedback 500 ms, search 300 ms, timeline and save 1 s, live update 2 s, snapshot processing and local repair 30 s each, monthly solve 5 minutes. Record solution quality and timeout separately. No measurements yet.

## ADR 06 · Shared rostering and industry modules

Owner decision E, 2026-12-25. Design for airport ground operations, manufacturing, logistics and airline crews. Build airport first using the same documented contracts available to third parties. Keep industry terms and specialist workflow screens in enabled modules. Defer the executable SDK and other industries. [SDK design and model checks](industry-sdk.md) precede persistence design.

Shared demand describes required work within a window. A shift describes a person's working time. An assignment connects a person to work for an interval with a start and end location. Ordered assignments can form a duty or a chain across days. One shift may have multiple assignments. Keep employee eligibility separate from resource availability. A location can change during work. Do not assume a return home after each shift.

Use a replaceable optimization interface. Given a versioned snapshot, horizon, locks, objectives and time budget, return proposals with coverage, rule explanations and solver status. Distinguish proven infeasibility from timeout without a solution. Validate proposals before publication independently of the optimizer. Compare approaches in the [research catalogue](research.md) before selecting a solver.
