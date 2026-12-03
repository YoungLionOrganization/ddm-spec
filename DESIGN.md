# ddm-spec design requirements and engineering notes

The worked guidance below expands the architecture brief for this component. The numbered sections that follow preserve its requirements, examples and draft alternatives. Consult the [decision report](https://github.com/YoungLionOrganization/ddm-spec/blob/main/DECISIONS.md) before treating a proposed allocation or encoding as stable.

## Reading the requirements as a specification editor

A grammar entry is ready for independent implementation when a reader can locate its start, determine its extent, interpret its value, and recover or stop on a specified error. Document all four for every descriptor. “Read the next integer” leaves three questions open: where its width comes from, whether it is signed, and how the reader bounds the read.

### Trace one byte sequence through the layers

Consider the payload `FF`. With a UINT field in a registry it represents 255 under the draft unsigned encoding. With a signed INT field using two's complement it represents −1. With a BYTES field it is a single uninterpreted octet. The registry selects the logical interpretation. A surrounding field length or schema defines how many bytes belong to this occurrence. A fixed-width array can obtain both pieces of metadata once from its descriptor. This resolves type and boundary independently without a per-value LENLEN field.

### Versioning review

| Change under review | Reader question | Evidence before adoption |
|---|---|---|
| Add a length-delimited optional section | Can an older reader locate the following section without understanding this payload? | Place a known section after the extension and verify both its offset and logical contents. |
| Introduce a required codec | Where is support declared before the first encoded value is consumed? | Confirm an unsupported-feature result without returning a partially decoded logical record. |
| Widen a local field ID | Which descriptor owns the width, and where does the new scope end? | Use neighboring sections with different widths and reuse the same local numeric ID. |
| Change schema layout but preserve field meaning | Which version selects the original offsets for old records? | Store both revisions and read through their declared layouts. |
| Move an object during compaction | Which identity is stable, and what revisions may still reference its old location? | Resolve references through old and new snapshots and compare the visible logical objects. |

### Benchmark and portability evidence

For a layout trade-off, report useful payload bytes and the full encoded size, including dictionaries, indexes, padding and validity data. Pair sequential scan throughput with random field access and a representative update that changes width. Record the value distribution, cache state, hardware, compiler and revision. Include raw values and measurement methodology so another implementation can repeat the comparison. A portability review should include non-native widths, unsigned arithmetic boundaries, byte order, unaligned input and an independent decode of at least one hand-annotated file.

---

# 1. Project purpose and vision
Design and develop DDM (Dynamic Data Model), a high-performance, extensible, dynamic binary data standard independent of programming language, operating system, and processor architecture. Build a database technology on that standard.

DDM is intended to serve purposes beyond providing a binary alternative to JSON. It should serve as a universal data technology that defines the logical meaning of data, its types, physical widths, relationships, references, schemas, and metadata. It should also define functions where needed and storage architectures for different uses.

The goal is to bring the following capabilities under a common standard.

- General-purpose binary serialization.
- Dynamic and arbitrary-precision data types.
- Schema-based data storage.
- High-density binary data storage.
- Row-oriented data organization.
- Column-oriented data organization.
- Key-value storage.
- Graph and object relationships.
- Storage of large binary files.
- Persistent indexing.
- Time series.
- Multidimensional numerical data.
- Immutable data and snapshot systems.
- Incremental changes.
- Lazy loading and memory mapping.
- Portability of functions and data behavior.
- A standalone database engine with transaction support.
- Multiple physical data architectures in one file.

DDM must support different physical layouts for different purposes. All layouts must follow the same logical data model, type system, binary standard, and extensibility rules.

The project's priorities are low overhead, performance, security, portability, and support for dynamic data.

Use proven techniques from existing technologies where appropriate. Preserve DDM's architectural rules and avoid copying the design of an existing serialization format wholesale.

---

# 2. Project scope
The project should comprise the following independent components.

1. DDM Specification
2. DDM Core
3. DDM Binary Reader
4. DDM Binary Writer
5. DDM Type System
6. DDM Registry System
7. DDM Schema System
8. DDM Reference System
9. DDM Encoding System
10. DDM Profile System
11. DDM Storage Layer
12. DDM Function System
13. DDM Runtime and DDM-IR
14. DDM Analyzer
15. DDM Optimizer
16. DDM Converter
17. DDM Validator
18. DDM CLI
19. DDM Database Engine
20. DDM Query Language

The project must stand on its own. It must be possible to use it without any particular existing application or application-specific data modeling library.

The DDM standard must remain independent of any programming language's object model.

The reference implementation may use C++20 or a later standard if appropriate. The specification must define structures independently of the data structures particular to C++, Python, Rust, or any other language.

---

# 3. Architectural invariants
These rules define DDM. They must hold throughout development, including when optimizing for performance or simplifying implementation.

## 3.1. Logical type and physical width are independent

DDM MUST exclude separate logical data types such as the following.

```text
INT8
INT16
INT32
INT64
INT128

UINT8
UINT16
UINT32
UINT64
UINT128
```

DDM must define exactly two logical integer types.

```text
INT
UINT
```

Assign one Type ID to INT and one Type ID to UINT.

The Type ID must be independent of the number of bytes an integer occupies.

Example

```text
UINT, LENGTH = 1
UINT, LENGTH = 2
UINT, LENGTH = 3
UINT, LENGTH = 5
UINT, LENGTH = 17
UINT, LENGTH = 1000
```

All of these values share the same UINT type.

The same rule applies to INT.

Determine physical byte length from the VALUE's LENGTH field or from shared schema, block, column, array, or section metadata.

Supported widths must include 3, 5, 6, 7, 9, 11, 13, and other valid byte counts in addition to 1, 2, 4, and 8.

## 3.2. Dynamic growth

One of DDM's primary goals is to remove the representational limits of fixed-width integer systems.

Consider this value.

```text
UINT
LENGTH = 1
VALUE = 255
```

Adding 1 to this value must never yield 0.

The correct result is

```text
UINT
LENGTH = 2
VALUE = 256
```

Physical width must be able to grow while the type retains its identity.

Recording LENGTH alone cannot prevent arithmetic overflow.

DDM Core and the Runtime must meet these requirements.

- Use checked arithmetic.
- Check native integer operations for overflow.
- Switch to an arbitrary-precision representation when necessary.
- Prevent silent truncation.
- Prevent silent wraparound.
- Avoid signed overflow.
- Reject invalid native type conversions.

Implementations may store small integers in native processor types for performance. This implementation detail must preserve the binary standard's logical type system.

## 3.3. Avoid redundant metadata

Whenever the type of a VALUE has already been determined, DDM must omit repeated TYPE information.

In particular, the StandardDDM header must contain a Field Registry.

Example

```text
Field ID 01:
    Name = name
    Type = STRING

Field ID 02:
    Name = age
    Type = UINT

Field ID 03:
    Name = scope
    Type = LIST
```

Store these fields in the body in this form.

```text
ID | LENGTH | VALUE
```

The following structure is invalid for standard fields whose type is already known.

```text
ID | TYPE | LENGTH | VALUE
```

The ID already identifies the TYPE definition in the header.

Store TYPE only when the logical data type cannot be determined unambiguously from other metadata.

Example

```text
Heterogeneous list:

TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
```

A homogeneous list uses a common type.

```text
COMMON_TYPE

LENGTH | VALUE
LENGTH | VALUE
LENGTH | VALUE
```

A homogeneous fixed-width list also shares the element length.

```text
COMMON_TYPE
COMMON_LENGTH

VALUE
VALUE
VALUE
```

DDM's metadata optimization follows this principle.

**When a higher level reliably defines a piece of information, lower levels must omit redundant copies.**

Apply this principle to TYPE, LENGTH, FIELD_ID, SCHEMA_ID, ENCODING_ID, and other metadata fields.

## 3.4. LENGTH must always be determinable

The decoder must be able to determine the exact physical boundaries of every VALUE.

LENGTH may appear immediately before the VALUE, or the decoder may derive it from any of the following.

- Schema field width.
- Common element width.
- Column descriptor.
- Offset table.
- Slot descriptor.
- Block descriptor.
- Chunk descriptor.
- Fixed record layout.
- Bit-width descriptor.
- Encoding metadata.

Each VALUE may omit an explicit LENGTH, provided its length remains unambiguous.

## 3.5. Avoid per-VALUE LENLEN

The general binary format must exclude this arrangement.

```text
ID | LENLEN | LEN | VALUE
```

The header or the relevant section descriptor must specify in advance how many bytes encode LEN itself.

Example

```text
ID_WIDTH = 1
LENGTH_WIDTH = 2
```

The standard field layout then becomes

```text
ID:     1 byte
LENGTH: 2 bytes
VALUE:  LENGTH bytes
```

Repeating metadata such as LENLEN for every VALUE is prohibited.

A specific optimized encoding may use self-terminating variable-length metadata if it defines that encoding separately and explicitly. The general DDM format must remain free of any mandatory per-value LENLEN field.

---

# 4. Conceptual layers of DDM
Divide the DDM architecture into these independent layers.

```text
DDM Specification
        |
        v
DDM Logical Data Model
        |
        v
DDM Type / Schema / Registry System
        |
        v
DDM Encoding System
        |
        v
DDM Physical Profiles
        |
        v
DDM Storage and Access Layer
        |
        +----------------------+
        |                      |
        v                      v
DDM Runtime               DDM Database
```

Each concept has a distinct responsibility.

| Concept | Responsibility |
|---|---|
| Type | Logical meaning of the data |
| Width | Physical width of the data in bytes |
| Encoding | Physical representation of a VALUE |
| Profile | Physical organization of the data |
| Codec | Transformation applied to binary data |
| Schema | Logical and physical field rules |
| Storage semantics | Mutation, immutability, versioning |
| Access policy | Eager, lazy, mapped, or streaming access |
| Runtime | Functions and executable behavior |
| Database engine | Queries, persistent storage, and transactions |

Example

```text
TYPE            = UINT
PROFILE         = COLUMNAR
ENCODING        = FRAME_OF_REFERENCE
WIDTH_POLICY    = BLOCK_ADAPTIVE
COMPRESSION     = ZSTD
ACCESS_POLICY   = LAZY
STORAGE_MODE    = IMMUTABLE
```

This combination retains the same logical data type.

Some combinations may be invalid. Define the permitted combinations in a compatibility matrix.

---

# 5. Universal DDM Type System
Develop a shared Type Registry for standard and custom DDM data types.

A Type ID must identify the meaning of a data type independently of its physical size.

## 5.1. Type ID groups

Preserve the following classification.

```text
0x0*  Basic types
0x1*  Dynamic / composite types
0x2*  Additional dynamic types, if required
Remaining IDs: Custom and extension types
```

Keep the basic type groups separate.

Confirm the precise numeric ID assignments when drafting the specification.

Consider the following initial assignments.

| Type ID | Name | Description |
|---|---|---|
| 0x00 | NULL | Absence of a value |
| 0x01 | BOOL | Boolean |
| 0x02 | INT | Signed arbitrary-precision integer |
| 0x03 | UINT | Unsigned arbitrary-precision integer |
| 0x04 | FLOAT | Floating-point |
| 0x05 | STRING | Encoded character sequence |
| 0x06 | BYTES | Raw binary |
| 0x07 | DECIMAL | Exact decimal number |
| 0x08 | TIMESTAMP | Temporal instant |
| 0x09 | DURATION | Temporal duration |
| 0x0A–0x0F | RESERVED | Future basic types |
| 0x10 | RECORD | Object keyed by Field ID |
| 0x11 | LIST | Ordered collection |
| 0x12 | MAP | Key-value collection |
| 0x13 | SET | Collection of unique elements |
| 0x14 | TUPLE | Positional composite data |
| 0x15 | REFERENCE | Object reference |
| 0x16 | FUNCTION_REF | Function reference |
| 0x17 | FUNCTION | Function definition |
| 0x18 | TENSOR | Multidimensional data |
| 0x19 | UNION | One of several alternative types |
| 0x1A | EXTENSION | Extensible data definition |

These assignments are an initial proposal.

Document the following for each new type.

- Logical meaning.
- Valid VALUE encodings.
- Minimum and maximum valid lengths.
- Nullability.
- Canonical representation.
- Equality semantics.
- Ordering semantics.
- Hash semantics.
- Whether it contains references or nested data.
- Compatibility with each profile.

## 5.2. INT encoding

Evaluate two's complement binary encoding for INT and define the chosen encoding precisely in the reference specification.

Little-endian is the proposed initial byte order.

```text
Value       LENGTH       Binary

0           1            00
127         1            7F
128         2            80 00
255         2            FF 00
-1          1            FF
-128        1            80
-129        2            7F FF
-256        2            00 FF
```

Dynamic and canonical encodings must remove redundant sign-extension bytes.

A fixed-width encoding must sign-extend the value to the physical width specified by the schema.

Signed integer comparison must account for numeric order. Ordinary byte sequence comparison is insufficient.

## 5.3. UINT encoding

Store UINT as an unsigned binary integer.

Examples

```text
0       -> 00
255     -> FF
256     -> 00 01
65536   -> 00 00 01
```

The value 18,446,744,073,709,551,616 has this encoding.

```text
00 00 00 00 00 00 00 00 01
```

Its LENGTH is 9 bytes.

Canonical encoding must remove redundant high-order zero bytes.

Define the canonical representation of zero explicitly. The initial proposal is a single `00` byte.

Converting a negative INT to UINT must never happen silently.

## 5.4. FLOAT encoding

Keep a single logical FLOAT Type ID across physical widths.

Use metadata to express the width, as in these examples.

```text
TYPE = FLOAT
ENCODING = IEEE754
BYTE_LENGTH = 4
```

Another width uses the same type.

```text
TYPE = FLOAT
ENCODING = IEEE754
BYTE_LENGTH = 8
```

The length of a FLOAT alone may be insufficient to determine all floating-point semantics.

Define each of the following explicitly.

- Exponent and mantissa layout.
- IEEE 754 conformance.
- NaN.
- Infinity.
- Signed zero.
- Subnormal values.
- Precision.
- Rounding policy.
- Canonical NaN policy.
- Alternative high-precision floating-point encodings.

Dynamic FLOAT widths do not guarantee an automatic, lossless increase in precision at every operation. Define an arithmetic precision policy separately.

## 5.5. DECIMAL encoding

Use DECIMAL particularly in systems that require exact decimal arithmetic.

One possible logical representation is

```text
VALUE = COEFFICIENT × 10^EXPONENT
```

Example

```text
12.345
COEFFICIENT = 12345
EXPONENT = -3
```

Both the coefficient and the exponent must support arbitrary-precision INT.

Specify the following.

- Scale.
- Precision.
- Canonical trailing-zero policy.
- Exact equality.
- Representation-preserving equality.
- Rounding mode.
- Overflow and resource limits.

DECIMAL and FLOAT are distinct logical types.

## 5.6. STRING encoding

Evaluate UTF-8 as the default text encoding for STRING and establish the default in the specification.

LENGTH must count encoded bytes, independently of the number of Unicode characters.

Examples

```text
Ali       = 3 bytes
YoungLion = 9 bytes
Çağ       = 5 bytes
🦁        = 4 bytes
```

A STRING may contain a `00` byte. General DDM storage must support strings independently of null termination.

Reject invalid UTF-8 explicitly or apply a separate validation policy defined in the specification.

Unicode normalization must never silently alter data.

Define STRING equality and collation rules separately at the database layer.

## 5.7. NULL, MISSING, and EMPTY

The following states must remain distinct.

```text
NULL
MISSING
EMPTY_STRING
EMPTY_LIST
EMPTY_MAP
ZERO
FALSE
```

Example

```text
NULL               -> TYPE NULL, LEN 0
Empty STRING       -> TYPE STRING, LEN 0
UINT zero          -> TYPE UINT, LEN 1, VALUE 00
```

Distinguish an absent schema field from a present field whose value is NULL.

Use a presence bitmap and a validity bitmap together when necessary.

---

# 6. Universal DDM File Header
Every DDM file must begin with a common bootstrap header so that a reader can recognize the format without prior knowledge of the file.

The header must provide the following information.

```text
Magic
Specification version
Profile ID
Profile version
Feature flags
Root mode
Byte order
ID width
TYPE width
LENGTH width
REFERENCE width
OFFSET width
Header length
Section directory information
Registry descriptors
Required feature information
Optional extensions
```

Require only the metadata a given file needs. Small files should support a minimal header, and more complex files should support an extensible header.

## 6.1. Bootstrap header

The decoder must know the necessary widths before reading variable-width metadata.

Certain fields in the initial header must therefore have fixed, predefined layouts.

An initial draft layout follows.

```text
Offset  Size  Field

0       4     Magic
4       1     Major version
5       1     Minor version
6       1     Profile ID
7       1     Base flags
8       1     ID_WIDTH
9       1     TYPE_WIDTH
10      1     LENGTH_WIDTH
11      1     REF_WIDTH
12      1     OFFSET_WIDTH
13      1     Root / options
14      2     Header length
```

The initial header occupies 16 bytes in total.

Example

```text
44 44 4D 00
01 00
01
00
01 01 02 01 02
00
10 00
```

This bootstrap layout is a draft. Consider the following when preparing the final specification.

- Support for extended Profile IDs.
- Profile version.
- Support for large headers.
- Header checksum.
- A distinction between required and optional features.
- Registry offsets.
- Section directory offset.
- Metadata namespaces.
- Header extension framing.

Headers may exceed 16 bytes. Keep header overhead to the amount needed.

## 6.2. Metadata widths

The following widths must be independent of one another.

```text
ID_WIDTH
TYPE_WIDTH
LENGTH_WIDTH
REF_WIDTH
OFFSET_WIDTH
```

Define additional width categories as needed.

```text
COUNT_WIDTH
SCHEMA_ID_WIDTH
PROFILE_ID_WIDTH
FUNCTION_ID_WIDTH
PAGE_ID_WIDTH
TRANSACTION_ID_WIDTH
SEQUENCE_WIDTH
```

Give a metadata category a separate width only when needed. Categories may share a width where appropriate and safe.

Metadata widths may be 1, 2, 3, 4, 5, 6, 8, or any other valid number of bytes.

Example

```text
ID_WIDTH = 1
TYPE_WIDTH = 1
LENGTH_WIDTH = 3
REF_WIDTH = 5
OFFSET_WIDTH = 6
```

TYPE_WIDTH describes the width of the type identifier. The VALUE has its own width.

LENGTH_WIDTH and the actual LENGTH are likewise independent.

## 6.3. Section-specific metadata

In ContainerDDM and segment-based DDM files, each section must be able to specify its own metadata widths.

Example

```text
Global Header
    Default ID_WIDTH = 2
    Default LENGTH_WIDTH = 4

Section 01
    Profile = STANDARD
    ID_WIDTH = 1
    LENGTH_WIDTH = 2

Section 02
    Profile = COLUMNAR
    ID_WIDTH = 2
    LENGTH_WIDTH = 3

Section 03
    Profile = BLOB
    OFFSET_WIDTH = 8
    LENGTH_WIDTH = 6
```

Section overrides must preserve the validity and unambiguous meaning of the global header.

Define metadata inheritance rules explicitly.

---

# 7. Registry System
Create a registry system to avoid storing the same DDM metadata repeatedly.

Consider the following registry categories.

```text
Field Registry
Type Registry
Schema Registry
Object Registry
Reference Registry
Function Registry
Dependency Registry
Encoding Registry
Profile Registry
Codec Registry
Resource Registry
```

Small, simple files need only a subset of the registries.

Include only the registries in use.

## 7.1. Field Registry

The Field Registry associates a field ID with its name and type.

Example

```text
ID  NAME        TYPE

01  name        STRING
02  age         UINT
03  scope       LIST
04  permissions LIST
05  account     RECORD
```

The Field Registry must also support the following optional metadata.

```text
Nullable
Optional
Default value
Logical constraints
Child schema reference
Container mode
Common element type
Allowed types
Preferred encoding
Field aliases
Version metadata
```

Individual fields may omit metadata that does not apply to them.

When the Field Registry maps a field ID to a known type, omit TYPE from the body.

Define a registry scoping mechanism that supports the following.

- A file-wide field registry.
- Section-local registry.
- Schema-local registry.
- Nested record context.
- Registry inheritance and overrides.

For example, ID 01 can identify different fields in two record schemas. The decoder must resolve the ID from its context.

Check for registry collisions, invalid IDs, and duplicate field definitions.

## 7.2. Type Registry

Custom types must have their own logical definitions.

Example

```text
Custom type: Color

Fields:
    red   UINT
    green UINT
    blue  UINT
    alpha UINT
```

The physical widths in this example are

```text
red:   1 byte
green: 1 byte
blue:  1 byte
alpha: 1 byte
```

Each component of Color uses the same standard UINT type.

A custom type must support definitions for the following.

- Stable type identity.
- Type namespace.
- Type version.
- Base representation.
- Schema.
- Constraints.
- Validation.
- Canonical representation.
- Serialization behavior.
- Optional function references.
- Optional dependency metadata.

The header must support the physical widths of custom type IDs.

Prevent collisions between global built-in IDs and file-local custom IDs.

## 7.3. Schema Registry

The Schema Registry defines reusable record and collection structures.

A schema may contain the following information.

```text
SCHEMA_ID
SCHEMA_VERSION
FIELD_COUNT

For each field:
    FIELD_ID
    LOGICAL_TYPE or FIELD_REGISTRY_REF
    REQUIRED / OPTIONAL
    NULLABLE
    DEFAULT_VALUE
    ENCODING
    WIDTH
    WIDTH_POLICY
    CONSTRAINTS
```

The schema may omit TYPE when the Field Registry already determines it unambiguously.

Support separate schemas for the logical data and its physical layout.

## 7.4. Object and Reference Registry

The reference system must work without native memory pointers.

References may be resolved using any of the following.

- Object ID.
- Section ID + Object ID.
- Page ID + Slot ID.
- Content hash.
- Relative offset.
- External resource identity.

A physical offset and a logical Object ID serve distinct purposes.

Logical references must remain valid when objects move.

Handle dangling references, invalid references, duplicate object IDs, and cyclic references as distinct cases.

---

# 8. StandardDDM root modes
StandardDDM must support roots beyond key-value records.

Support all three root modes described below.

## 8.1. Field root

The root consists entirely of fields.

```text
ROOT_MODE = FIELD

BODY:
    FIELD_COUNT

    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
```

Read TYPE from the header.

## 8.2. List root

The root may itself be a list.

```text
ROOT_MODE = LIST

BODY:
    LIST_DESCRIPTOR
    LIST_PAYLOAD
```

A list may be heterogeneous or homogeneous.

Heterogeneous list:

```text
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
```

Homogeneous variable-width list:

```text
COMMON_TYPE
COUNT

LENGTH | VALUE
LENGTH | VALUE
LENGTH | VALUE
```

Homogeneous fixed-width list:

```text
COMMON_TYPE
COMMON_WIDTH
COUNT

VALUE
VALUE
VALUE
```

Elements must omit any TYPE and LENGTH already supplied by the shared descriptor.

## 8.3. Mixed root

The root must be able to contain both fields and list content.

```text
ROOT_MODE = MIXED

FIELD_SECTION
LIST_SECTION
```

Each section must provide its own count, length, and required descriptor information.

Consider a separate ordered mixed layout when the relative order of fields and list items is meaningful.

An ordered mixed layout must define exactly how to distinguish a field from a list item.

The decoder must be able to parse input unambiguously.

## 8.4. Nested containers

DDM must support nested structures such as the following.

```text
RECORD
    LIST
        UINT
        STRING
        LIST
            BOOL
            MAP
            TUPLE
        RECORD
            REFERENCE
```

Each nested container must define its boundaries and supply the required type context.

A field in a RECORD may obtain its TYPE from the registry.

An element in a LIST may obtain its TYPE from a common element descriptor or from per-item metadata in a heterogeneous list.

Within a MAP, keys and values may each independently be homogeneous or heterogeneous in type.

A TUPLE may omit repeated TYPE information when the schema determines the type at each position.

---

# 13. DDM Encoding Registry
Encoding IDs and Type IDs must remain distinct.

Evaluate the following methods and develop a reusable encoding library.

| Encoding | Purpose |
|---|---|
| RAW | Basic binary representation |
| FIXED_WIDTH | Fixed element width |
| VARIABLE_WIDTH | Dynamic element width |
| INLINE_LENGTH | LENGTH immediately before the VALUE |
| OFFSET_TABLE | Table of offsets |
| WIDTH_TABLE | Table of lengths |
| DICTIONARY | Repeated values |
| RLE | Run-length encoding |
| DELTA | Differences between values |
| DELTA_OF_DELTA | Differences between successive differences |
| BITPACK | Bit-level encoding |
| BITMAP | Presence and validity |
| SPARSE | Sparse data |
| PREFIX | Shared prefix |
| FRONT_CODING | Optimization for sorted strings |
| ZIGZAG | Signed integer transformation |
| VARINT | Variable-length numeric encoding |
| BLOCK_ADAPTIVE | Block-specific width |
| FIXED_CAPACITY | Slot with room for growth |
| OVERFLOW_REF | External value reference |
| CHUNKED | Chunk-based storage |
| SMALL_INLINE | Inline small value |
| TILED | Tile-based storage |
| FRAME_OF_REFERENCE | Common numeric base |
| CANONICAL | Deterministic representation |

These methods include encodings, layout strategies, metadata techniques, and transformations.

Classify each method appropriately in the final registry.

Encodings may be combined.

Example

```text
UINT
    -> FRAME_OF_REFERENCE
    -> BITPACK
    -> COMPRESSION
```

Another possible combination uses STRING.

```text
STRING
    -> DICTIONARY
    -> RLE
    -> COMPRESSION
```

The decoding order must be precise and verifiable.

Global Encoding IDs and profile-local encoding IDs must be free of collisions.

---

# 14. DDM Physical Profiles
Design DDM to make at least these twenty architectures available to users.

Architectures may share binary decoders.

Some may be physical layouts, others composite storage profiles, storage semantics, or access policies.

Define the intended use and binary behavior of each.

| Profile | Proposed ID |
|---|---|
| StandardDDM | 0x01 |
| SchemaDDM | 0x02 |
| PackedDDM | 0x03 |
| RowPageDDM | 0x04 |
| ColumnarDDM | 0x05 |
| KeyValueDDM | 0x06 |
| IndexDDM | 0x07 |
| SortedRunDDM | 0x08 |
| JournalDDM | 0x09 |
| EventDDM | 0x0A |
| GraphDDM | 0x0B |
| ImmutableDDM | 0x0C |
| DeltaDDM | 0x0D |
| LazyDDM | 0x0E |
| MappedDDM | 0x0F |
| BlobDDM | 0x10 |
| SparseDDM | 0x11 |
| TimeSeriesDDM | 0x12 |
| TensorDDM | 0x13 |
| ContainerDDM | 0x14 |

These Profile ID assignments are provisional.

Profile IDs and Type IDs occupy distinct namespaces.

Prepare the following for each profile.

- Specification.
- Binary grammar.
- Header and descriptor.
- Hexadecimal example.
- Read algorithm.
- Write algorithm.
- Mutation algorithm.
- Overflow behavior.
- Validation rules.
- Random access characteristics.
- Memory consumption.
- Compatibility.
- Benchmark.
- Advantages and disadvantages.
- Real-world use cases.

---

# 34. ContainerDDM
ContainerDDM must combine all DDM architectures within a single file.

```text
UNIVERSAL HEADER
SECTION DIRECTORY
REGISTRIES

SECTION 01 -> StandardDDM
SECTION 02 -> SchemaDDM
SECTION 03 -> PackedDDM
SECTION 04 -> ColumnarDDM
SECTION 05 -> BlobDDM
SECTION 06 -> IndexDDM
SECTION 07 -> GraphDDM
SECTION 08 -> JournalDDM
```

A section descriptor may include:

```text
SECTION_ID
PROFILE_ID
PROFILE_VERSION
FLAGS
OFFSET
STORED_LENGTH
LOGICAL_LENGTH
WIDTH_CONFIGURATION
ENCODING_REFERENCE
CODEC_REFERENCE
REGISTRY_REFERENCE
CHECKSUM
```

Small sections must be able to use a minimal descriptor.

Simplified example with two sections:

```text
SECTION_COUNT:
02 00

DIRECTORY:
01 01 0E 00 06 00
02 03 14 00 08 00
```

Section 01 StandardDDM payload:

```text
01 00
01 01 00 14
```

The payload occupies 6 bytes. The registry identifies field 01 as UINT.

Section 02 PackedDDM payload:

```text
03
01 00
03 00
01 02 03
```

The payload occupies 8 bytes.

Directory offsets are relative to the start of the container payload.

Total size of the container payload:

```text
2 + 12 + 6 + 8 = 28 bytes
```

ContainerDDM must support:

- Independent section access.
- Section-local width configuration.
- Section-local registries.
- Shared registries.
- Cross-section references.
- Section replacement.
- Section append.
- Section compression.
- Section encryption.
- Section checksum.
- Nested containers within safe limits.
- Unknown optional section skipping.
- Required section validation.
- Lazy access.
- Streaming.
- Directory placement at the front or in the footer.
- Crash-safe root publication.

Cross-section references must remain valid after section relocation.

---

# 35. Distinguishing profiles, storage semantics, and access policies
Present the twenty profiles to users as meaningful architectural choices.

Use independent, reusable layers in the core design.

Example:

```text
Physical Profile = COLUMNAR

Storage Semantics = IMMUTABLE

Access Policy = MAPPED

Encoding = BLOCK_ADAPTIVE

Compression = NONE
```

The following combinations must be possible:

```text
GraphDDM + Immutable
PackedDDM + Mapped
ColumnarDDM + Lazy
SchemaDDM + Compressed
RowPageDDM + Checksummed
BlobDDM + Encrypted
SortedRunDDM + Immutable
ContainerDDM + Versioned
```

Do not create a new Profile ID for each combination.

A profile preset system may be provided.

A preset may combine several independent configuration settings.

---

# 39. DDM Compression, Encryption, and Integrity
Compression, encryption, and integrity operations must be independent of the logical Type ID.

Example:

```text
TYPE = STRING
ENCODING = DICTIONARY
COMPRESSION = ZSTD
ENCRYPTION = NONE
```

Create a codec registry.

Evaluate suitable compression algorithms:

```text
NONE
LZ4
ZSTD
DEFLATE
```

These algorithms need not all be mandatory runtime dependencies.

The basic DDM Core must work without compression.

Each compressed block must carry:

```text
STORED_LENGTH
LOGICAL_LENGTH
COMPRESSION_CODEC
CODEC_PARAMETERS
```

Encrypted blocks must use authenticated encryption.

Key management must have security policies independent of the file format.

Ensure nonce uniqueness and verify authentication tags.

Distinguish checksums from cryptographic authentication.

Possible integrity mechanisms include:

```text
CRC32C
Cryptographic hash
Authenticated encryption
Digital signature
Merkle root
```

A checksum can detect corruption. It cannot guarantee authenticity against an attacker.

---

# 40. Canonical Encoding
DDM must be able to map the same logical VALUE to a deterministic representation.

Canonical encoding is used for:

```text
Content hash
Deduplication
Unique index
Digital signature
Deterministic serialization
Cross-platform equality
```

Canonical rules:

- Minimal integer representation.
- Signed integer sign-extension policy.
- Deterministic field order in order-insensitive records.
- Map key ordering.
- Set element ordering.
- NaN canonicalization policy.
- Signed zero policy.
- DECIMAL trailing-zero policy.
- String normalization policy.
- Registry identity.
- Custom type identity.

Canonical hashing of cyclic graphs containing references requires a separate design.

Do not assume an ordinary recursive hash can safely hash every graph.

Keep the canonical logical hash separate from the physical binary hash.

---

# 62. Compatibility and versioning
Keep these version categories separate.

```text
Specification version
Profile version
Schema version
Physical layout version
Encoding version
Runtime version
Database format version
```

An older reader must be able to skip a new optional feature safely.

A reader must reject an operation that requires an unknown feature.

The specification must define the behavior for an unrecognized new Type ID.

An unknown VALUE may be preserved as opaque bytes when necessary. An application that does so must not claim to understand its contents.

The converter must never silently discard unknown fields.

Registry extensions must carry explicit framing and length information.

Use reserved IDs only for their designated purposes.

---

# 68. Specification writing rules
Distinguish binding rules from implementation recommendations in the specification.

Use normative terms where appropriate.

```text
MUST
MUST NOT
SHOULD
SHOULD NOT
MAY
```

Define an unambiguous grammar for each binary structure.

Specify the following for each field.

```text
Name
Offset or position
Width
Data interpretation
Byte order
Required or optional
Default
Validation rules
Compatibility behavior
```

The binary grammar for each profile must be understandable on its own.

Turn every example hex dump into an actual test vector.

Specify exactly whether each LENGTH denotes a byte count, an element count, a stored size, or a logical size.

Specify whether each OFFSET is relative to the file, section, block, or payload.

Reject ambiguous binary grammars.

---

# 69. Assessing architectural decisions
Analyze the entire brief before starting development.

Prepare an architecture decision report that answers these questions.

1. Which rules are immutable foundational decisions for DDM?
2. Which parts are still specification proposals?
3. Which metadata introduces unnecessary duplication?
4. Which profiles define actual physical layouts?
5. Which describe storage semantics?
6. Which describe access policies?
7. Which are reusable encodings?
8. Which binary examples require additional framing?
9. Which registries can be combined?
10. Which registries need separate namespaces?
11. Which features introduce unnecessary complexity for the first release?
12. Which features need to be specified in the first phase?
13. Which features can be deferred?
14. Which profile conversions are lossless?
15. Which combinations are invalid?
16. What security and compatibility risks exist?
17. Which test vectors are required for minimum conformance?

Propose improvements that preserve the user's foundational decisions.

Explain any simplification of unnecessary design elements. Retain the dynamic type system and the principle of inferring TYPE from the header.

---

# 71. DDM's core design manifesto
The final DDM system must follow these principles.

**First principle.** A data type is independent of its physical width in bytes.

**Second principle.** INT and UINT each retain their Type ID across widths.

**Third principle.** Store TYPE information only where required.

**Fourth principle.** When the header determines the type of a Field ID, standard field encoding contains only ID, LENGTH, and VALUE.

**Fifth principle.** In homogeneous collections, shared metadata determines TYPE.

**Sixth principle.** Fixed-width collections omit per-item repetition of TYPE and LENGTH.

**Seventh principle.** LENGTH can always be determined reliably.

**Eighth principle.** The general format excludes per-value LENLEN.

**Ninth principle.** The header and section descriptors determine metadata widths.

**Tenth principle.** The logical data model is independent of the physical storage architecture.

**Eleventh principle.** All DDM profiles use the same logical type system.

**Twelfth principle.** A DDM file may contain multiple DDM profiles.

**Thirteenth principle.** Handle growing data through safe growth, relocation, overflow storage, or an explicit error.

**Fourteenth principle.** Silent overflow, truncation, and wraparound are forbidden.

**Fifteenth principle.** References are independent of the programming language and native memory addresses.

**Sixteenth principle.** Functions can be transported with explicit, verifiable metadata.

**Seventeenth principle.** Opening a file does not imply executing a function.

**Eighteenth principle.** DDM DB supports multiple physical storage engines.

**Nineteenth principle.** Working mechanisms must provide database transactions, recovery, and index consistency.

**Twentieth principle.** Performance, security, low overhead, extensibility, and data integrity are fundamental engineering goals.
