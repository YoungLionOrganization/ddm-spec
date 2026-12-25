# DDM Specification — Master Architecture and Normative Rule Development Contract

> Audit baseline: `54794b8c401d15a8049cd33d59e1c215915940d66041fa10e52fe4c601215eaf` (2026-12-08). Core `b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28`; conformance `1bb6d6289663c4ead147676347944ace490ae85e0de32af05a6b476f18b1d9f1`. Architecture contract, NOT a ratified wire release.

## How to use this document

Read this shared preamble once, then choose numbered requirements from [ROADMAP.md](ROADMAP.md) and fetch only the linked line ranges, necessary ancestors and governing grammar. [DECISIONS.md](DECISIONS.md) records approved scope and engineering decisions; [open wire decisions](docs/OPEN-WIRE-DECISIONS.md) preserves stable WD IDs. [SOURCE.md](SOURCE.md) is the complete historical 71-section brief, [DESIGN.md](DESIGN.md) expanded historical design, [COVERAGE.md](COVERAGE.md) original ownership and [ROADMAP-PROGRAM.md](ROADMAP-PROGRAM.md) eleven program phases. Existing candidate grammar documents remain unchanged. Cross-repository links pin the inspected revisions; inspect updated decisions when authoring a new rule.

## Authority and status model

Approved versioned grammar and explicit owner-approved decisions govern. Historical SOURCE and draft examples are not normative allocations; core code is not a wire authority. Independent reviewed fixtures verify a rule, not create one by matching implementation output. Distinguish OWNER_APPROVED_DIRECTION, DOCUMENTED_DRAFT, OPEN, RATIFIED_RULE, REVIEWED_FIXTURE, IMPLEMENTED, EXECUTED and RELEASED. Checked inventory/definition tasks certify only the named baseline artifact or mapping. Do not claim new approval or conformance.

## Architecture model

```text
Logical type / value identity
  -> registry / schema / descriptor context
  -> encoding / physical profile grammar (versioned)
  -> storage semantics / references / transforms / access policy
  -> bounded bytes and portable interoperability
  -> independent expected vectors -> implementation -> observed review
```

Profiles, storage semantics, encodings and access policies are orthogonal. Spec owns wire and interoperability; core owns implementation, private RAM, APIs and tools; conformance owns independent fixtures and observed reports; DB owns transaction/query/recovery; runtime owns verifier and explicit invocation.

### Invariants

- One INT and one UINT regardless of width; no repeated TYPE when resolved by context; no per-value LENLEN. Actual value extent always recoverable. Metadata widths independently 1–8 bytes in current draft; no silent overflow/truncation or native ABI.
- Preserve NULL, MISSING, empty, zero, false, order, exact required bits, stable identity and safely bounded opaque optional bytes. Raw, typed logical, canonical, numeric and perceptual identity are different.
- COLOR candidate 0x0A: only resolved COLOR interprets the full existing per-value LENGTH_WIDTH slot as format selector. No new field/FORMAT_WIDTH or physical layout. Actual width from validated descriptor; other/structural LEN unchanged. Exact zero channel bytes retained. UUID candidate 0x0B: true LEN=16, RFC octet order. GRADIENT candidate 0x0C: true outer LEN, exact ordered typed stops and candidate tuple/list payload. Owner approved directions, not wire activation; allocation/version/dynamic/fixed contexts require reviewed rules. Existing 1.0/1.1 meanings unchanged.
- Private RAM optimization must preserve raw source format/context/bytes and ordinary API; no RAM tags, offsets, palettes, checkpoints or cache serialized merely because used in memory.
- Required unknown feature rejects before interpreting unsupported framing. Unknown optional preservation requires independently recoverable extent. No implicit execution, external IO, unverified plaintext or unbounded allocation/decompression. Safe publication.
- First reader approved scope includes StandardDDM/SchemaDDM/PackedDDM all layouts and mixed Container, on-demand access and separate validation. Existing byte-level writer allowed; broader writer and current nine-profile release evidence separate. DB/runtime and future profiles require independent approval and evidence.

## Baseline inventory

Current BOOTSTRAP-DRAFT.md is 1.0 candidate; FORMAT-1.1.md is development grammar; SCHEMA-CATALOG-1.md and IMMUTABLE-STORAGE.md describe auxiliary formats. DECISIONS.md contains owner-approved scope and draft choices. Companion corpus at pinned baseline contains 42 candidate base vectors, 126 scenario definitions and 252 assertion records, not a pass count. All 43 inherited WD decisions remain OPEN. This work covers 20 profiles, 71 source sections and 11 program phases. No new wire activation, independent fixture approval, implementation test or release is claimed.

## 1. Governance and program delivery

Independent specification requirements and evidence gates.

### 1.1. Authority, allocations and decisions

Spec owns language-independent meaning of bytes; core owns private algorithms and APIs; conformance owns independent expected and observed evidence; db and runtime own separate semantics.

#### 1.1.1. Document repository ownership

README.md and COVERAGE.md distinguish five component responsibilities.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 1.1.2. Record approved first reader scope

DECISIONS.md: every StandardDDM, SchemaDDM and PackedDDM layout, mixed Container carrying all three, on-demand access and separate full validation.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 1.1.3. Define normative status lifecycle

Historical brief, proposal, owner-approved direction, documented draft, ratified grammar, reviewed fixture, implementation, executed evidence and release are separate states.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.1.4. Define stable allocation namespaces

Logical type, profile, layout/mode, encoding, codec, feature, field, format, schema, reference and function IDs are independent; reserve/retire explicitly, never silently reuse.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.1.5. Define decision review and publication

Owner, alternatives, rationale, exact version/grammar, old/new compatibility, independent fixtures, revision and superseded history.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.1.6. Maintain capability matrix

Exact profile/version/layout/operation/provider/required extension, unsupported and untested entries explicit.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.1.7. Maintain cross-repository traceability

Link stable architecture and roadmap IDs, actual spec rule, core revision and conformance case/result; never claim completion from matching code alone.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 1.2. Program scope and release dependencies

The original 71-section brief and eleven-phase program are preserved; first-reader and broader nine-profile release requirements differ.

#### 1.2.1. Preserve original source and coverage index

SOURCE.md and COVERAGE.md retain all 71 sections.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 1.2.2. Preserve eleven program phases

ROADMAP-PROGRAM.md defines dependency and acceptance evidence from foundation to stabilization.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 1.2.3. Review mandatory reader and broader release scopes

First reader approval does not ratify the nine-profile release; core v0.1.0 requires reviewed independent evidence for all claimed profiles.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.2.4. Define writer scope

Existing byte-level BinaryWriter allowed; document writer/canonical claims separately from reader claims.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 1.2.5. Publish immutable versioned rule set

Allocation tables, grammar, compatibility matrix, errata, independent cases and reviewed result links; no release by documentation alone.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 2. Binary primitives, bootstrap and operation context

Independent specification requirements and evidence gates.

### 2.1. Binary primitives and widths

One INT and one UINT, independent metadata widths; always recover actual VALUE extent.

#### 2.1.1. Document 16-byte prefix and 1–8 byte width draft

[BOOTSTRAP-DRAFT.md L5–L9](BOOTSTRAP-DRAFT.md#L5-L9).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 2.1.2. Freeze independent ID/TYPE/LENGTH/REF/OFFSET widths

1–8 byte unsigned little-endian metadata, nonnative widths, explicit scope, representability and zero/reserved policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.3. Freeze conditional TYPE and length inference

ID|LEN|VALUE when type is known, TYPE only when required, fixed descriptor/offset-derived size when approved; no per-value LENLEN.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.4. Define actual extent versus stored metadata slot

COLOR proposed selector differs from true byte count; all structural extents remain actual; reject unknown extent safely.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.5. Freeze checked arithmetic

Parent bounds, offset origin, count*stride, header+body, host narrowing and allocation before access; no wrap or silent truncation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.6. Resolve metadata widths greater than eight bytes

WD-001; versioned extended grammar, compatibility and checked growth.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.7. Define resource policy separately from format validity

Entry, nesting, allocation, byte, expansion and operation budgets; reject before unsafe allocation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.1.8. Publish independently derived primitive vectors

Widths 1–8, sign boundaries, invalid width, truncation, overflow and large values.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 2.2. Bootstrap and feature negotiation

The 1.0/1.1 versioned documents remain drafts, not a ratified release.

#### 2.2.1. Document candidate 1.1 envelopes

[FORMAT-1.1.md L3–L26](FORMAT-1.1.md#L3-L26); u16 feature ID, flags, u32 payload length; 1.0 ends after registry.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 2.2.2. Freeze magic and version dispatch

44 44 4D 00, version, profile/root/options, width bytes, header length and exact header boundary.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.2.3. Freeze required/optional envelope behavior

Unsupported required prevents opening; optional opaque preserve ID/flags/bytes/order where bounded; zero/duplicate IDs and reserved flags policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.2.4. Resolve extended header and profile ID grammar

WD-002/003; do not reinterpret existing bootstrap without version negotiation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.2.5. Resolve section directory discovery and width scope

WD-004; exact origins and inherited/local descriptor rules, independent skipping bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.2.6. Publish compatibility and annotated complete header fixtures

Old/new readers, unknown required before parsing, optional opaque, malformed lengths and unsupported versions.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 2.3. Operation context and diagnostics

Format validity, partial lookup and resource limits are independent.

#### 2.3.1. Document on-demand and full validation distinction

BOOTSTRAP-DRAFT.md Body and access; owner-approved DECISIONS.md.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 2.3.2. Freeze error taxonomy and location

Truncation, invalid structure/type/UTF8, unsupported, resource limit, provider/key/integrity, IO/conflict; precedence only where specified.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.3.3. Define partial lookup success boundary

Selected access validates required framing, full validation consumes required known content, no whole-file validity inference from early read.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.3.4. Define cumulative budgets and cancellation

Metadata/index/recursive payload/codec scratch; failure without partial publication or unauthenticated output.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 2.3.5. Define source/sink and opaque preservation

File, memory, stream, mapped view semantics and bounds; no implicit external resolution.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 3. Logical type system

Independent specification requirements and evidence gates.

### 3.1. Scalar logical types

Current scalar payloads are documented draft rules; distinguish logical, raw and canonical identity.

#### 3.1.1. Document INT/UINT/STRING/BYTES/BOOL/NULL draft

[BOOTSTRAP-DRAFT.md L11–L19](BOOTSTRAP-DRAFT.md#L11-L19); BOOL and NULL also offset-list section.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 3.1.2. Document FLOAT/DECIMAL/temporal draft

[FORMAT-1.1.md L71–L89](FORMAT-1.1.md#L71-L89).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 3.1.3. Freeze INT and UINT arbitrary-width semantics

Nonempty little-endian two's complement/magnitude, exact zero, sign extension, minimal vs physical width, no INT8/UINT64 type proliferation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.4. Freeze NULL/MISSING/EMPTY/BOOL semantics

NULL zero extent, BOOL one byte 0/1, absent distinct from null/empty/zero/default; presence and validity separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.5. Freeze UTF-8 and BYTES identity

Byte lengths, embedded NUL, Unicode scalar validity, no implicit terminator or normalization; exact bytes.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.6. Freeze FLOAT bit preservation and precision

Binary32/64 draft, signed zero, NaN payload, subnormal/infinity; canonical and arithmetic separate; WD-010 extended precision.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.7. Freeze exact DECIMAL and canonical scale

Arbitrary-width coefficient/exponent, length bounds, exact value; trailing-zero normalization only in canonical representation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.8. Freeze temporal scalar contract

POSIX nanoseconds epoch draft, signed duration, unit/precision/range and unsupported contexts WD-026.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.9. Define exact coercion, comparison and ordering

Typed equality versus numeric equality; explicit loss/rounding, checked range and overflow.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.1.10. Publish independent scalar fixtures

Beyond 64 bits, zero/sign boundary, float bit patterns, malformed UTF8, decimal and temporal cases.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 3.2. Composite types, dynamic descriptors and canonicalization

Current typed item, scalar key and canonical node drafts need versioned review.

#### 3.2.1. Document LIST/TUPLE/RECORD/UNION candidate framing

[FORMAT-1.1.md L28–L48](FORMAT-1.1.md#L28-L48).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 3.2.2. Document MAP/SET and DYNAMIC/opaque draft

[FORMAT-1.1.md L126–L141](FORMAT-1.1.md#L126-L141); [FORMAT-1.1.md L256–L270](FORMAT-1.1.md#L256-L270).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 3.2.3. Document canonical node draft

[FORMAT-1.1.md L216–L237](FORMAT-1.1.md#L216-L237); separate type and eight-byte length, local record ordering, references excluded.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 3.2.4. Freeze nested framing and scope

Exact counts, registry-typed RECORD, typed LIST/TUPLE/UNION, child bounds and order.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.2.5. Freeze MAP/SET identity and key admission

Typed scalar equality, duplicate rejection across widths, ordering and review of compound/float/decimal keys.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.2.6. Freeze DYNAMIC and opaque semantics

Actual outer LEN includes existing discriminator, no nested dynamic discriminator; explicit supported contexts and bounded opaque policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.2.7. Freeze canonical value rules

Minimal numeric widths, canonical NaN/zero and decimal policy, canonical compound ordering; do not normalize stored raw bytes.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.2.8. Resolve cross-registry compound and reference identity

WD-011; namespace/stable field/object identity, cycle-safe canonical rules; no physical offset identity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.2.9. Publish independent nested and canonical fixtures

Width conversion, duplicate keys, exact stored/canonical distinction, unknown opaque and cross-registry cases.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 3.3. COLOR — candidate 0x0A

Owner-approved direction only. [Core COLOR design](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/docs/COLOR-DESIGN.md). All wire activation pending.

#### 3.3.1. Review COLOR type allocation and compatibility gate

WD-031; one logical type, candidate 0x0A reserved basic type range; no new header/profile, old readers reject unsupported semantics before parse.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.2. Freeze full existing LEN slot as format selector

WD-032; preserve physical slot position, order, full LENGTH_WIDTH little endian, no FMT/FORMAT_WIDTH field; only resolved COLOR interprets it as format ID; all other and structural LEN true byte lengths.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.3. Freeze actual extent resolution and safe skipping

Resolve type first, validated descriptor supplies exact width, unknown format rejects unless independent bounded opaque envelope permits preservation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.4. Resolve DYNAMIC and fixed/offset contexts

Existing dynamic true outer extent includes type tag; fixed context needs approved descriptor format identity; no width-based format guessing or added field, unsupported combinations reject.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.5. Freeze color format registry and bit layout

WD-033/035; stable distinct IDs; channel order, sample type, bits, exact positive width, no zero elision; RGB888 FF 00 0A and 00 00 00 each three bytes.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.6. Freeze color context and alpha semantics

RGB/BGR/CMYK/HSV/HSL/gray/HDR/float/custom candidates; primaries, transfer, ICC, white point, premultiplication and accepted raw bit patterns; no context loss.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.7. Freeze exact identity and explicit conversion boundary

Raw bytes, signed zero, NaN payload, hidden RGB and accepted padding retained; perceptual equality separate, explicit gamut/rounding/alpha policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.8. Keep packed RAM independent

WD-034/036; generic API, exact original format/context/order and samples; private arena/tag/checkpoint/palette never automatically serialized. Core/conformance own performance evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.3.9. Publish independent COLOR vectors

LENGTH_WIDTH 1/2/3/5/8, selector != width, following ordinary field, zeros, mixed formats, unknown format, migration and required-feature rejection.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 3.4. UUID — candidate 0x0B

Owner-approved direction. [Core UUID design](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/docs/UUID-DESIGN.md); RFC 9562.

#### 3.4.1. Review UUID logical allocation and activation

WD-037; candidate 0x0B, separate from profile IDs, no new physical header.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.2. Freeze exact 16-octet RFC order and LEN

Actual LEN 16, no version tag, no numeric little-endian reversal; dynamic wrapper includes type prefix; fixed stride if admitted.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.3. Freeze variant/version/Nil/Max policy

Preserve every bit including unknown layout; strict interpretation distinct from permissive storage; Nil/Max not NULL or missing.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.4. Freeze typed identity, order and canonical keys

Exact 16 bytes, unsigned lexicographic order; explicit text/GUID/BYTES conversions, no implicit reference binding.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.5. Define generation and privacy boundary

WD-038; optional secure entropy/clock and v4/v7 strategy, no generation on read, no universal uniqueness/authentication claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.6. Keep lossless RAM optimization private

WD-039; fixed 16*N or exact dictionary/prefix/constant-bit modes, reconstruct original bytes; no additional wire metadata.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.4.7. Publish RFC and compatibility fixtures

Versions/variants, nil/max, malformed 0/15/17 lengths, canonical octet order, metadata widths, nested and old reader rejection.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 3.5. GRADIENT — candidate 0x0C

Owner-approved direction. [Core GRADIENT design](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/docs/GRADIENT-DESIGN.md); depends on COLOR and exact numeric rules.

#### 3.5.1. Review GRADIENT allocation and negotiation

WD-040; one logical type, candidate 0x0C, existing outer framing no new profile.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.2. Freeze actual LEN and candidate typed tuple/list body

Proposed eight items: revision, kind, spread, coordinate mode, interpolation, geometry, stops, hints; enclosing actual lengths, only resolved COLOR child uses selector.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.3. Freeze geometry and spread semantics

WD-041; RAMP/LINEAR/RADIAL/CONIC, explicit coordinates and angle convention, PAD/REPEAT/REFLECT, degeneracy and mode extension.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.4. Freeze exact ordered stop positions

INT/UINT/DECIMAL/finite FLOAT, original raw type/bits, duplicate hard edges, outside-domain rule and minimum count; no normalization or reordering.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.5. Freeze interpolation, hints and explicit evaluation

WD-042; color space, alpha, hue, curve and midpoint semantics; explicit output/rounding policy, never evaluate on load.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.6. Define structural and canonical identity

Exact typed ordered stops, geometry/context/hints distinct from visual similarity; key admission and unsupported contexts reviewed.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.7. Keep stop/ramp memory private

WD-043; flat arenas, exact position and COLOR values, shared immutable ramps and COW; derived LUT never authoritative or serialized as source.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 3.5.8. Publish independent wire and analytical evaluation cases

Mixed color formats, precise positions, duplicate hard stops, malformed nested lengths, legacy rejection and width migration; evaluation separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 4. Registries, schemas and portable identities

Independent specification requirements and evidence gates.

### 4.1. Field and custom type registries

Registry scope and stable identities separate from local numeric IDs.

#### 4.1.1. Document bootstrap and list-root feature 1

[FORMAT-1.1.md L50–L69](FORMAT-1.1.md#L50-L69).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 4.1.2. Document custom type registry feature 2

[FORMAT-1.1.md L350–L401](FORMAT-1.1.md#L350-L401); namespace/stable ID/revision; local 0x0100–0xFFFF.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 4.1.3. Freeze field registry framing and uniqueness

Independent widths, UTF-8 names, IDs, declared types and duplicate/unresolved behavior.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.1.4. Freeze custom type descriptor and base admission

Required feature, exact metadata fields, local fit, allowed base and no repeated TYPE.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.1.5. Resolve scope inheritance and shadowing

WD-005; explicit link, override, collision and cycle; no accidental parent inheritance.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.1.6. Resolve registry evolution, aliases and retirement

WD-006; identity/revision, no reuse, explicit remapping and canonical identity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.1.7. Publish independent registry fixtures

Duplicate IDs, identity conflict, unknown required/optional, invalid width/base and nested scope.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 4.2. Schema and layout catalog

Logical schema identity/revision independent from physical layout ID/revision.

#### 4.2.1. Document schema catalog format 1

SCHEMA-CATALOG-1.md defines key, required Standard/Schema sections, zero-record descriptor and unique entry.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 4.2.2. Freeze logical versus physical schema descriptors

Stable fields, type and constraints, defaults, layout widths and storage modes separately versioned.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.2.3. Freeze catalog key and descriptor validation

Filename not identity, exact child agreement, duplicate key and zero-record descriptor validity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.2.4. Resolve constraints, growth and migration policy grammar

WD-009/027; persistent type/range/presence, explicit mapping and conversion, immutable older layouts.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.2.5. Resolve mixed physical layouts and reference remapping

WD-027; layout selection, stable IDs, exact failure and preservation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.2.6. Publish independent catalog and evolution vectors

Old/new layouts, absent/null/empty/default and invalid descriptor, reference remap.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 4.3. Portable identity and references

Native pointers forbidden; section-root reference is current candidate subset.

#### 4.3.1. Document section-root reference draft

[BOOTSTRAP-DRAFT.md L114–L121](BOOTSTRAP-DRAFT.md#L114-L121); exact REF_WIDTH immediate container section ID.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 4.3.2. Freeze target scope and reference validation

Stable ID, bounds, sharing/cycles, missing/unknown target, no recursive reference traversal during validation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.3.3. Resolve stable object identity and relocation

WD-007; generation, stale/dangling handles and index consistency.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.3.4. Resolve cross-container/external reference grammar

WD-008; stable container/object identity, version/hash, explicit bounded resolver, no automatic IO.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.3.5. Resolve canonical reference identity and key eligibility

WD-011; logical target not physical offset, cycle-safe identity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 4.3.6. Publish independent relocation/reference fixtures

Shared/cyclic/dangling, local widths, relocation, external policy and errors.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 5. Reusable encodings and storage policy

Independent specification requirements and evidence gates.

### 5.1. Reusable encoding and composition

Logical type independent of storage representation and transforms.

#### 5.1.1. Document RLE, bit packing and dictionary drafts

FORMAT-1.1.md Packed modes 7/8/9; bit-packed UINT 1–64 low-bit-first.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 5.1.2. Freeze fixed/inline, offset and adaptive descriptors

Counts, shared type/stride, offsets, validity, padding and exact extents.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.1.3. Freeze RLE and dictionary contracts

Positive run/count sum, valid indices, typed identity and bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.1.4. Freeze bit order and extend signed/wide bitpacking

WD-013; arbitrary approved bit widths, exact sign/bit semantics, checked padding and size.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.1.5. Resolve width tables, frame-of-reference, delta and sparse encodings

WD-013; base/reset/restart/overflow and independent decoding.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.1.6. Resolve general versioned encoding registry/composition

Parameter schema, type admission, encoding/codec namespace and transform order.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.1.7. Publish independent encoding vectors

Count, padding, run, index, incompatible codec/layout, random access versus complete decode.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 5.2. Growth, overflow and storage policy

Growing values and metadata are different problems.

#### 5.2.1. Freeze value versus metadata width overflow

UINT255→256 vs 255-byte length→256; no silent narrowing or header reinterpretation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.2.2. Resolve persisted growth policies

WD-009; STRICT, value/block/schema grow, relocate, overflow and segment candidates; version and compatibility.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.2.3. Resolve overflow, capacity, chunking and small-value storage

Exact offset origin, extent, padding, reference identity and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.2.4. Define lossless optimization and conversion obligations

Preserve typed identity, exact raw bits where required, order, null/missing and opaque bytes; explicit loss policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 5.2.5. Publish independent growth and mutation fixtures

Old snapshot, reference relocation, width boundary and impossible conversion.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 6. StandardDDM

Independent specification requirements and evidence gates.

### 6.1. StandardDDM field root

Profile candidate 0x01; registry determines type.

#### 6.1.1. Document complete 61-byte field-root example

BOOTSTRAP-DRAFT.md and SOURCE §9, candidate STD-FIELD-001.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 6.1.2. Freeze field root grammar

Registry, count, ID, type-aware extent, unique declarations/body IDs, exact end and on-demand access.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.1.3. Freeze nested/dynamic/custom/opaque field contexts

Existing feature gates and bounded wrappers; proposed new types only after activation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.1.4. Define field/list edit and metadata migration

Stable IDs, unchanged unrelated bytes where required, streaming bounds and atomic failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.1.5. Review independent field-root evidence

Positive/negative all required versions and operations.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 6.2. StandardDDM list and mixed roots

Modes 0/1/2/4 and 1.1 adaptive 3/shared schema 5, mixed bounded two-section directory.

#### 6.2.1. Document heterogeneous, fixed, variable and offset list draft

[BOOTSTRAP-DRAFT.md L21–L40](BOOTSTRAP-DRAFT.md#L21-L40); [BOOTSTRAP-DRAFT.md L58–L71](BOOTSTRAP-DRAFT.md#L58-L71).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 6.2.2. Document mixed root and shared-schema/adaptive draft

[BOOTSTRAP-DRAFT.md L123–L144](BOOTSTRAP-DRAFT.md#L123-L144); FORMAT-1.1.md Dynamic and opaque fields.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 6.2.3. Freeze all list descriptors and inference

Shared type, per-item LEN/stride/offset, validity and exact count, empty and block boundaries.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.2.4. Freeze mixed directory and component addressing

Field then list required, local widths, independent root access, exact bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.2.5. Resolve future ordered mixed and growth modes

Explicit versioned discriminator only if approved, no inferred layouts.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 6.2.6. Review independent mandatory list/mixed fixture matrix

All declared layouts and malformed controls, indexed/full result equivalence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 7. SchemaDDM

Independent specification requirements and evidence gates.

### 7.1. SchemaDDM physical records

Profile 0x02 candidate, modes 5/6/7/8/9/12 documented drafts.

#### 7.1.1. Document fixed/inline and optional/nullable modes

[BOOTSTRAP-DRAFT.md L73–L91](BOOTSTRAP-DRAFT.md#L73-L91); [BOOTSTRAP-DRAFT.md L133–L144](BOOTSTRAP-DRAFT.md#L133-L144).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 7.1.2. Document defaults, offset tail, capacity and hybrid modes

FORMAT-1.1.md mode 7/8/9/12 sections.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 7.1.3. Freeze fixed and variable record grammar

Descriptor order, positive widths vs zero inline, record extent, zero-record validation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 7.1.4. Freeze presence/validity/default semantics

Low-bit-first, null vs absent, raw versus resolved default, unused bits.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 7.1.5. Freeze offset tail and capacity/overflow layout

Relative offsets, monotonicity, exact end, zero padding, storage-kind and permission.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 7.1.6. Freeze hybrid/dynamic schema and defaults

Mode 12 flags, zero absent/null slots, exact discriminator and overflow bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 7.1.7. Resolve growth/mixed physical layouts and migration

WD-009/027, stable identity, old descriptor and explicit mapping.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 7.1.8. Review all independent mandatory schema layout vectors

Positive/negative per mode, default/optional/overflow, version and writer separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 8. PackedDDM

Independent specification requirements and evidence gates.

### 8.1. PackedDDM sequence and record grammar

Profile 0x03 candidate, modes 1/2/3/5 and 7/8/9.

#### 8.1.1. Document sequence and fixed record candidate

[BOOTSTRAP-DRAFT.md L42–L56](BOOTSTRAP-DRAFT.md#L42-L56); schema-directed records.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 8.1.2. Freeze homogeneous variable and fixed sequence rules

Type once, true length or descriptor stride, exact count and extent.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 8.1.3. Freeze block adaptive descriptor and addressing

Positive width/count, exact block sum, empty zero blocks and boundary access.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 8.1.4. Freeze fixed record arrays

All positive field widths, schema identity, exact stride and count product.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 8.1.5. Freeze admitted RLE/dictionary/bitpack contexts

Reusable encoding rules, type restrictions and bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 8.1.6. Resolve wide packing/FOR and optimizer scope

WD-013, approved extensions only, lossless and performance separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 8.1.7. Review independent mandatory packed fixture matrix

Fixed/variable/adaptive/record and claimed encoded modes, read/write and index evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 9. ContainerDDM

Independent specification requirements and evidence gates.

### 9.1. ContainerDDM directory and composition

Profile 0x14 candidate; first reader requires mixed Standard/Schema/Packed children.

#### 9.1.1. Document mixed container and section-root draft

[BOOTSTRAP-DRAFT.md L93–L121](BOOTSTRAP-DRAFT.md#L93-L121).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 9.1.2. Document authenticated container draft

[FORMAT-1.1.md L198–L214](FORMAT-1.1.md#L198-L214).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 9.1.3. Freeze directory and child profile agreement

Unique IDs, contiguous nonempty extents, relative offsets, flags, child complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 9.1.4. Freeze local width and registry context

Independent child headers, no implicit parent inheritance; reviewed local overrides.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 9.1.5. Resolve stable cross-section/container references

WD-004/007/008, relocation identity and final target validation.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 9.1.6. Freeze transformed child composition

True stored/logical extent, AAD and auth before child parse, unknown optional bounds.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 9.1.7. Publish mixed mandatory complete-file vectors

Three children, local widths/registries and cross references, malformed directory and compatibility.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 10. Storage and access profiles

Independent specification requirements and evidence gates.

### 10.1. ImmutableDDM — snapshot semantics

Auxiliary block store keeps original DDM document bytes.

#### 10.1.1. Document snapshot manifest v1

IMMUTABLE-STORAGE.md 64-byte prefix, ordered SHA-256/Merkle and fresh publication.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 10.1.2. Freeze manifest exact grammar and Merkle algorithm

Positive block size/length/count, exact final block, domain-separated leaf/branch; root not authenticity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.1.3. Define block reuse and bounded restoration

Verify content identity/length, complete assembled validation and atomic fresh path.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.1.4. Resolve catalog, retention, pins and GC

WD-028, durable roots, reachability, concurrent readers and interrupted publication.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.1.5. Publish independent snapshot fixtures

Wrong/missing block, root mismatch, exact restore and separate fault evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 10.2. DeltaDDM — physical and semantic revisions

Profile 0x0D candidate, mode 11 physical patch draft.

#### 10.2.1. Document persistent physical delta

[FORMAT-1.1.md L239–L254](FORMAT-1.1.md#L239-L254).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 10.2.2. Freeze ordered base-coordinate edit grammar

Base/target lengths and digests, nonoverlap, same-offset insertion order, exact target length.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.2.3. Define streamed application and compaction

Bounded transfers, target validation/hash, fresh publication and unchanged source.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.2.4. Resolve semantic delta grammar

WD-012; typed paths, guards, stable identity, operations, conflict and atomicity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.2.5. Resolve delta catalog/chain identity

WD-028; retention, base/target linking, cycles and compaction.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.2.6. Publish independent delta vectors

Truncation, overlap, wrong digest, exact reconstruction and approved semantic operations.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 10.3. LazyDDM — bounded access policy

Access policy independent of physical profile.

#### 10.3.1. Freeze on-demand access and full-validation boundary

Metadata open, accessed path validation, no eager requirement, same logical results.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.3.2. Define resource/source/cache policy

Bounded reads, prefetch/eviction and lifetime, no mandatory private cache layout.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.3.3. Define lazy reference and malformed later value behavior

Explicit resolution only; early success not full validity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.3.4. Publish independent lazy fixtures

Exact values and budgets, measured read metrics separately.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 10.4. MappedDDM — view and lifetime policy

Mapping is not a distinct logical representation.

#### 10.4.1. Define eligible contiguous untransformed representation

Bounds/alignment, portable bytes, fallback where transformed, no native pointer.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.4.2. Define retained view and private writable snapshot

Old view lifetime, resize and staged publication, rollback.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.4.3. Define platform capability and source failure

Mapping unsupported, IO, source modification/truncation policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.4.4. Publish independent mapped tests

Reader destruction, exact bytes, old/new snapshots and OS/provider settings.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 10.5. BlobDDM — chunked and authenticated resources

Profile 0x10 candidate, mode 10/13.

#### 10.5.1. Document chunk and authenticated draft grammar

[FORMAT-1.1.md L169–L196](FORMAT-1.1.md#L169-L196); [FORMAT-1.1.md L317–L348](FORMAT-1.1.md#L317-L348).

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 10.5.2. Freeze codecs and chunk boundaries

Raw/Zstd/LZ4/zlib IDs, stored/logical lengths, CRC32C stored bytes, exact frame consumption. See [1.1 observations](docs/BLOB-RANGES.md).

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.5.3. Freeze range and resource behavior

Cross-chunk access, empty/exact-end, checked logical prefix, expansion budget and provider unavailable. See [DDM-03-S](docs/BLOB-RANGES.md).

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.5.4. Freeze authenticated identity, placement and AAD

AES-GCM, key ID/nonce/tag, CRC ciphertext, auth before decode and nonce uniqueness.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.5.5. Resolve chunk mutation, reuse and key rotation

WD-029, changed placement/AAD, fresh nonce and atomic output.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 10.5.6. Publish independent chunk/provider/auth fixtures

Wrong key/tag/AAD/CRC, malformed frame, range and writer verification.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 11. Advanced physical profiles

Independent specification requirements and evidence gates.

### 11.1. RowPageDDM — future profile grammar

WD-015; historical SOURCE profile design is not approved grammar.

#### 11.1.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.1.2. Specify complete binary grammar

page/slot/generation/overflow and free space; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.1.3. Specify logical addressing and mutation

addressing, relocation, compaction, stale generation; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.1.4. Specify malformed and resource cases

overlap, page bounds and torn page; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.1.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.2. ColumnarDDM — future profile grammar

WD-016; historical SOURCE profile design is not approved grammar.

#### 11.2.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.2.2. Specify complete binary grammar

row groups, column directory, offset and validity; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.2.3. Specify logical addressing and mutation

fixed/variable/nested columns, projection, statistics; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.2.4. Specify malformed and resource cases

64-byte historical local example is not a complete file; row equivalence, offsets and null; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.2.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.3. KeyValueDDM — future profile grammar

WD-017; historical SOURCE profile design is not approved grammar.

#### 11.3.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.3.2. Specify complete binary grammar

typed key/value, comparator, index, tombstone; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.3.3. Specify logical addressing and mutation

lookup, duplicates, update/delete; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.3.4. Specify malformed and resource cases

canonical keys, collisions and bounds; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.3.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.4. IndexDDM — future profile grammar

WD-018; historical SOURCE profile design is not approved grammar.

#### 11.4.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.4.2. Specify complete binary grammar

node/bucket, target identity and generation; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.4.3. Specify logical addressing and mutation

search, range, rebuild; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.4.4. Specify malformed and resource cases

stale target, corrupt offsets and ordering; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.4.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.5. SortedRunDDM — future profile grammar

WD-019; historical SOURCE profile design is not approved grammar.

#### 11.5.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.5.2. Specify complete binary grammar

run/block/restart directory and tombstones; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.5.3. Specify logical addressing and mutation

range, merge, restart and duplicate rules; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.5.4. Specify malformed and resource cases

corrupt restart/key order/index; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.5.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.6. JournalDDM — future profile grammar

WD-020; historical SOURCE profile design is not approved grammar.

#### 11.6.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.6.2. Specify complete binary grammar

record/sequence/checksum and committed prefix; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.6.3. Specify logical addressing and mutation

append and explicit recovery mode; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.6.4. Specify malformed and resource cases

torn record, checksum and interruption; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.6.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.7. EventDDM — future profile grammar

WD-021; historical SOURCE profile design is not approved grammar.

#### 11.7.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.7.2. Specify complete binary grammar

event identity/time/order and segment/schema; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.7.3. Specify logical addressing and mutation

append, replay, duplicate/late policy; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.7.4. Specify malformed and resource cases

sequence and invalid timestamps; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.7.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.8. GraphDDM — future profile grammar

WD-022; historical SOURCE profile design is not approved grammar.

#### 11.8.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.8.2. Specify complete binary grammar

vertices, edges, adjacency and property descriptors; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.8.3. Specify logical addressing and mutation

cycles, sharing, directedness and traversal; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.8.4. Specify malformed and resource cases

dangling edges and identity; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.8.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.9. SparseDDM — future profile grammar

WD-023; historical SOURCE profile design is not approved grammar.

#### 11.9.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.9.2. Specify complete binary grammar

shape/coordinate/index/default; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.9.3. Specify logical addressing and mutation

sparse lookup, duplicates and dense equivalence; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.9.4. Specify malformed and resource cases

shape overflow, coordinates and null/default; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.9.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.10. TimeSeriesDDM — future profile grammar

WD-024; historical SOURCE profile design is not approved grammar.

#### 11.10.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.10.2. Specify complete binary grammar

time base, sample schema, delta/restart; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.10.3. Specify logical addressing and mutation

range, order, late arrivals and precision; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.10.4. Specify malformed and resource cases

overflow and exact reconstruction; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.10.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 11.11. TensorDDM — future profile grammar

WD-025; historical SOURCE profile design is not approved grammar.

#### 11.11.1. Review profile/layout allocation and version

Explicit separate namespace and required capabilities; historical code remains candidate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.11.2. Specify complete binary grammar

shape/order/stride/tile and sparse/null metadata; exact field order, widths, byte order, units, origins, flags, counts and complete file.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.11.3. Specify logical addressing and mutation

slice, projection and dense/sparse access; stable identity and safe growth, compatibility and failure.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.11.4. Specify malformed and resource cases

shape product, strides and tile boundaries; bounded validation, unsupported old reader and safe optional policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 11.11.5. Publish reviewed independent rule and fixture set

Positive/negative complete files, exact expectations, profile-specific reader/writer and report; no implementation claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 12. Security, transforms and publication

Independent specification requirements and evidence gates.

### 12.1. Transforms, authentication and integrity

Storage transforms separate from logical types; existing AES-GCM and CRC32C draft contexts.

#### 12.1.1. Document current codec and authentication draft

FORMAT-1.1.md Chunked Blob, Authenticated Container, Authenticated Blob.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 12.1.2. Freeze compression registry and exact frame consumption

Raw/Zstd/LZ4/zlib, provider independent IDs, logical size and bounded expansion.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.1.3. Resolve transform registry composition

WD-013, ordered encoding/compression/encryption, independently known stored/logical sizes.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.1.4. Freeze authentication and provider/key failure semantics

Exact AAD, nonce uniqueness, no unauthenticated plaintext, CRC not authenticity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.1.5. Resolve signature and integrity scope

WD-014, algorithm, covered physical/logical bytes, trust and verification policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.1.6. Publish independent security/provider vectors

Wrong key/tag/placement, malformed transforms, disabled provider and limits.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 12.2. Safe publication and recovery boundary

Observable guarantees, not platform-specific implementation mandates.

#### 12.2.1. Define staged write and validation

Complete target validated before publication, prior file retained on prepublication failure, incomplete stream not published.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.2.2. Define durable publication boundaries

Sync/rename/directory sync, after-publication failures, filesystem/OS and declared durability policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.2.3. Define malicious input and resource safety

Checked lengths, allocation/nesting, decompression, cancellation and no implicit execution or external IO.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 12.2.4. Publish separate fault and crash evidence

Exact injection point, prior/expected state, platform, policy and observed result.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 13. Compatibility, tools and API contracts

Independent specification requirements and evidence gates.

### 13.1. Compatibility, conversion and tools

Spec owns meaning of outputs, not C++ ABI or CLI spelling.

#### 13.1.1. Define analyzer and validator contract

Effective widths, exact extents and error taxonomy; partial versus complete validity.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 13.1.2. Define lossless conversion obligations

Preserve logical identity, required raw bits, null/missing, references, order and opaque data; fail explicit unsupported mapping.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 13.1.3. Define optimizer freedom

Private RAM planning and explicit approved file encodings, lossless by default and no mandatory allocator.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 13.1.4. Define neutral reader/writer capability and adapter protocol

Version/layout/operation/provider matrix and typed results.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 13.1.5. Publish old/new producer/reader and cross-layout matrix

Independent fixtures, expected rejection, canonical vs semantic equality, no same-core-only oracle.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 14. Publication, evidence and performance

Independent specification requirements and evidence gates.

### 14.1. Normative publication and conformance

Rule closure distinct from code and execution.

#### 14.1.1. Define exact grammar writing template

Order, width, unit, byte order, offset origin, count, bounds, flags, version, error and compatibility.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.1.2. Maintain independent fixture and rule traceability

Stable case ID, exact spec/corpus/core pin, worksheet, reviewer and actual report separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.1.3. Publish allocation and capability tables

Reserved/proposed/draft/approved distinguished, no namespace collisions or untested claims.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.1.4. Publish immutable versioned grammar and errata

No silent reinterpretation, migration and superseded rule history.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.1.5. Require reviewed profile-specific evidence

Approved first reader scope and broader core release, writer separate; missing evidence blocks.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.1.6. Automate roadmap/decision/allocation consistency checks

Stable IDs, line references and coverage validation; no false test results.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 14.2. Performance and cross-platform evidence

No RAM layout is normative wire grammar.

#### 14.2.1. Define reproducible workload and measurement

Hardware/compiler/provider, exact logical oracle, payload/retained/peak/scratch/RSS, throughput and latency.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.2.2. Preserve lossless private memory architecture

COLOR, UUID, GRADIENT and general core engine exact raw identity and transparent API; no private layout on wire.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.2.3. Require portable cross-language correctness

Independent host endian/ABI, bounds and provider variants.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 14.2.4. Keep benchmark/fuzz/fault reports separate

Actual measurements, fixed seeds, reproducible reports, no theoretical performance claim.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 15. Function and database integration

Independent specification requirements and evidence gates.

### 15.1. Function metadata and explicit runtime

SOURCE §§37–38, WD-030; runtime execution is separate.

#### 15.1.1. Resolve FUNCTION_REF/FUNCTION allocation and inert grammar

Stable signature/dependency identity and version; no execution on opening.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.1.2. Define dependency registry and closure capture

Exact captured values, scope and unsupported dependency policy.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.1.3. Define DDM-IR verifier and capability boundary

Explicit invocation, bounded instructions/resources and authorized IO; separate runtime contract.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.1.4. Publish independent inert and runtime evidence

Malformed metadata, unknown IR, denied capability and no implicit side effect.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 15.2. Database and program boundaries

SOURCE §§43–58; DB owns query, concurrency and durability.

#### 15.2.1. Define catalog/schema/root/index identity

Single/multi-file, stable object/layout revision and exact references.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.2.2. Define physical engine integration

Row/column/KV/LSM/graph/time-series, page/record/buffer managers; format versus engine strategies separate.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.2.3. Define transaction and recovery semantics separately

WAL, commit/rollback, crash, checkpoints, index consistency, MVCC and visibility.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.2.4. Define query and schema evolution semantics

Typed comparisons, null/order, parser/binder/planner/executor, constraints and migration.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.2.5. Define maintenance and compatibility

Compaction, backup, migration, durable reopen and independent state/query oracle.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 15.2.6. Preserve program dependencies and evidence boundaries

Eleven phases and all source sections, DB/runtime reports not binary reader evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 16. Open decision closure inventory

Persistent WD IDs and closure obligations.

### 16.1. All 43 inherited WD decisions

Stable IDs from [core register](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/docs/WIRE-DECISIONS-OPEN.md); spec owns wire decisions, core/conformance own private RAM and measured evidence. All OPEN.

#### 16.1.1. Resolve WD-001 — Metadata widths greater than 8 bytes

Spec §2.1; core §2.1.4, 2.1.7. Extended magnitude framing, checked host narrowing, allocation limits and legacy vectors; logical INT/UINT already independent of native width. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.2. Resolve WD-002 — Bootstrap/header extent beyond 65535 bytes

Spec §2.2; core §2.2.5. Versioned bootstrap, header discovery and bounds; do not reinterpret current 16-byte prefix. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.3. Resolve WD-003 — Extended profile ID, profile version and root options

Spec §2.2; core §2.2.5, 2.2.6. Separate identifier namespace, required/optional capabilities and version negotiation. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.4. Resolve WD-004 — Section directory placement, inheritance and extension discovery

Spec §2.2,9.1; core §2.2.5–2.2.8, 9.1.6. Explicit offset origin, width scope, compatibility and skipping rules. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.5. Resolve WD-005 — Registry scope and inheritance wire grammar

Spec §4.1; core §4.1.5. File/section/schema/nested scope linkage, precedence, override and cycle rejection. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.6. Resolve WD-006 — Persistent registry identity, aliases and retirement

Spec §4.1; core §4.1.6–4.1.7. Stable namespaces, ID non-reuse, migration and explicit remapping. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.7. Resolve WD-007 — Stable Object Identity and relocation

Spec §4.3,9.1; core §4.3.3–4.3.6, 9.1.5. Object identity and generation independent of physical location; define stale/dangling references. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.8. Resolve WD-008 — Cross-container and external reference grammar

Spec §4.3; core §4.3.4, 4.3.7. Stable target identity, version/hash and explicit bounded resolver, no automatic IO. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.9. Resolve WD-009 — Persisted growth policies and overflow/segment grammar

Spec §4.2,5.2,7.1; core §4.2.4, 5.2.4–5.2.5, 7.1.8. STRICT, value/block/schema growth, relocate, overflow and new segment semantics; exact policy identifiers remain proposals. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.10. Resolve WD-010 — FLOAT arithmetic, canonical NaN and extended precision

Spec §3.1; core §3.1.7, 3.1.9. Width/precision/rounding, equality and order; version alternative encodings; preserve existing binary32/64. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.11. Resolve WD-011 — Cross-registry canonical compound identity

Spec §3.2,4.3; core §3.2.4–3.2.5. Stable field/custom/ref identity; distinct physical, logical, numeric equality; composite keys and SET uniqueness. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.12. Resolve WD-012 — Persistent semantic delta

Spec §10.2; core §10.2.5–10.2.8. Versioned typed paths, guards, operations, conflicts, atomic application and compatibility. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.13. Resolve WD-013 — General encoding registry and composition

Spec §5.1,12.1; core §5.1.3–5.1.8, 12.1.3–12.1.4. Encoding descriptors, bit order, width table, signed/wide bitpack, FOR, deltas and ordered transforms; exact length and budget checks. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.14. Resolve WD-014 — General integrity and digital signature framing

Spec §12.1; core §12.1.6–12.1.7. Versioned covered bytes, physical vs logical canonical signatures, trust/provider policy and independent vectors. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.15. Resolve WD-015 — RowPageDDM grammar

Spec §11.1; core §11.1. Page/slot/generation/overflow, compaction and recovery contract. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.16. Resolve WD-016 — ColumnarDDM grammar

Spec §11.2; core §11.2. Row group/column descriptors, null/presence/offset framing, schema inference and independent full-file example. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.17. Resolve WD-017 — KeyValueDDM grammar

Spec §11.3; core §11.3. Key identity, comparator, index, collision and tombstone semantics. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.18. Resolve WD-018 — IndexDDM grammar

Spec §11.4; core §11.4. Node/bucket and target identity, source generation, exact validation. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.19. Resolve WD-019 — SortedRunDDM grammar

Spec §11.5; core §11.5. Run/block/restart/index, ordering and tombstones. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.20. Resolve WD-020 — JournalDDM grammar

Spec §11.6; core §11.6. Record/sequence/checksum, committed prefix, explicit recovery mode. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.21. Resolve WD-021 — EventDDM grammar

Spec §11.7; core §11.7. Event identity, ordering, timestamp and replay semantics. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.22. Resolve WD-022 — GraphDDM grammar

Spec §11.8; core §11.8. Stable vertices/edges, adjacency, cycles and properties. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.23. Resolve WD-023 — SparseDDM grammar

Spec §11.9; core §11.9. Shape, coordinate/index order, duplicate and implicit-default semantics. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.24. Resolve WD-024 — TimeSeriesDDM grammar

Spec §11.10; core §11.10. Time base, sample schema, delta/restart and late-arrival policy. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.25. Resolve WD-025 — TensorDDM grammar

Spec §11.11; core §11.11. Shape/order/stride, tiles, sparse/null semantics and safe bounds. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.26. Resolve WD-026 — Temporal/extended scalar and dynamic descriptor contexts

Spec §3.1,3.2; core §3.1.8, 3.1.10. Units/epoch, supported payload types, legal DYNAMIC locations; independent empty descriptor checks. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.27. Resolve WD-027 — Persistent schema policies and mixed physical layouts

Spec §4.2,7.1; core §4.2.4–4.2.8, 7.1.9. Logical vs layout identities, constraints, mixed layouts, migration/remapping. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.28. Resolve WD-028 — Snapshot catalog/retention/GC and delta catalogs

Spec §10.1,10.2; core §10.1.4–10.1.7, 10.2.7. Durable roots, reader pins, reachability and chain identity. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.29. Resolve WD-029 — Authenticated reuse, key rotation and Blob chunk mutation

Spec §10.5,12.1; core §10.5.4–10.5.6, 12.1.5. Define authenticated scope, fresh nonces and safe reuse after placement changes. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.30. Resolve WD-030 — Function/closure and inert metadata grammar

Spec §15.1; core §15.1. Function and dependency identity, signature, captured values and no implicit execution. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.31. Resolve WD-031 — Built-in COLOR logical type candidate 0x0A

Spec §3.3; core §3.3.1. Check allocation with ddm-spec; distinct ColorFormat IDs; required feature/version, legacy unknown-type behavior. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.32. Resolve WD-032 — COLOR type-aware interpretation of existing LEN slot

Spec §3.3; core §3.3.2. Owner clarified: preserve existing slot position and full LENGTH_WIDTH; no added format field or physical layout. COLOR interprets it as Format ID; width derived from descriptor. Structural lengths unchanged. Review existing feature/version negotiation, dynamic wrappers, fixed/offset contexts, skipping and unknown-format safety before activation. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.33. Resolve WD-033 — COLOR format, color-space and alpha semantics

Spec §3.3; core §3.3.3, 3.3.6. Versioned component order, packed bits, sample kind, transfer function, primaries, reference white, profile, alpha, rounding/gamut policy; independent vectors. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.34. Resolve WD-034 — COLOR packed RAM representation independent of wire profile

Spec §3.3,14.2; core §3.3.4–3.3.8. All formats mixed, bit-exact lossless storage, blocked packed arena with O(1)-in-N indexed access, shared descriptors, tag/checkpoint alternatives, ordinary generic value API, mutation and measured cost; no mandatory object/offset per element or memory layout persisted to wire. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.35. Resolve WD-035 — Expanded COLOR descriptor semantics and registry evolution

Spec §3.3; core §3.3.9. Review candidate formats, fixed width, stable allocation, accepted raw bit patterns, profile/context representation and unsupported combinations. No new physical field. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.36. Resolve WD-036 — COLOR RAM planner policy and lookup/lifecycle evidence

Spec §3.3,14.2; core §3.3.10–3.3.11. Review private block modes, global/local tag costs, memory ceilings, generic API, copy-on-write and reproducible benchmarks. Do not persist RAM metadata. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.37. Resolve WD-037 — UUID logical type allocation, RFC octet order and wire activation

Spec §3.4; core §3.4.1–3.4.2. Candidate 0x0B; actual LEN=16, existing framing, exact RFC bytes, variant/version inspection, unknown layout and key/canonical contract; independent fixtures. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.38. Resolve WD-038 — UUID generation and optional providers

Spec §3.4; core §3.4.3. Explicit secure entropy/clock, v4/v7 policy, legacy/name-based compatibility, privacy and failure semantics; storage independent. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.39. Resolve WD-039 — UUID packed RAM and exact compression modes

Spec §3.4,14.2; core §3.4.4–3.4.5. Fixed stride, optional exact dictionary/prefix/constant bits, no extra version tags or wire metadata; verify memory and public API latency. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.40. Resolve WD-040 — GRADIENT allocation and existing-framing payload grammar

Spec §3.5; core §3.5.1. Candidate 0x0C, actual LEN, existing typed tuple/list body, resolved COLOR slot semantics, context/profile compatibility and version gate. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.41. Resolve WD-041 — GRADIENT geometry, stops, spread, interpolation and hints

Spec §3.5; core §3.5.2. Review candidate mode IDs and exact numeric positions, duplicate edges, coordinate domains, hints, profile context and extension scope. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.42. Resolve WD-042 — GRADIENT evaluation, generic API and identity

Spec §3.5; core §3.5.3. Explicit sampling, output precision and loss policy, alpha/hue/color-space, spatial degeneracies and typed canonical/key contract. No implicit evaluation. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

#### 16.1.43. Resolve WD-043 — GRADIENT packed RAM, shared ramps and conformance

Spec §3.5,14.2; core §3.5.4–3.5.5. Flat exact stops, general numeric/COLOR arenas, compact range indexes, shared immutable ramps, cache/lifecycle and reproducible performance; no RAM metadata on wire. Review exact rule or non-wire ownership, compatibility and independent evidence.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## 17. Historical source traceability

Source mapping only.

### 17.1. SOURCE §§1–12 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.1.1. Map SOURCE §1 — Project purpose and vision

[SOURCE.md L5–L39](SOURCE.md#L5-L39); owners: ddm-spec; architecture §1.1; evidence target: Portability and deployment goals mapped to measurable behaviors.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.2. Map SOURCE §2 — Project scope

[SOURCE.md L40–L72](SOURCE.md#L40-L72); owners: ddm-spec; architecture §1.1; evidence target: A component owner and status for every deliverable.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.3. Map SOURCE §3 — Architectural invariants

[SOURCE.md L73–L287](SOURCE.md#L73-L287); owners: ddm-spec; architecture §2.1; evidence target: Trace fixed, inferred and dynamic metadata on the same record.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.4. Map SOURCE §4 — Conceptual layers of DDM

[SOURCE.md L288–L348](SOURCE.md#L288-L348); owners: ddm-spec; architecture §1.1,5.1; evidence target: Assign each option to its type, encoding, layout, semantics or access layer.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.5. Map SOURCE §5 — Universal DDM Type System

[SOURCE.md L349–L583](SOURCE.md#L349-L583); owners: ddm-spec, ddm-core; architecture §3; evidence target: Boundary values, canonical forms and equality across physical widths.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.6. Map SOURCE §6 — Universal DDM File Header

[SOURCE.md L584–L739](SOURCE.md#L584-L739); owners: ddm-spec, ddm-core; architecture §2.2; evidence target: Hand-annotated bootstrap, extension and truncation cases.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.7. Map SOURCE §7 — Registry System

[SOURCE.md L740–L904](SOURCE.md#L740-L904); owners: ddm-spec, ddm-core; architecture §4.1; evidence target: Scope collision, shadowing and unresolved reference cases.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.8. Map SOURCE §8 — StandardDDM root modes

[SOURCE.md L905–L1022](SOURCE.md#L905-L1022); owners: ddm-spec, ddm-core; architecture §6; evidence target: Field, list and mixed roots with a bounded nested child.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.9. Map SOURCE §9 — Complete StandardDDM binary example

[SOURCE.md L1023–L1128](SOURCE.md#L1023-L1128); owners: ddm-core, ddm-conformance; architecture §6.1; evidence target: Independent decode of the complete 61-byte example.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.10. Map SOURCE §10 — List encodings in detail

[SOURCE.md L1129–L1286](SOURCE.md#L1129-L1286); owners: ddm-core; architecture §6.2,8.1; evidence target: Homogeneous offsets, repeated offsets and heterogeneous discriminators.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.11. Map SOURCE §11 — DDM Schema System

[SOURCE.md L1287–L1405](SOURCE.md#L1287-L1405); owners: ddm-core; architecture §4.2,7.1; evidence target: Read a current schema and a previous revision against their respective layouts.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.1.12. Map SOURCE §12 — Variable-length data storage

[SOURCE.md L1406–L1528](SOURCE.md#L1406-L1528); owners: ddm-core; architecture §5.2; evidence target: Compare inline, offset, capacity, overflow and chunked representations.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

### 17.2. SOURCE §§13–24 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.2.1. Map SOURCE §13 — DDM Encoding Registry

[SOURCE.md L1529–L1592](SOURCE.md#L1529-L1592); owners: ddm-spec, ddm-core; architecture §5.1; evidence target: Check codec parameters and reject an incompatible input type.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.2. Map SOURCE §14 — DDM Physical Profiles

[SOURCE.md L1593–L1649](SOURCE.md#L1593-L1649); owners: ddm-spec; architecture §6–11; evidence target: Versioned profile table with explicit mandatory layouts.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.3. Map SOURCE §15 — StandardDDM

[SOURCE.md L1650–L1712](SOURCE.md#L1650-L1712); owners: ddm-core; architecture §6; evidence target: Decode all field modes and preserve an unknown optional field.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.4. Map SOURCE §16 — SchemaDDM

[SOURCE.md L1713–L1773](SOURCE.md#L1713-L1773); owners: ddm-core; architecture §7; evidence target: Resolve fixed-prefix and variable-tail addresses across record versions.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.5. Map SOURCE §17 — PackedDDM

[SOURCE.md L1774–L1865](SOURCE.md#L1774-L1865); owners: ddm-core; architecture §8; evidence target: Cross a block width boundary and address a fixed record by index.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.6. Map SOURCE §18 — RowPageDDM

[SOURCE.md L1866–L1961](SOURCE.md#L1866-L1961); owners: ddm-db; architecture §11.1; evidence target: Reopen a page and resolve a moved record by its stable slot.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.7. Map SOURCE §19 — ColumnarDDM

[SOURCE.md L1962–L2201](SOURCE.md#L1962-L2201); owners: ddm-db, ddm-conformance; architecture §11.2; evidence target: Project columns and verify validity and offset tables against row results.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.8. Map SOURCE §20 — KeyValueDDM

[SOURCE.md L2202–L2252](SOURCE.md#L2202-L2252); owners: ddm-db; architecture §11.3; evidence target: Compare lookup, update and deletion against a reference map.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.9. Map SOURCE §21 — IndexDDM

[SOURCE.md L2253–L2331](SOURCE.md#L2253-L2331); owners: ddm-db; architecture §11.4; evidence target: Rebuild from authoritative data and compare each key and target.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.10. Map SOURCE §22 — SortedRunDDM

[SOURCE.md L2332–L2388](SOURCE.md#L2332-L2388); owners: ddm-db; architecture §11.5; evidence target: Merge runs with overlapping keys and verify tombstone handling.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.11. Map SOURCE §23 — JournalDDM

[SOURCE.md L2389–L2440](SOURCE.md#L2389-L2440); owners: ddm-db; architecture §11.6; evidence target: Replay valid records and handle a truncated log tail.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.2.12. Map SOURCE §24 — EventDDM

[SOURCE.md L2441–L2486](SOURCE.md#L2441-L2486); owners: ddm-db; architecture §11.7; evidence target: Read an event range with defined order and validate segment boundaries.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

### 17.3. SOURCE §§25–36 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.3.1. Map SOURCE §25 — GraphDDM

[SOURCE.md L2487–L2554](SOURCE.md#L2487-L2554); owners: ddm-db; architecture §11.8; evidence target: Traverse shared and cyclic edges with identity preserved.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.2. Map SOURCE §26 — ImmutableDDM

[SOURCE.md L2555–L2599](SOURCE.md#L2555-L2599); owners: ddm-core; architecture §10.1; evidence target: Read a previous immutable root after publishing the next root.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.3. Map SOURCE §27 — DeltaDDM

[SOURCE.md L2600–L2661](SOURCE.md#L2600-L2661); owners: ddm-core; architecture §10.2; evidence target: Reconstruct a target revision from its base and reject an incompatible base.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.4. Map SOURCE §28 — LazyDDM

[SOURCE.md L2662–L2716](SOURCE.md#L2662-L2716); owners: ddm-core; architecture §10.3; evidence target: Read a selected value within its byte and resource budgets.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.5. Map SOURCE §29 — MappedDDM

[SOURCE.md L2717–L2763](SOURCE.md#L2717-L2763); owners: ddm-core; architecture §10.4; evidence target: Validate mapping lifetime and alignment before direct access.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.6. Map SOURCE §30 — BlobDDM

[SOURCE.md L2764–L2835](SOURCE.md#L2764-L2835); owners: ddm-core; architecture §10.5; evidence target: Read a range spanning adjacent chunks and detect a missing chunk.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.7. Map SOURCE §31 — SparseDDM

[SOURCE.md L2836–L2888](SOURCE.md#L2836-L2888); owners: ddm-db; architecture §11.9; evidence target: Validate coordinates, duplicates and default values in a sparse structure.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.8. Map SOURCE §32 — TimeSeriesDDM

[SOURCE.md L2889–L2956](SOURCE.md#L2889-L2956); owners: ddm-db; architecture §11.10; evidence target: Reconstruct timestamps across block boundaries and query a time range.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.9. Map SOURCE §33 — TensorDDM

[SOURCE.md L2957–L3026](SOURCE.md#L2957-L3026); owners: ddm-db; architecture §11.11; evidence target: Validate shape, strides and payload extent for a multidimensional view.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.10. Map SOURCE §34 — ContainerDDM

[SOURCE.md L3027–L3127](SOURCE.md#L3027-L3127); owners: ddm-spec, ddm-core; architecture §9.1; evidence target: Resolve a cross-section reference after relocating a section.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.11. Map SOURCE §35 — Distinguishing profiles, storage semantics, and access policies

[SOURCE.md L3128–L3168](SOURCE.md#L3128-L3168); owners: ddm-spec; architecture §1.1,5.1; evidence target: Classify a composed preset and validate each constituent rule.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.3.12. Map SOURCE §36 — Managing metadata and VALUE overflow

[SOURCE.md L3169–L3248](SOURCE.md#L3169-L3248); owners: ddm-core, ddm-conformance; architecture §2.1,5.2; evidence target: Cross a payload width boundary and a separate metadata width boundary.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

### 17.4. SOURCE §§37–48 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.4.1. Map SOURCE §37 — DDM Function System

[SOURCE.md L3249–L3362](SOURCE.md#L3249-L3362); owners: ddm-runtime; architecture §15.1; evidence target: Inspect a reference and resolve closure captures only under explicit invocation.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.2. Map SOURCE §38 — DDM-IR and Runtime

[SOURCE.md L3363–L3451](SOURCE.md#L3363-L3451); owners: ddm-runtime; architecture §15.1; evidence target: Check malformed IR, denied capabilities and budget exhaustion.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.3. Map SOURCE §39 — DDM Compression, Encryption, and Integrity

[SOURCE.md L3452–L3510](SOURCE.md#L3452-L3510); owners: ddm-spec, ddm-core, ddm-conformance; architecture §12.1; evidence target: Verify integrity failure, transform ordering and decompression limits.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.4. Map SOURCE §40 — Canonical Encoding

[SOURCE.md L3511–L3547](SOURCE.md#L3511-L3547); owners: ddm-spec, ddm-core, ddm-conformance; architecture §3.2; evidence target: Compare equivalent logical values across differing physical encodings.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.5. Map SOURCE §41 — DDM Optimizer

[SOURCE.md L3548–L3630](SOURCE.md#L3548-L3630); owners: ddm-core; architecture §13.1; evidence target: Compare cost estimates with measured outputs on stated workloads.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.6. Map SOURCE §42 — DDM Analyzer, Validator, and Converter

[SOURCE.md L3631–L3691](SOURCE.md#L3631-L3691); owners: ddm-core; architecture §13.1; evidence target: Preserve unknown fields during conversion and explain validation failures.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.7. Map SOURCE §43 — DDM Database Engine — Overall vision

[SOURCE.md L3692–L3747](SOURCE.md#L3692-L3747); owners: ddm-db; architecture §15.2; evidence target: Exercise the database lifecycle from creation through durable reopen.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.8. Map SOURCE §44 — Database Catalog

[SOURCE.md L3748–L3793](SOURCE.md#L3748-L3793); owners: ddm-db; architecture §15.2; evidence target: Resolve table, schema revision, storage root and index after reopening.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.9. Map SOURCE §45 — DDM DB storage engines

[SOURCE.md L3794–L3909](SOURCE.md#L3794-L3909); owners: ddm-db; architecture §15.2; evidence target: Show equivalent logical results through different physical engines.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.10. Map SOURCE §46 — Page Manager

[SOURCE.md L3910–L3951](SOURCE.md#L3910-L3951); owners: ddm-db; architecture §15.2; evidence target: Validate page bounds, free-space tracking and allocation reuse.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.11. Map SOURCE §47 — Record Manager

[SOURCE.md L3952–L3990](SOURCE.md#L3952-L3990); owners: ddm-db; architecture §15.2; evidence target: Resolve stable identity across update, relocation and deletion.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.4.12. Map SOURCE §48 — Buffer Pool and Cache

[SOURCE.md L3991–L4029](SOURCE.md#L3991-L4029); owners: ddm-db; architecture §15.2; evidence target: Evict a dirty page only under the declared WAL and pinning rules.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

### 17.5. SOURCE §§49–60 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.5.1. Map SOURCE §49 — Transaction System

[SOURCE.md L4030–L4074](SOURCE.md#L4030-L4074); owners: ddm-db; architecture §15.2; evidence target: Test commit, rollback and visibility against a declared isolation policy.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.2. Map SOURCE §50 — WAL and Recovery

[SOURCE.md L4075–L4123](SOURCE.md#L4075-L4123); owners: ddm-db, ddm-conformance; architecture §15.2; evidence target: Interrupt WAL and checkpoint publication, then recover twice.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.3. Map SOURCE §51 — MVCC and Concurrency

[SOURCE.md L4124–L4169](SOURCE.md#L4124-L4169); owners: ddm-db, ddm-conformance; architecture §15.2; evidence target: Read old and new snapshots across concurrent updates.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.4. Map SOURCE §52 — DDM DB Index Engine

[SOURCE.md L4170–L4213](SOURCE.md#L4170-L4213); owners: ddm-db; architecture §15.2; evidence target: Compare indexed results with full scans after updates and recovery.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.5. Map SOURCE §53 — DDM Query Language

[SOURCE.md L4214–L4307](SOURCE.md#L4214-L4307); owners: ddm-db; architecture §15.2; evidence target: Specify query results for nulls, ordering and type conversions.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.6. Map SOURCE §54 — Query Parser, Binder, and Planner

[SOURCE.md L4308–L4373](SOURCE.md#L4308-L4373); owners: ddm-db; architecture §15.2; evidence target: Bind a field to a schema and compare alternative legal plans.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.7. Map SOURCE §55 — Query Executor

[SOURCE.md L4374–L4411](SOURCE.md#L4374-L4411); owners: ddm-db; architecture §15.2; evidence target: Compare filtered, joined and aggregated results with a reference dataset.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.8. Map SOURCE §56 — Database constraints and schema evolution

[SOURCE.md L4412–L4449](SOURCE.md#L4412-L4449); owners: ddm-db; architecture §15.2; evidence target: Validate old and new rows during a schema or constraint transition.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.9. Map SOURCE §57 — Database file organization

[SOURCE.md L4450–L4490](SOURCE.md#L4450-L4490); owners: ddm-db; architecture §15.2; evidence target: Reopen each supported file organization using its catalog and roots.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.10. Map SOURCE §58 — Database maintenance

[SOURCE.md L4491–L4536](SOURCE.md#L4491-L4536); owners: ddm-db; architecture §15.2; evidence target: Interrupt maintenance and verify a previously published root is recoverable.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.11. Map SOURCE §59 — Performance goals

[SOURCE.md L4537–L4605](SOURCE.md#L4537-L4605); owners: ddm-conformance; architecture §14.2; evidence target: Record workload, hardware, data distribution, latency, throughput and memory.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.5.12. Map SOURCE §60 — Security and safe binary parsing

[SOURCE.md L4606–L4656](SOURCE.md#L4606-L4656); owners: ddm-core, ddm-runtime, ddm-conformance; architecture §12.2; evidence target: Exercise hostile counts, offsets, nesting and decompression budgets.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

### 17.6. SOURCE §§61–71 traceability

Checked means source mapping recorded, not grammar approval or implementation.

#### 17.6.1. Map SOURCE §61 — Error model

[SOURCE.md L4657–L4703](SOURCE.md#L4657-L4703); owners: ddm-core, ddm-runtime, ddm-conformance; architecture §2.3; evidence target: Record deterministic error class, location and ownership of partial output.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.2. Map SOURCE §62 — Compatibility and versioning

[SOURCE.md L4704–L4733](SOURCE.md#L4704-L4733); owners: ddm-spec, ddm-runtime, ddm-conformance; architecture §13.1,14.1; evidence target: Test old/new reader pairs with optional and required extensions.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.3. Map SOURCE §63 — Proposed project organization

[SOURCE.md L4734–L4840](SOURCE.md#L4734-L4840); owners: ddm-spec; architecture §1.1; evidence target: Assign component boundaries and cross-repository dependencies.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.4. Map SOURCE §64 — Test strategy

[SOURCE.md L4841–L4978](SOURCE.md#L4841-L4978); owners: ddm-conformance; architecture §14.1; evidence target: Pin positive, negative, cross-platform and recovery evidence to revisions.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.5. Map SOURCE §65 — CLI tools

[SOURCE.md L4979–L5028](SOURCE.md#L4979-L5028); owners: ddm-core; architecture §13.1; evidence target: Capture CLI inputs, diagnostics, output artifacts and exit behavior.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.6. Map SOURCE §66 — Development phases

[SOURCE.md L5029–L5168](SOURCE.md#L5029-L5168); owners: ddm-spec; architecture §1.2; evidence target: Publish dependency and exit evidence for each of the eleven phases.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.7. Map SOURCE §67 — Engineering standards

[SOURCE.md L5169–L5208](SOURCE.md#L5169-L5208); owners: ddm-spec; architecture §1.2; evidence target: Review incremental commits, build reproducibility and portability.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.8. Map SOURCE §68 — Specification writing rules

[SOURCE.md L5209–L5250](SOURCE.md#L5209-L5250); owners: ddm-spec; architecture §14.1; evidence target: Describe every binary field with width, unit, offset base and validation.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.9. Map SOURCE §69 — Assessing architectural decisions

[SOURCE.md L5251–L5280](SOURCE.md#L5251-L5280); owners: ddm-spec; architecture §16.1; evidence target: Resolve or explicitly track each of the seventeen architecture questions.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.10. Map SOURCE §70 — Final deliverables

[SOURCE.md L5281–L5359](SOURCE.md#L5281-L5359); owners: ddm-conformance; architecture §14.1; evidence target: Link each actual component status to test or specification evidence.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 17.6.11. Map SOURCE §71 — DDM's core design manifesto

[SOURCE.md L5360–L5411](SOURCE.md#L5360-L5411); owners: ddm-spec; architecture §1.2; evidence target: Review a proposed new feature against all twenty design principles.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

## 18. Current draft grammar inventory

Draft inventory only, not approved grammar.

### 18.1. BOOTSTRAP-DRAFT.md existing grammar inventory

Existing text preserved. Checked means documented draft only.

#### 18.1.1. Draft documents Header

[BOOTSTRAP-DRAFT.md L5–L9](BOOTSTRAP-DRAFT.md#L5-L9); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.2. Draft documents Body and access

[BOOTSTRAP-DRAFT.md L11–L19](BOOTSTRAP-DRAFT.md#L11-L19); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.3. Draft documents StandardDDM list-root candidate

[BOOTSTRAP-DRAFT.md L21–L40](BOOTSTRAP-DRAFT.md#L21-L40); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.4. Draft documents PackedDDM scalar sequence candidate

[BOOTSTRAP-DRAFT.md L42–L56](BOOTSTRAP-DRAFT.md#L42-L56); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.5. Draft documents Offset-indexed StandardDDM lists

[BOOTSTRAP-DRAFT.md L58–L71](BOOTSTRAP-DRAFT.md#L58-L71); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.6. Draft documents Schema-directed record sequences

[BOOTSTRAP-DRAFT.md L73–L91](BOOTSTRAP-DRAFT.md#L73-L91); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.7. Draft documents Mixed-profile ContainerDDM candidate

[BOOTSTRAP-DRAFT.md L93–L121](BOOTSTRAP-DRAFT.md#L93-L121); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.8. Draft documents Section-root references

[BOOTSTRAP-DRAFT.md L114–L121](BOOTSTRAP-DRAFT.md#L114-L121); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.9. Draft documents StandardDDM mixed root

[BOOTSTRAP-DRAFT.md L123–L144](BOOTSTRAP-DRAFT.md#L123-L144); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.10. Draft documents Nullable and optional SchemaDDM records

[BOOTSTRAP-DRAFT.md L133–L144](BOOTSTRAP-DRAFT.md#L133-L144); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.1.11. Review and ratify applicable grammar in BOOTSTRAP-DRAFT.md

Review exact field rules, compatibility, open decisions and independent positive/negative fixtures. Publish only after approval.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 18.2. FORMAT-1.1.md existing grammar inventory

Existing text preserved. Checked means documented draft only.

#### 18.2.1. Draft documents Bootstrap and feature envelopes

[FORMAT-1.1.md L3–L26](FORMAT-1.1.md#L3-L26); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.2. Draft documents Nested StandardDDM values

[FORMAT-1.1.md L28–L48](FORMAT-1.1.md#L28-L48); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.3. Draft documents List-root field registry

[FORMAT-1.1.md L50–L69](FORMAT-1.1.md#L50-L69); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.4. Draft documents Additional scalar values

[FORMAT-1.1.md L71–L89](FORMAT-1.1.md#L71-L89); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.5. Draft documents PackedDDM run-length encoded sequence

[FORMAT-1.1.md L91–L102](FORMAT-1.1.md#L91-L102); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.6. Draft documents PackedDDM bit-packed UINT sequence

[FORMAT-1.1.md L104–L112](FORMAT-1.1.md#L104-L112); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.7. Draft documents PackedDDM dictionary sequence

[FORMAT-1.1.md L114–L124](FORMAT-1.1.md#L114-L124); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.8. Draft documents MAP and SET with scalar identities

[FORMAT-1.1.md L126–L141](FORMAT-1.1.md#L126-L141); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.9. Draft documents SchemaDDM defaults

[FORMAT-1.1.md L143–L155](FORMAT-1.1.md#L143-L155); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.10. Draft documents SchemaDDM fixed prefix and offset-indexed tail

[FORMAT-1.1.md L157–L167](FORMAT-1.1.md#L157-L167); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.11. Draft documents Chunked BlobDDM

[FORMAT-1.1.md L169–L196](FORMAT-1.1.md#L169-L196); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.12. Draft documents Authenticated ContainerDDM sections

[FORMAT-1.1.md L198–L214](FORMAT-1.1.md#L198-L214); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.13. Draft documents Canonical value bytes

[FORMAT-1.1.md L216–L237](FORMAT-1.1.md#L216-L237); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.14. Draft documents Persistent snapshot deltas

[FORMAT-1.1.md L239–L254](FORMAT-1.1.md#L239-L254); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.15. Draft documents Dynamic and opaque fields

[FORMAT-1.1.md L256–L270](FORMAT-1.1.md#L256-L270); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.16. Draft documents SchemaDDM capacity slots with overflow storage

[FORMAT-1.1.md L272–L348](FORMAT-1.1.md#L272-L348); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.17. Draft documents SchemaDDM mode 12 with presence and capacity

[FORMAT-1.1.md L288–L315](FORMAT-1.1.md#L288-L315); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.18. Draft documents Authenticated BlobDDM chunks

[FORMAT-1.1.md L317–L348](FORMAT-1.1.md#L317-L348); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.19. Draft documents Document-local custom type registry

[FORMAT-1.1.md L350–L401](FORMAT-1.1.md#L350-L401); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.2.20. Review and ratify applicable grammar in FORMAT-1.1.md

Review exact field rules, compatibility, open decisions and independent positive/negative fixtures. Publish only after approval.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 18.3. SCHEMA-CATALOG-1.md existing grammar inventory

Existing text preserved. Checked means documented draft only.

#### 18.3.1. Draft documents Schema catalog entry format 1

[SCHEMA-CATALOG-1.md L1–L27](SCHEMA-CATALOG-1.md#L1-L27); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.3.2. Review and ratify applicable grammar in SCHEMA-CATALOG-1.md

Review exact field rules, compatibility, open decisions and independent positive/negative fixtures. Publish only after approval.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

### 18.4. IMMUTABLE-STORAGE.md existing grammar inventory

Existing text preserved. Checked means documented draft only.

#### 18.4.1. Draft documents Snapshot manifest version 1

[IMMUTABLE-STORAGE.md L14–L41](IMMUTABLE-STORAGE.md#L14-L41); review applicable rules before ratification.

**Acceptance:** Named baseline artifact/scope/mapping observed; not new normative approval or test evidence.

#### 18.4.2. Review and ratify applicable grammar in IMMUTABLE-STORAGE.md

Review exact field rules, compatibility, open decisions and independent positive/negative fixtures. Publish only after approval.

**Acceptance:** Record exact reviewed rule or explicit blocker, applicable version and old/new compatibility, independent expected cases and verified evidence before checking.

## Historical material

The original coarse roadmap is preserved in [docs/ROADMAP-LEGACY.md](docs/ROADMAP-LEGACY.md). SOURCE.md, DESIGN.md, COVERAGE.md, ROADMAP-PROGRAM.md and existing grammar files are preserved unchanged. Historical examples do not supersede approved rules.
