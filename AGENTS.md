# Development and change control

Before editing, read the affected source section, its decision record and its milestone. Inspect local changes and Git history. Keep a working change and its directly dependent tests or documentation together. As soon as a meaningful increment is ready, review it and commit it with an English Conventional Commits message. Exclude credentials, temporary files and unnecessary build outputs.

Use a branch for substantial development. Record relevant build and test results before opening a pull request. Preserve incremental history and respect branch protection. Rewrite history only at the owner's request or where repository policy requires it.

For a change in observable format behavior, link the specification decision and the conformance case. Identify the affected goals, versions and evidence in the pull request. Record unresolved questions with their consequences for readers of existing files.

## Mandatory targeted architecture context

Read the [shared architecture preamble](ARCHITECTURE.md#L1-L38) once, select stable IDs in ROADMAP.md and fetch only linked ranges plus relevant ancestors and governing draft/spec. Avoid full SOURCE.md, DESIGN.md or ARCHITECTURE.md by default. Read DECISIONS.md and applicable [WD register](docs/OPEN-WIRE-DECISIONS.md). Owner-approved direction is not ratified wire. COLOR full existing LEN slot selector, UUID and GRADIENT actual LEN; no physical field added or retroactive 1.0/1.1 change. Private RAM remains non-normative. Record approval, compatible version, independent fixtures and verified evidence before checking a grammar item; inventory ticks mean existing artifact/mapping only. Run `python3 tools/sync_roadmap_refs.py` and `python3 tools/sync_roadmap_refs.py --check` after architecture edits, keep changes together in atomic Conventional Commits.
