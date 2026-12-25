# DDM-03-S · BlobDDM range and streaming semantics

**Status** — Supporting. **Coordinator** — [DDM-03 in ddm-core](https://github.com/YoungLionOrganization/ddm-core/blob/main/GOAL.md).

Read [AGENTS.md](AGENTS.md), [RULES.md](RULES.md), [ROADMAP.md](ROADMAP.md) 10.5.2–3 and the applicable decisions. Preserve LGPL-3.0-only and existing versioned grammar.

1. Trace the existing rules for logical offsets, end-exclusive ranges, empty requests, a shorter final chunk, EOF, overflowing lengths, malformed or truncated input and provider availability. Distinguish range reads from full validation. Keep scheduler, cache and private index choices outside the wire format.
2. Document the observable behavior of sequential and parallel reads. Cover error position and ordering, cancellation, partial writes to caller-owned sinks, transactional publication, operation-wide resource limits and snapshot lifetime. Label new API proposals and unresolved decisions explicitly.
3. Give independent byte examples including a cross-chunk read and offsets on both sides of 2^32. Link each behavior to [DDM-03-C](https://github.com/YoungLionOrganization/ddm-conformance/blob/main/GOAL.md) case IDs. Reconcile examples with the tested Core revision, recording discrepancies and compatibility limits. Do not close WD-029, assign identifiers or infer formal approval.

Deliver a versioned behavior table, reproducible example checks and revision references on main. Run `python3 tools/sync_roadmap_refs.py --check`. Keep evidence outside GOAL.md. Only the coordinator resets this file after the three deliveries and relevant CI pass. Return to DDM-03 without ending its thread.
