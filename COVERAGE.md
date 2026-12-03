# Requirement coverage and evidence index

Section numbers follow the [complete English brief](SOURCE.md). The first repository in each row coordinates documentation for that topic. The evidence column identifies a review or test target. Completion requires a linked result at a specific revision.

| Section | Requirement | Repositories | Evidence to collect |
|---|---|---|---|
| 1 | Project purpose and vision | ddm-spec | Portability and deployment goals mapped to measurable behaviors. |
| 2 | Project scope | ddm-spec | A component owner and status for every deliverable. |
| 3 | Architectural invariants | ddm-spec | Trace fixed, inferred and dynamic metadata on the same record. |
| 4 | Conceptual layers of DDM | ddm-spec | Assign each option to its type, encoding, layout, semantics or access layer. |
| 5 | Universal DDM Type System | ddm-spec, ddm-core | Boundary values, canonical forms and equality across physical widths. |
| 6 | Universal DDM File Header | ddm-spec, ddm-core | Hand-annotated bootstrap, extension and truncation cases. |
| 7 | Registry System | ddm-spec, ddm-core | Scope collision, shadowing and unresolved reference cases. |
| 8 | StandardDDM root modes | ddm-spec, ddm-core | Field, list and mixed roots with a bounded nested child. |
| 9 | Complete StandardDDM binary example | ddm-core, ddm-conformance | Independent decode of the complete 61-byte example. |
| 10 | List encodings in detail | ddm-core | Homogeneous offsets, repeated offsets and heterogeneous discriminators. |
| 11 | DDM Schema System | ddm-core | Read a current schema and a previous revision against their respective layouts. |
| 12 | Variable-length data storage | ddm-core | Compare inline, offset, capacity, overflow and chunked representations. |
| 13 | DDM Encoding Registry | ddm-spec, ddm-core | Check codec parameters and reject an incompatible input type. |
| 14 | DDM Physical Profiles | ddm-spec | Versioned profile table with explicit mandatory layouts. |
| 15 | StandardDDM | ddm-core | Decode all field modes and preserve an unknown optional field. |
| 16 | SchemaDDM | ddm-core | Resolve fixed-prefix and variable-tail addresses across record versions. |
| 17 | PackedDDM | ddm-core | Cross a block width boundary and address a fixed record by index. |
| 18 | RowPageDDM | ddm-db | Reopen a page and resolve a moved record by its stable slot. |
| 19 | ColumnarDDM | ddm-db, ddm-conformance | Project columns and verify validity and offset tables against row results. |
| 20 | KeyValueDDM | ddm-db | Compare lookup, update and deletion against a reference map. |
| 21 | IndexDDM | ddm-db | Rebuild from authoritative data and compare each key and target. |
| 22 | SortedRunDDM | ddm-db | Merge runs with overlapping keys and verify tombstone handling. |
| 23 | JournalDDM | ddm-db | Replay valid records and handle a truncated log tail. |
| 24 | EventDDM | ddm-db | Read an event range with defined order and validate segment boundaries. |
| 25 | GraphDDM | ddm-db | Traverse shared and cyclic edges with identity preserved. |
| 26 | ImmutableDDM | ddm-core | Read a previous immutable root after publishing the next root. |
| 27 | DeltaDDM | ddm-core | Reconstruct a target revision from its base and reject an incompatible base. |
| 28 | LazyDDM | ddm-core | Read a selected value within its byte and resource budgets. |
| 29 | MappedDDM | ddm-core | Validate mapping lifetime and alignment before direct access. |
| 30 | BlobDDM | ddm-core | Read a range spanning adjacent chunks and detect a missing chunk. |
| 31 | SparseDDM | ddm-db | Validate coordinates, duplicates and default values in a sparse structure. |
| 32 | TimeSeriesDDM | ddm-db | Reconstruct timestamps across block boundaries and query a time range. |
| 33 | TensorDDM | ddm-db | Validate shape, strides and payload extent for a multidimensional view. |
| 34 | ContainerDDM | ddm-spec, ddm-core | Resolve a cross-section reference after relocating a section. |
| 35 | Distinguishing profiles, storage semantics, and access policies | ddm-spec | Classify a composed preset and validate each constituent rule. |
| 36 | Managing metadata and VALUE overflow | ddm-core, ddm-conformance | Cross a payload width boundary and a separate metadata width boundary. |
| 37 | DDM Function System | ddm-runtime | Inspect a reference and resolve closure captures only under explicit invocation. |
| 38 | DDM-IR and Runtime | ddm-runtime | Check malformed IR, denied capabilities and budget exhaustion. |
| 39 | DDM Compression, Encryption, and Integrity | ddm-spec, ddm-core, ddm-conformance | Verify integrity failure, transform ordering and decompression limits. |
| 40 | Canonical Encoding | ddm-spec, ddm-core, ddm-conformance | Compare equivalent logical values across differing physical encodings. |
| 41 | DDM Optimizer | ddm-core | Compare cost estimates with measured outputs on stated workloads. |
| 42 | DDM Analyzer, Validator, and Converter | ddm-core | Preserve unknown fields during conversion and explain validation failures. |
| 43 | DDM Database Engine — Overall vision | ddm-db | Exercise the database lifecycle from creation through durable reopen. |
| 44 | Database Catalog | ddm-db | Resolve table, schema revision, storage root and index after reopening. |
| 45 | DDM DB storage engines | ddm-db | Show equivalent logical results through different physical engines. |
| 46 | Page Manager | ddm-db | Validate page bounds, free-space tracking and allocation reuse. |
| 47 | Record Manager | ddm-db | Resolve stable identity across update, relocation and deletion. |
| 48 | Buffer Pool and Cache | ddm-db | Evict a dirty page only under the declared WAL and pinning rules. |
| 49 | Transaction System | ddm-db | Test commit, rollback and visibility against a declared isolation policy. |
| 50 | WAL and Recovery | ddm-db, ddm-conformance | Interrupt WAL and checkpoint publication, then recover twice. |
| 51 | MVCC and Concurrency | ddm-db, ddm-conformance | Read old and new snapshots across concurrent updates. |
| 52 | DDM DB Index Engine | ddm-db | Compare indexed results with full scans after updates and recovery. |
| 53 | DDM Query Language | ddm-db | Specify query results for nulls, ordering and type conversions. |
| 54 | Query Parser, Binder, and Planner | ddm-db | Bind a field to a schema and compare alternative legal plans. |
| 55 | Query Executor | ddm-db | Compare filtered, joined and aggregated results with a reference dataset. |
| 56 | Database constraints and schema evolution | ddm-db | Validate old and new rows during a schema or constraint transition. |
| 57 | Database file organization | ddm-db | Reopen each supported file organization using its catalog and roots. |
| 58 | Database maintenance | ddm-db | Interrupt maintenance and verify a previously published root is recoverable. |
| 59 | Performance goals | ddm-conformance | Record workload, hardware, data distribution, latency, throughput and memory. |
| 60 | Security and safe binary parsing | ddm-core, ddm-runtime, ddm-conformance | Exercise hostile counts, offsets, nesting and decompression budgets. |
| 61 | Error model | ddm-core, ddm-runtime, ddm-conformance | Record deterministic error class, location and ownership of partial output. |
| 62 | Compatibility and versioning | ddm-spec, ddm-runtime, ddm-conformance | Test old/new reader pairs with optional and required extensions. |
| 63 | Proposed project organization | ddm-spec | Assign component boundaries and cross-repository dependencies. |
| 64 | Test strategy | ddm-conformance | Pin positive, negative, cross-platform and recovery evidence to revisions. |
| 65 | CLI tools | ddm-core | Capture CLI inputs, diagnostics, output artifacts and exit behavior. |
| 66 | Development phases | ddm-spec | Publish dependency and exit evidence for each of the eleven phases. |
| 67 | Engineering standards | ddm-spec | Review incremental commits, build reproducibility and portability. |
| 68 | Specification writing rules | ddm-spec | Describe every binary field with width, unit, offset base and validation. |
| 69 | Assessing architectural decisions | ddm-spec | Resolve or explicitly track each of the seventeen architecture questions. |
| 70 | Final deliverables | ddm-conformance | Link each actual component status to test or specification evidence. |
| 71 | DDM's core design manifesto | ddm-spec | Review a proposed new feature against all twenty design principles. |
