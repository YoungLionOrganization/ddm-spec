# DDM-01-S · Bounded lookup examples

[Reader access](../DECISIONS.md) is owner-approved for the first reader.
The examples apply that decision to the [1.0 candidate](../BOOTSTRAP-DRAFT.md)
and [1.1 development grammar](../FORMAT-1.1.md), which retains the earlier
framing except where extended. These are candidate API observations from
[DDM-01-C](https://github.com/YoungLionOrganization/ddm-conformance/blob/60f490e/tools/lazy_cases.py).
Neither version gains new bytes, identifiers or error codes.

| Requirement and governing text | Observable result | Independent cases |
|---|---|---|
| 10.3.1 · Reader access, 1.0 Standard fields | Field 1 yields STRING Ali through byte 49. Selecting field 3 or validating the file detects invalid UTF-8 at 60. A successful lookup establishes only the selected path. | LA-early, LA-later, LA-full |
| 10.3.1 · 1.1 nested values, 1.0 fixed records | Zero-based lookup returns the same typed leaf as eager decoding of valid data. Skip siblings within their bounds. A selected child crossing its parent fails even with following file bytes. A missing ordinal is absent. | LA-list, LA-overrun, LA-record, LA-row, LA-end |
| 10.3.2 · Reader access and 1.1 BlobDDM | Verify affected chunks before exposure. An empty range at the end succeeds. Bound reads, optional prefetch, decoding and retained memory. Stop on exhaustion before the denied operation. | LA-blob, LA-empty, LA-budget |
| 10.3.2 · Access policy (architecture review question 6), both versions | Keep immutable source storage alive while borrowed, or own a copy. Eviction leaves retained views usable. Clearing permits a cold read. Never reuse a resolution across different source or authorization contexts. | LA-warm, LA-evict, LA-clear, LA-context, LA-schema |
| 10.3.3 · 1.0 Container and Section-root references | The specific section-root paragraph qualifies the earlier general reservation about cross-section references. Resolve REF_WIDTH in the immediate container only. Missing targets fail. One explicit hop may return to an earlier root. Full validation checks IDs without following cycles. Opening a target does not validate later values. | LA-ref, LA-missing, LA-cycle |

Treating lookup as full validation would either reject readable early values
or hide later corruption. Existing readers can continue using separate
validation. The trace limits, stale-context error, cache policy and reference
step budget are test choices. They do not prescribe internal layout or
universal API names. [WD-007 and WD-008](OPEN-WIRE-DECISIONS.md) remain open
for persistent generations and external references. Neither a stale handle
nor an unresolved ID authorizes external I/O. No proposal here changes how
older readers interpret a file or approves a grammar.
