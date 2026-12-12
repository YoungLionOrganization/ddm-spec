# Open wire and engineering decisions — shared WD register

Inherited from [ddm-core](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/docs/WIRE-DECISIONS-OPEN.md) on 2026-12-08. All 43 OPEN. Spec owns wire rules; private RAM and measured evidence belong to core/conformance. IDs never renumbered. Keep resolved history and link authoritative decisions; no speculative allocation.

| ID | Decision | Spec requirement | Core requirement | Closure requirement | Status |
| --- | --- | --- | --- | --- | --- |
| WD-001 | Metadata widths greater than 8 bytes | 2.1, 16.1.1 | 2.1.4, 2.1.7 | Extended magnitude framing, checked host narrowing, allocation limits and legacy vectors; logical INT/UINT already independent of native width. | OPEN |
| WD-002 | Bootstrap/header extent beyond 65535 bytes | 2.2, 16.1.2 | 2.2.5 | Versioned bootstrap, header discovery and bounds; do not reinterpret current 16-byte prefix. | OPEN |
| WD-003 | Extended profile ID, profile version and root options | 2.2, 16.1.3 | 2.2.5, 2.2.6 | Separate identifier namespace, required/optional capabilities and version negotiation. | OPEN |
| WD-004 | Section directory placement, inheritance and extension discovery | 2.2,9.1, 16.1.4 | 2.2.5–2.2.8, 9.1.6 | Explicit offset origin, width scope, compatibility and skipping rules. | OPEN |
| WD-005 | Registry scope and inheritance wire grammar | 4.1, 16.1.5 | 4.1.5 | File/section/schema/nested scope linkage, precedence, override and cycle rejection. | OPEN |
| WD-006 | Persistent registry identity, aliases and retirement | 4.1, 16.1.6 | 4.1.6–4.1.7 | Stable namespaces, ID non-reuse, migration and explicit remapping. | OPEN |
| WD-007 | Stable Object Identity and relocation | 4.3,9.1, 16.1.7 | 4.3.3–4.3.6, 9.1.5 | Object identity and generation independent of physical location; define stale/dangling references. | OPEN |
| WD-008 | Cross-container and external reference grammar | 4.3, 16.1.8 | 4.3.4, 4.3.7 | Stable target identity, version/hash and explicit bounded resolver, no automatic IO. | OPEN |
| WD-009 | Persisted growth policies and overflow/segment grammar | 4.2,5.2,7.1, 16.1.9 | 4.2.4, 5.2.4–5.2.5, 7.1.8 | STRICT, value/block/schema growth, relocate, overflow and new segment semantics; exact policy identifiers remain proposals. | OPEN |
| WD-010 | FLOAT arithmetic, canonical NaN and extended precision | 3.1, 16.1.10 | 3.1.7, 3.1.9 | Width/precision/rounding, equality and order; version alternative encodings; preserve existing binary32/64. | OPEN |
| WD-011 | Cross-registry canonical compound identity | 3.2,4.3, 16.1.11 | 3.2.4–3.2.5 | Stable field/custom/ref identity; distinct physical, logical, numeric equality; composite keys and SET uniqueness. | OPEN |
| WD-012 | Persistent semantic delta | 10.2, 16.1.12 | 10.2.5–10.2.8 | Versioned typed paths, guards, operations, conflicts, atomic application and compatibility. | OPEN |
| WD-013 | General encoding registry and composition | 5.1,12.1, 16.1.13 | 5.1.3–5.1.8, 12.1.3–12.1.4 | Encoding descriptors, bit order, width table, signed/wide bitpack, FOR, deltas and ordered transforms; exact length and budget checks. | OPEN |
| WD-014 | General integrity and digital signature framing | 12.1, 16.1.14 | 12.1.6–12.1.7 | Versioned covered bytes, physical vs logical canonical signatures, trust/provider policy and independent vectors. | OPEN |
| WD-015 | RowPageDDM grammar | 11.1, 16.1.15 | 11.1 | Page/slot/generation/overflow, compaction and recovery contract. | OPEN |
| WD-016 | ColumnarDDM grammar | 11.2, 16.1.16 | 11.2 | Row group/column descriptors, null/presence/offset framing, schema inference and independent full-file example. | OPEN |
| WD-017 | KeyValueDDM grammar | 11.3, 16.1.17 | 11.3 | Key identity, comparator, index, collision and tombstone semantics. | OPEN |
| WD-018 | IndexDDM grammar | 11.4, 16.1.18 | 11.4 | Node/bucket and target identity, source generation, exact validation. | OPEN |
| WD-019 | SortedRunDDM grammar | 11.5, 16.1.19 | 11.5 | Run/block/restart/index, ordering and tombstones. | OPEN |
| WD-020 | JournalDDM grammar | 11.6, 16.1.20 | 11.6 | Record/sequence/checksum, committed prefix, explicit recovery mode. | OPEN |
| WD-021 | EventDDM grammar | 11.7, 16.1.21 | 11.7 | Event identity, ordering, timestamp and replay semantics. | OPEN |
| WD-022 | GraphDDM grammar | 11.8, 16.1.22 | 11.8 | Stable vertices/edges, adjacency, cycles and properties. | OPEN |
| WD-023 | SparseDDM grammar | 11.9, 16.1.23 | 11.9 | Shape, coordinate/index order, duplicate and implicit-default semantics. | OPEN |
| WD-024 | TimeSeriesDDM grammar | 11.10, 16.1.24 | 11.10 | Time base, sample schema, delta/restart and late-arrival policy. | OPEN |
| WD-025 | TensorDDM grammar | 11.11, 16.1.25 | 11.11 | Shape/order/stride, tiles, sparse/null semantics and safe bounds. | OPEN |
| WD-026 | Temporal/extended scalar and dynamic descriptor contexts | 3.1,3.2, 16.1.26 | 3.1.8, 3.1.10 | Units/epoch, supported payload types, legal DYNAMIC locations; independent empty descriptor checks. | OPEN |
| WD-027 | Persistent schema policies and mixed physical layouts | 4.2,7.1, 16.1.27 | 4.2.4–4.2.8, 7.1.9 | Logical vs layout identities, constraints, mixed layouts, migration/remapping. | OPEN |
| WD-028 | Snapshot catalog/retention/GC and delta catalogs | 10.1,10.2, 16.1.28 | 10.1.4–10.1.7, 10.2.7 | Durable roots, reader pins, reachability and chain identity. | OPEN |
| WD-029 | Authenticated reuse, key rotation and Blob chunk mutation | 10.5,12.1, 16.1.29 | 10.5.4–10.5.6, 12.1.5 | Define authenticated scope, fresh nonces and safe reuse after placement changes. | OPEN |
| WD-030 | Function/closure and inert metadata grammar | 15.1, 16.1.30 | 15.1 | Function and dependency identity, signature, captured values and no implicit execution. | OPEN |
| WD-031 | Built-in COLOR logical type candidate 0x0A | 3.3, 16.1.31 | 3.3.1 | Check allocation with ddm-spec; distinct ColorFormat IDs; required feature/version, legacy unknown-type behavior. | OPEN |
| WD-032 | COLOR type-aware interpretation of existing LEN slot | 3.3, 16.1.32 | 3.3.2 | Owner clarified: preserve existing slot position and full LENGTH_WIDTH; no added format field or physical layout. COLOR interprets it as Format ID; width derived from descriptor. Structural lengths unchanged. Review existing feature/version negotiation, dynamic wrappers, fixed/offset contexts, skipping and unknown-format safety before activation. | OPEN |
| WD-033 | COLOR format, color-space and alpha semantics | 3.3, 16.1.33 | 3.3.3, 3.3.6 | Versioned component order, packed bits, sample kind, transfer function, primaries, reference white, profile, alpha, rounding/gamut policy; independent vectors. | OPEN |
| WD-034 | COLOR packed RAM representation independent of wire profile | 3.3,14.2, 16.1.34 | 3.3.4–3.3.8 | All formats mixed, bit-exact lossless storage, blocked packed arena with O(1)-in-N indexed access, shared descriptors, tag/checkpoint alternatives, ordinary generic value API, mutation and measured cost; no mandatory object/offset per element or memory layout persisted to wire. | OPEN |
| WD-035 | Expanded COLOR descriptor semantics and registry evolution | 3.3, 16.1.35 | 3.3.9 | Review candidate formats, fixed width, stable allocation, accepted raw bit patterns, profile/context representation and unsupported combinations. No new physical field. | OPEN |
| WD-036 | COLOR RAM planner policy and lookup/lifecycle evidence | 3.3,14.2, 16.1.36 | 3.3.10–3.3.11 | Review private block modes, global/local tag costs, memory ceilings, generic API, copy-on-write and reproducible benchmarks. Do not persist RAM metadata. | OPEN |
| WD-037 | UUID logical type allocation, RFC octet order and wire activation | 3.4, 16.1.37 | 3.4.1–3.4.2 | Candidate 0x0B; actual LEN=16, existing framing, exact RFC bytes, variant/version inspection, unknown layout and key/canonical contract; independent fixtures. | OPEN |
| WD-038 | UUID generation and optional providers | 3.4, 16.1.38 | 3.4.3 | Explicit secure entropy/clock, v4/v7 policy, legacy/name-based compatibility, privacy and failure semantics; storage independent. | OPEN |
| WD-039 | UUID packed RAM and exact compression modes | 3.4,14.2, 16.1.39 | 3.4.4–3.4.5 | Fixed stride, optional exact dictionary/prefix/constant bits, no extra version tags or wire metadata; verify memory and public API latency. | OPEN |
| WD-040 | GRADIENT allocation and existing-framing payload grammar | 3.5, 16.1.40 | 3.5.1 | Candidate 0x0C, actual LEN, existing typed tuple/list body, resolved COLOR slot semantics, context/profile compatibility and version gate. | OPEN |
| WD-041 | GRADIENT geometry, stops, spread, interpolation and hints | 3.5, 16.1.41 | 3.5.2 | Review candidate mode IDs and exact numeric positions, duplicate edges, coordinate domains, hints, profile context and extension scope. | OPEN |
| WD-042 | GRADIENT evaluation, generic API and identity | 3.5, 16.1.42 | 3.5.3 | Explicit sampling, output precision and loss policy, alpha/hue/color-space, spatial degeneracies and typed canonical/key contract. No implicit evaluation. | OPEN |
| WD-043 | GRADIENT packed RAM, shared ramps and conformance | 3.5,14.2, 16.1.43 | 3.5.4–3.5.5 | Flat exact stops, general numeric/COLOR arenas, compact range indexes, shared immutable ramps, cache/lifecycle and reproducible performance; no RAM metadata on wire. | OPEN |

## Owner-approved directions, not activation

COLOR candidate 0x0A reuses the full existing per-value LEN slot as format ID, no extra field or layout; actual extent from descriptor, zero bytes retained. UUID candidate 0x0B actual LEN=16 and RFC octet order. GRADIENT candidate 0x0C actual outer LEN and exact ordered typed stops. Existing 1.0/1.1 meanings unchanged; version/feature negotiation and exact context grammar remain open. Private RAM never defines wire layout. No other new logical type proposals added.

Closure: WD ID, owner/date, alternatives, status, version/profile/context, exact field order/width/units/offset origin/bounds, unknown required/optional policy, old/new compatibility, independent positive/malformed vectors, governing spec revision, core/conformance pins and report, remaining implementation or non-wire work.

## WD-010 · FLOAT operations (open proposal, 3.1.6 and 16.1.10)

[DDM 1.1](../FORMAT-1.1.md#additional-scalar-values) retains type 04 and
four or eight little-endian bytes. A raw read preserves every bit. Canonical
identity widens to binary64, merges both zeros and uses 0x7ff8000000000000
for all NaNs. Numeric comparison treats NaNs as unordered and zeros as equal.
Canonical byte ordering remains lexicographic. No change to 1.0 readers.

Core 3.1.7 proposes local arithmetic in the wider input format. Round once,
nearest with ties to even, reporting lost precision, or reject loss in exact
mode. Check mathematical overflow before rounding. Preserve gradual underflow.
Reject signalling NaNs and invalid operations, propagate the first quiet NaN
otherwise, and distinguish finite nonzero division by zero from 0/0. Explicit
conversion preserves the sign and high fraction bits of NaNs and reports
discarded nonzero bits. Preserve at least one payload bit on signalling NaNs.

These operations do not change serialized data automatically. Independent
vectors, implementation evidence and a reviewed decision are pending.

### Core 3.1.7.4 · Alternatives reviewed for the 1.1 draft

The following candidate layouts all assume little-endian storage. Precision
counts the leading bit of normal numbers. Exponents are unbiased normal ranges.

| Candidate | Sign / exponent / fraction | Precision | Exponents | Decision |
| --- | --- | --- | --- | --- |
| binary16 | 1 / 5 / 10 | 11 | −14 to 15 | Defer. Narrow range and 9 NaN payload bits. |
| bfloat16 | 1 / 8 / 7 | 8 | −126 to 127 | Defer. Shares the two-byte extent, retains only 6 NaN payload bits. |
| binary128 | 1 / 15 / 112 | 113 | −16382 to 16383 | Defer. 111 NaN payload bits and finite values can exceed binary64 canonical capacity. |
| Variable precision | Explicit sign, exponent and bounded significand | Negotiated | Negotiated | Defer. Requires separate special-value and NaN payload grammar plus bit and work budgets. |

A two-byte length cannot select between the first two formats. Widening
either to binary32 is exact for finite values. Narrowing can lose payload,
range or precision. A binary128 or variable-precision implementation would
also need a reviewed rounding policy and canonical identity for values that
cannot be widened to binary64. Reject unbounded sizes before allocation.

Keep 1.1 readers rejecting two- and sixteen-byte FLOATs. Preserve four- and
eight-byte meanings even when an alternative could fit. Require a versioned
grammar or required feature understood before payload decoding, explicit
format selection, legacy rejection tests and independent vectors before
activation. This assessment allocates no identifiers and leaves WD-010 open.
