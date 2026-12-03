# Architecture decision report

## Release decisions

| Subject | Standing | Consequence and evidence |
|---|---|---|
| First reader release | Owner-approved | StandardDDM, SchemaDDM and PackedDDM are jointly mandatory. Publish a result for each profile. A reader claiming only a subset needs to identify that subset. |
| Layout coverage | Owner-approved | Every layout listed for those three profiles belongs in the first reader suite. Include block-adaptive packed sequences, sparse optional schema records and overflow-dependent layouts. |
| Mixed-profile files | Owner-approved | The initial reader claim includes a ContainerDDM file carrying all three required profiles with local widths and registries and cross-section references. |
| Reader access | Owner-approved | Open file and memory sources without reading all value bytes. Read fields and elements on demand and expose whole-document validation separately. |
| Bootstrap and identifier allocations | Draft | Evaluate the 16-byte prefix against extended profile IDs, feature negotiation, directory discovery and large headers. Freeze numeric assignments alongside versioned vectors. |
| v0.1.0 writer scope | Owner-approved | The existing byte-level BinaryWriter remains available. The first release claim covers document reading. |

## Responses to the architecture review in section 69

These are engineering conclusions and proposals, except where the brief or the owner has already established the rule.

| Review question | Engineering consequence |
|---|---|
| 1. Which constraints are fixed? | Separate logical type from storage width. Derive type and size from context where possible. Guarantee recoverable boundaries, explicit overflow handling, portable references and explicit execution. See section 71 for all twenty principles. |
| 2. Which details remain proposals? | Numeric IDs, bootstrap offsets, canonical NaN/decimal rules, directory placement and the stable error vocabulary need a published version and fixtures before other implementations depend on them. |
| 3. Where is metadata repeated? | Remove the per-field type when a registry fixes it. Put a homogeneous element type in its parent descriptor. Omit per-element length when width is fixed. Retain a discriminator where the value can have multiple types. |
| 4. Which choices describe physical layout? | A packed run describes adjacent elements. A row page describes slots and records. A column group describes per-column regions. Each yields a different addressing rule for the same logical value. |
| 5. Which describe storage semantics? | Immutability, snapshots, deltas and append behavior constrain which revisions may change and how to reconstruct a view. Document consistency separately from byte layout. |
| 6. Which describe access policy? | Lazy resolution and memory mapping govern how and when to access data. A mapped compressed section may still require bounded decoding into owned memory. |
| 7. Which are reusable encodings? | Offset tables, fixed widths, dictionaries, delta coding, run lengths and bit packing can be shared when a descriptor specifies their parameters and prerequisites. |
| 8. Which examples need framing? | The 61-byte file uses an illustrative registry grammar. The 64-byte column example begins at its local header. A container embedding either needs a section extent and an explicit offset origin. |
| 9. What can registries share? | A common bounded entry envelope, version lookup and duplicate detection are implementation candidates. Validate each registry's payload against its own grammar. |
| 10. What needs a separate namespace? | Field, type, schema, profile, function and object IDs name different things. For scoped IDs, identity includes the scope as well as the number. Moving a record must preserve reference resolution. |
| 11. What complexity can wait? | An optimizing VM, distributed external resolution and cost-based selection of advanced engines can evolve after their inputs and extension points have a stable contract. The approved reader floor still includes every required layout. |
| 12. What needs early specification? | Width scope, root boundaries, integer representation, string lengths, field/type lookup, unknown features, resource limits and error outcomes determine whether two readers agree. |
| 13. What can be implemented later? | WAL recovery, query planning, columnar execution and IR execution have dedicated roadmap milestones. Reserve the metadata needed to carry them without triggering execution when opening a file. |
| 14. When is conversion lossless? | Verify logical type/value, null versus missing, exact integer/decimal precision, meaningful order, object identity and opaque extension preservation. If the destination cannot encode a required distinction, report it before publishing output. |
| 15. Which combinations fail? | Reject a negative value in a UINT field, a fixed-width payload that overflows its slot without a growth policy, and a homogeneous layout whose elements violate its declared type. A direct mapped view also needs a compatible untransformed representation. |
| 16. What threatens safe compatibility? | Nested bounds, offset arithmetic, unbounded decompression and executable metadata need independent checks. A length-delimited unknown optional section can be skipped. An unknown required feature prevents a successful decode claim. |
| 17. What evidence demonstrates conformance? | Require independently checked valid and invalid files, boundary integers beyond machine width, nested scopes, nullable and absent values, all mandatory profile layouts and version-skew cases. Keep database crash evidence and runtime execution evidence separately identifiable. |

## Changing an existing decision

Record the source section, alternatives considered, decision owner, rationale and affected versions. Describe behavior for both an old reader opening new data and a new reader opening old data. Link the superseded decision, affected repositories and acceptance case. A draft example becomes a stable wire rule only when its grammar and compatibility behavior have been reviewed together.
