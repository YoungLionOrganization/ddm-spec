# DDM program roadmap

The eleven phases retain the scope and sequence of the master brief. Work that a mandatory layout depends on must be ready before claiming support for that layout. For example, a block-adaptive PackedDDM reader draws on the encoding work in phase 4. Implementation order and release eligibility are tracked separately.

Dependencies run from a versioned format rule to a reviewed fixture and then to implementation evidence. Database and runtime milestones also depend on stable identity, error and resource-limit contracts.

## Phase 1 — Specification Foundation

- Terminology.
- Logical type model.
- Header grammar.
- Registry grammar.
- ID/LENGTH/VALUE.
- Conditional TYPE usage.
- Root modes.
- Integer representation.
- STRING representation.
- Resource limits.
- Error model.

**Participants:** spec, conformance.

**Acceptance evidence.** Hand-decode a file from offset zero. Record the width source, length unit, offset origin, version and failure behavior for each field. Define enough framing to identify, skip or reject unknown features before consuming their payload.

## Phase 2 — Binary Core

- Safe reader.
- Safe writer.
- Arbitrary-precision INT and UINT.
- Header parser.
- Field Registry.
- StandardDDM.
- Nested collections.
- Binary test vectors.

**Participants:** core, conformance.

**Acceptance evidence.** Decode static fields, signed/unsigned boundaries and nested collections. Include integers beyond 64 bits, empty versus missing values and a truncated nested item. Record bytes consumed and the logical result.

## Phase 3 — Basic Profiles

- SchemaDDM.
- PackedDDM.
- HomogeneousSequence.
- FixedRecordArray.
- ContainerDDM.
- BlobDDM.
- Offset tables.
- Width tables.

**Participants:** core, spec, conformance.

**Acceptance evidence.** Compare logical results across StandardDDM, SchemaDDM and PackedDDM. Publish positive and negative cases for each mandatory layout. Include three-byte widths, a sparse schema record and a width transition between packed blocks.

## Phase 4 — Advanced Encoding

- Dictionary.
- RLE.
- Bit packing.
- Delta.
- Frame-of-reference.
- Block adaptive.
- Sparse encoding.
- Canonical encoding.

**Participants:** core, conformance.

**Acceptance evidence.** Demonstrate lossless decoding for each permitted codec/layout combination. Test malformed dictionary indexes, runs that exceed the advertised count and mismatched block extents. Record canonical equality separately from physical byte equality.

## Phase 5 — Storage Foundation

- Section manager.
- Stable references.
- Lazy access.
- Memory mapping.
- Immutable storage.
- Delta storage.
- Chunking.
- Overflow storage.

**Participants:** core, spec.

**Acceptance evidence.** Relocate a growing value while retaining object identity. Read an older snapshot, follow a lazy reference within its lifetime and compare mapped and buffered reads. Check that a truncated overflow target fails within the owning section.

## Phase 6 — Database Core

- Database catalog.
- Page Manager.
- Record Manager.
- RowPageDDM.
- Buffer Pool.
- Primary index.
- Basic CRUD.

**Participants:** db, core.

**Acceptance evidence.** Create, update, reopen and query records through a catalog and a primary index. Compare the indexed results with a full scan after variable-length growth and page reuse.

## Phase 7 — Transactions

- JournalDDM.
- WAL.
- Recovery.
- Commit.
- Rollback.
- Concurrency control.
- Crash testing.
- Secondary indexes.

**Participants:** db, conformance.

**Acceptance evidence.** Inject process termination across WAL, flush, publication and checkpoint boundaries. Reopen each copy twice. Verify acknowledged commits under the declared durability policy, index consistency, and visibility for concurrent snapshots.

## Phase 8 — Query Engine

- Lexer.
- Parser.
- AST.
- Binder.
- Planner.
- Executor.
- Nested path query.
- Aggregation.
- Joins.
- Explain plans.

**Participants:** db.

**Acceptance evidence.** Execute equivalent indexed and scan plans for the same snapshot. Cover empty groups, null predicates, joins and nested field lookup. Capture the explain output so a result mismatch can be traced to binding, planning or execution.

## Phase 9 — Advanced Storage Engines

- ColumnarDDM.
- Columnar engine.
- KeyValueDDM.
- SortedRunDDM.
- LSM engine.
- GraphDDM.
- TimeSeriesDDM.
- EventDDM.
- TensorDDM.
- SparseDDM.

**Participants:** db, core.

**Acceptance evidence.** For each engine compare against a simple logical reference result. Measure column projection, point lookup, sorted range scan, graph traversal and time-range access on published workloads. Document compaction and storage costs.

## Phase 10 — Runtime

- Function Registry.
- FunctionRef.
- Dependency Registry.
- DDM-IR specification.
- Bytecode verification.
- VM.
- Universal arithmetic.
- Capability model.
- Portable functions.

Account for FunctionRef and runtime metadata in the Phase 1 specification, even if the full execution engine is developed later.

**Participants:** runtime, spec.

**Acceptance evidence.** Verify instructions and dependencies before an explicit invocation. Demonstrate that opening a file carrying a function has no execution side effect. Exercise denied capabilities, invalid branch targets and budget exhaustion.

## Phase 11 — Tooling and Stabilization

- Analyzer.
- Optimizer.
- Converter.
- Validator.
- CLI.
- Performance benchmarks.
- Security audit.
- Cross-platform builds.
- Conformance tests.
- Documentation.

**Participants:** all five repositories.

**Acceptance evidence.** Pin the spec, suite and implementation revisions. Publish platform results, compatibility claims, measured performance and known gaps per component. Track specification-only items, extension points and implemented features separately.

## Reporting progress

At closure, link the exact rule, implementation commit, fixture revision and result. Record outstanding work and the next dependent milestone. A benchmark entry includes hardware, data distribution, measured operation and memory footprint. A support claim cites the exact profile and version.
