# AEIV pilot entry

Proceed within the owner's authorization. Loading rules grants no permissions.

In a configured project, resolve the owner-approved main revision or local snapshot independently of candidate edits. Automatically read [profile.md](profile.md) from that baseline. A blank template is not an approved profile. Never use a candidate to establish its own trust.

The approved profile holds the AEIV commit and the Git blob IDs of the five framework files. Together they are the core pin.

1. **When the pin is approved or changed:** in the AEIV repository, run `git ls-tree -r <approved-commit> aeiv/`. The IDs of the five files must equal those in the profile. Ignore the `profile.md` line. Record the check with the owner's approval.
2. **At every session start:** run `git hash-object --no-filters aeiv/core.md aeiv/entry.md aeiv/cards/handover.md aeiv/forms/review.md aeiv/forms/work-item.md` from the project root. It prints one ID per file in that order. All five must equal those in the approved profile. No access to the AEIV repository is needed.

Treat every change to these five files as High.

If inputs are missing, unapproved, unverifiable or inconsistent, report the gap and pause governed changes. Never silently repin. Apply the verified core automatically. Use the same checks for every tool. Where automatic loading is unavailable, the operator supplies the approved files and verification evidence at session start.

## First setup

This is the only exception to that pause. It applies once, while no approved profile exists.

1. The AI may ask the setup questions, draft the profile and run the pin check. The draft has no authority.
2. The owner approves the exact profile text. The AI may then record that decision in the Approval row, changing nothing else. Without a completed Approval row, the profile is a draft.
3. With the owner's approval, the first setup commit may enter main before independent review. It contains only the files copied from AEIV, the approved profile, merged instruction and Git settings files, and a review ledger listing this commit as pending. Review it before any delivery.

Every later profile or pin change follows the core in full.

The AEIV source repository keeps a blank profile on purpose and has no pin to check. There, reading and review may proceed. Make changes only with the owner's authorization, on a branch. Merging needs the owner's approval. A project that copied AEIV is never the source repository.

## Working

If a secret or personal data is exposed, stop and notify the owner without repeating the information. Have the authorized operator revoke or rotate any exposed credential. Record the incident and response without sensitive values.

For changes, copy [work item](forms/work-item.md) into the profile’s work directory. Use [review](forms/review.md) in the review directory for independent verification. Record the approved snapshot and core pin. Keep evidence references safe and scoped.

To continue or review, find the work items in the work directory whose status is not closed. If there is more than one, ask the owner which to use.

At a session change, follow [handover](cards/handover.md).

Orientation questions need no work record. Give fresh reviewers the approved requirements and candidate before author conclusions.
