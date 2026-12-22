# Development and change control

## Current assignment and handoff

Read [RULES.md](RULES.md) and [GOAL.md](GOAL.md) before selecting work. For a file-driven `/goal`, use the named outcomes to limit roadmap selection. Follow explicit owner requests independently. An idle goal authorizes no backlog work.

Distinguish ratified behavior from draft language and implementation observations. Cite the applicable decision and compatible version.

On every resume compare remote main, your working revision and existing evidence. Record the next unmet check before yielding. Preserve the goal on failure or interruption. For a supporting goal, return results to its coordinator and keep the parent thread active. For a standalone goal, verify the reset on main before marking the Codex goal complete.


Before editing, read the affected source section, its decision record and its milestone. Inspect local changes and Git history. Keep a working change and its directly dependent tests or documentation together. As soon as a meaningful increment is ready, review it and commit it with an English Conventional Commits message. Exclude credentials, temporary files and unnecessary build outputs.

Use a branch for substantial development. Record relevant build and test results before opening a pull request. Preserve incremental history and respect branch protection. Rewrite history only at the owner's request or where repository policy requires it.

For a change in observable format behavior, link the specification decision and the conformance case. Identify the affected goals, versions and evidence in the pull request. Record unresolved questions with their consequences for readers of existing files.

## Mandatory targeted architecture context

Read the [shared architecture preamble](ARCHITECTURE.md#L1-L38) once, select stable IDs in ROADMAP.md and fetch only linked ranges plus relevant ancestors and governing draft/spec. Avoid full SOURCE.md, DESIGN.md or ARCHITECTURE.md by default. Read DECISIONS.md and applicable [WD register](docs/OPEN-WIRE-DECISIONS.md). Owner-approved direction is not ratified wire. COLOR full existing LEN slot selector, UUID and GRADIENT actual LEN; no physical field added or retroactive 1.0/1.1 change. Private RAM remains non-normative. Record approval, compatible version, independent fixtures and verified evidence before checking a grammar item; inventory ticks mean existing artifact/mapping only. Run `python3 tools/sync_roadmap_refs.py` and `python3 tools/sync_roadmap_refs.py --check` after architecture edits, keep changes together in atomic Conventional Commits.

## Owner workflow · Atomic & Incremental Commits

These defaults apply to every personal and organization project unless the owner explicitly changes them. Keep repository-specific constraints in force. Inspect the tree, working changes, history, relevant policies and nearest instructions before editing. Preserve unrelated work. Break the task into observable increments with a check for each.

- Review the diff, run relevant checks and commit each meaningful increment promptly during development. Never save the entire task for a final batch. Prefer a single file when independent. Keep coupled changes together so each commit remains coherent, reviewable, traceable, reversible, testable and buildable. Never split just to increase the count.
- Separate features (`feat`), fixes (`fix`), architecture and restructuring (`refactor`), formatting and visual changes (`style`), optimization (`perf`), tests (`test`), documentation (`docs`), build and packaging (`build`), automation (`ci`), maintenance (`chore`) and reversions (`revert`) when independent. Isolate dependencies, cleanup, security, platform compatibility and newly discovered defects by purpose. Update tests and documentation alongside behavior.
- Use short, specific English Conventional Commits. Add a scope, explanation of why or breaking change notice where useful. Check staged files for unrelated edits, secrets, temporary files and unnecessary build output.
- Use a suitable branch for substantial changes. Respect permissions and branch protections. Before a PR review changes, build status and relevant test results. Preserve the incremental history in review. Avoid unnecessary squash. Rewrite history only on explicit request or when repository policy requires it.

## Working with the engineering plugins

Apply each practice within its scope. Follow the project's own release, compatibility and review rules even when a tool is unavailable.

- **GitHub** · Confirm owner, repository, branch and revision. Read applicable issues, reviews and checks. Link changes to requirement IDs and evidence. Separate local results from remote CI. Never infer permission to publish, merge or change protection from write access.
- **Superpowers** · Select relevant skills first. Clarify material design choices and acceptance criteria before substantial implementation. Plan small verifiable steps. Reproduce bugs and trace the cause before fixing. For behavior changes, run a failing test, make it pass, then refactor. Check review feedback against the source. Run fresh verification and read its output before claiming completion.
- **Ponytail** · Question speculative scope. Reuse local code, then standard library and native capabilities before adding dependencies or custom machinery. Choose the smallest maintainable change that meets the contract. Preserve error handling, security, accessibility and tests. Measure before optimizing.
- **No AI Slop** · Keep the author's voice, vocabulary, uncertainty and meaning. Make minimal edits. Replace generic claims, filler and canned contrasts with concrete behavior, paths and results. Never invent citations, numbers or endorsements. For detection alone, quote the pattern and suggest a fix without rewriting or guessing authorship.
- **Elephant-Goldfish Model** · As builder, capture goals, assumptions, decisions and evidence. As reviewer, check the artifact against requirements with fresh context, looking for counterexamples, omissions and drift. Resolve findings with evidence and repeat affected checks. Distinguish self-review from independent review. When a phased protocol is invoked, respect its explicit checkpoints and approval boundaries.

## Security and evidence

Use the YoungLion security review approach within authorized scope. Trace data across trust boundaries, check permissions, dependency provenance, logs and CI exposure. Use synthetic fixtures, redact sensitive data and report private findings privately. Separate verified impact from hypotheses. Record the affected path, conditions, minimal fix, regression check and remaining risk. Keep credentials and personal data out of examples.
