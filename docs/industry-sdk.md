# Industry module SDK · design draft 1

Option E defines the product direction. The interfaces below are proposals for third-party authors. No installable package or supported API exists yet.

## What belongs where

The host owns people, effective credentials, shifts, absence, locks, generic coverage, approvals, audit and publication. A module maps source events to work, adds specialist constraints and supplies scoped views. Keep vendor identifiers and specialist facts in module-owned records linked by stable IDs. The host checks authorization and validates every proposed change. Never give modules direct access to core tables, secrets, arbitrary code execution in the host or publication rights.

## Author workflow

1. Declare module ID, integer version, supported host contract range, input schema version, required capabilities and any mandatory checks. Use namespaced identifiers. Example manifest follows.
2. Map a synthetic source snapshot to work items. Emit stable source key, revision, interval, origin, destination, required role, count, resource needs and dependencies. Replaying a revision must be idempotent.
3. Declare typed constraints and explanations. For specialist problems propose ordered duty chains. Supply an independent check for every mandatory constraint. Report violations with rule ID, referenced work IDs, severity and safe reason.
4. Register optional views by role and language resources. Use host actions for edits. Submit a versioned package with compatibility notes, fixtures and rollback instructions for operator review.
5. Run conformance cases for replay, revoked permission, invalid input, timeout, upgrades, disablement and rollback. Validate capability grants at every call. Reject unauthorized, incompatible or untrusted packages before activation.

```json
{
  "id": "example.assembly",
  "version": 1,
  "hostContract": { "min": 1, "max": 1 },
  "inputSchema": 1,
  "capabilities": ["demand.propose", "constraints.check"],
  "mandatoryChecks": ["example.assembly.rotation"]
}
```

For example, order A7 revision 2 needs two certified operators at station S1 from 08:00 to 10:00 UTC. Emit one demand record for two people keyed by order and operation. Replaying revision 2 leaves two slots. Revision 3 reducing quantity to one supersedes the earlier requirement and flags affected assignments for review.

## Failure behavior

Propose isolated workers with bounded time, memory and explicitly granted data access. Deny network access by default. Record exact module, rule and input versions on every proposal. Keep history readable after disabling a module. If a required check is missing, stale or fails, block affected publication and explain how to restore validation. Unrelated scopes can continue. Revalidate pending proposals after upgrades or rollback.

## Four checks before choosing the database schema

| Industry | Module input and specialist logic | Shared representation and expected result |
|---|---|---|
| Airport | Flight delay moves boarding | Recalculate the work window. Preserve locked check-in and reject a short transfer. |
| Manufacturing | Production order, machine availability and operator rotation | Two tasks require the same machine at once. Even with two operators, flag a resource conflict. |
| Logistics | Picking wave, dock deadline and forklift authorization | A qualified picker occupies the only forklift. A second overlapping load remains uncovered. |
| Airline | Flight sectors, pairing, base and applicable rest rules | A duty ends at B overnight. Reject the next departure from A unless an eligible transfer connects them. Carry prior duty history across the month. |

Pass only if each case preserves its specialist facts without requiring industry-specific fields in generic worker or shift records. The airline case checks location continuity only. Crew compliance needs separate specialist validation. Factory order sequencing and warehouse routing remain with source systems.
