# DDM-02-S · Define mapped read and edit behavior

**Status** — Supporting · **Coordinator** — [DDM-02 in ddm-core](https://github.com/YoungLionOrganization/ddm-core/blob/main/GOAL.md)

Use [AGENTS.md](AGENTS.md), [RULES.md](RULES.md), [ROADMAP.md](ROADMAP.md) 10.4.1–10.4.4, DECISIONS.md and the open decision register. Mapping is a storage choice. Preserve existing wire representations.

## Required outcomes

1. Write a concise, versioned behavior table covering contiguous validated bytes, transformed storage, alignment, byte order, cross-window reads and checked access to INT, UINT, DECIMAL and FLOAT. Separate guaranteed logical results from implementation choices about copying.
2. Define retained immutable views versus borrowed mutable spans through resize, move, abort, reader destruction, successful replacement and failed commit. Specify resource limits, fallback, stable-source assumptions and the supported response to external changes.
3. Specify CREATE_ONLY as the existing default. Describe explicit replacement, conditional replacement, competing writers, unchanged timestamps, capability limits and the distinction between visibility and durability. Give expected original and resulting bytes or errors for each example.
4. Link independent DDM-02-C case IDs to each outcome. Reconcile with actual results on the pinned core and note compatibility with older readers. Keep unresolved choices labeled as proposals and approval boxes open. Do not infer ratification from test results.

## Handoff

Deliver the table and revision-linked evidence on main. Run `python3 tools/sync_roadmap_refs.py --check` and relevant example checks. Report unresolved decisions that affect the required behavior. Only the DDM-02 coordinator resets this file after combined verification and successful applicable CI. Do not end the parent thread.
