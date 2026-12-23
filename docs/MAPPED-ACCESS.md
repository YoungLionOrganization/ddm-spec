# DDM-02-S · Mapped access contract v1

This storage and API contract applies to the [1.0 candidate](../BOOTSTRAP-DRAFT.md)
and [1.1 development format](../FORMAT-1.1.md). It applies the approved
[Reader access decision](../DECISIONS.md) and architecture 10.4.1–4.
Mapping changes no wire bytes or version negotiation. Older readers see
the same files. Case names refer to ddm-conformance tools/mapped_cases.py.

| Cases | Input and expected behavior |
|---|---|
| M-retain, M-fallback, M-failure | Feature envelope 0201 in the independent 27-byte vector retains AA BB at 24 after close. Map only checked contiguous stable bytes. For transformed values authenticate and decode first. An unavailable or denied map may use a budgeted copy. No native alignment assumption. |
| M-empty, M-cross, M-large, M-range | At EOF zero bytes succeed, one fails truncated_input. 11 22 across offset 65536 and 33 at 2^32+17 are unchanged by copying or window turnover. Account live windows and copies through the last owner. |
| M-budget, M-cancel, M-short | Deny unaffordable retention, respect cancellation and report IO error on a short file read. Never truncate or modify a live mapping. Require immutable backing and a stable directory. After external in-place change discard handles without dereferencing and reopen. Test short reads only on buffered handles. |
| M-types | Read little-endian INT FF FF FF as −1 and nine-byte UINT 00×8 01 as 2^64. Narrowing fails. In 1.1 preserve DECIMAL coefficient and exponent widths and binary32/64 FLOAT bits including signed zero. Reject malformed extents and unsupported widths. |
| M-create, M-abort, M-retry | Existing destination stays AA BB with destination_exists by default. Fresh publication validates before visibility. Resize or move invalidates borrowed mutable spans. Abort discards private bytes. Failed validation or staging leaves AA BB and permits retry. Commit or abort ends the edit. |
| M-conditional, M-race | Compare original identity and bytes under coordination through replacement. Of two writers of CC BB and DD BB from AA BB, one wins and the other conflicts. Same-size same-time mutation conflicts. Require cooperating writers on a local filesystem with directory locking. Without this guarantee report unsupported_feature. No guarantee against uncooperative path swaps. |
| M-old, M-new, M-explicit | Explicit replacement may overwrite AA BB with CC BB. An old retained view stays AA BB. A newly opened reader sees CC BB. Never mutate the published inode in place. Pre-rename write, flush or replacement failure leaves the original and cleans staging. A failed post-rename directory sync means visible CC BB with durability_uncertain. Unsupported durable commits fail before publication. |

The case-specific window size, coordination strategy and numeric error
representation are implementation choices. No persistent revision scheme,
new feature ID or wire approval is proposed. WD-007 remains open.

## Reconciliation

The [independent oracle](https://github.com/YoungLionOrganization/ddm-conformance/blob/075b2ba/tools/mapped_cases.py)
and its C++ adapter matched the examples above on Linux with core
`6df3a1a`, corpus `075b2ba` and this table at `b4b2048`. From the corpus
run `python3 -B tools/mapped_cases.py ADAPTER CORE_SHA CORPUS_SHA /tmp/mapped.json`
with the full build revisions. Both the normal and mapping-disabled builds
passed all 19 cases in both requested modes. M-types used coefficient
123, exponent −2 and binary32 negative zero 80000000. The observed
conditional behavior requires cooperating local writers. Windows has no
conditional commit or explicit directory durability guarantee in this API.
The API's existing publish operation remains reusable. The new commit
operation ends its edit on visible success. The spec reference check is
`python3 tools/sync_roadmap_refs.py --check`. This is a self-review of
examples, without approval of any new format.
