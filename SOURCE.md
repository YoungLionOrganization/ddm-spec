# DDM — Dynamic Data Model
## Universal Binary Data Format, Storage Architecture, Runtime and Database Engine
### Master Architecture, Specification and Engineering Prompt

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

# 9. Complete StandardDDM binary example

Consider the following binary example as a baseline test vector.

Logical data

```text
name  = "Ali"
age   = 20
scope = "read"
```

Registry:

```text
01 = name,  STRING
02 = age,   UINT
03 = scope, STRING
```

This example uses the following settings.

```text
ID_WIDTH = 1
TYPE_WIDTH = 1
LENGTH_WIDTH = 2
REF_WIDTH = 1
OFFSET_WIDTH = 2
BYTE_ORDER = LITTLE_ENDIAN
```

Minimal registry entry layout

```text
FIELD_ID | TYPE_ID | NAME_LENGTH | NAME_BYTES
```

Registry binary:

```text
03 00

01 05 04 00 6E 61 6D 65
02 03 03 00 61 67 65
03 05 05 00 73 63 6F 70 65
```

The registry occupies 26 bytes including the entry count.

Including the example's 16-byte bootstrap header, the header size is

```text
16 + 26 = 42 bytes
```

Header length:

```text
2A 00
```

Body:

```text
03 00

01 03 00 41 6C 69
02 01 00 14
03 04 00 72 65 61 64
```

All fields omit TYPE in the body.

The body occupies 19 bytes.

The complete minimal example file occupies

```text
42 + 19 = 61 bytes
```

Complete example

```text
44 44 4D 00 01 00 01 00
01 01 02 01 02 00 2A 00

03 00

01 05 04 00 6E 61 6D 65
02 03 03 00 61 67 65
03 05 05 00 73 63 6F 70 65

03 00

01 03 00 41 6C 69
02 01 00 14
03 04 00 72 65 61 64
```

This example applies to the selected minimal header and registry grammar.

Regenerate the test vectors if the final specification changes the header framing.

---

# 10. List encodings in detail

The logical LIST type must have a single Type ID.

The following physical list layouts must all use that same LIST Type ID.

```text
HETEROGENEOUS
HOMOGENEOUS_VARIABLE
HOMOGENEOUS_FIXED
HOMOGENEOUS_OFFSET
HOMOGENEOUS_BLOCK_ADAPTIVE
SCHEMA_RECORD_SEQUENCE
```

These modes are LIST layout or encoding metadata.

## 10.1. Heterogeneous list

Logical data

```text
[UINT(255), STRING("Ali"), INT(-129)]
```

Item payload:

```text
03 01 00 FF
05 03 00 41 6C 69
02 02 00 7F FF
```

TYPE is necessary because each item may have a different type.

The container descriptor must supply the item count and indicate heterogeneous mode.

## 10.2. Homogeneous variable-width list

Logical data

```text
[255, 256, 65536]
```

Descriptor:

```text
ELEMENT_TYPE = UINT
MODE = HOMOGENEOUS_VARIABLE
COUNT = 3
```

Payload:

```text
01 00 FF
02 00 00 01
03 00 00 00 01
```

Elements omit TYPE because they share the same type.

## 10.3. Homogeneous fixed-width list

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 3
COUNT = 3
```

Payload:

```text
FF 00 00
00 01 00
00 00 01
```

Each item omits both TYPE and LENGTH.

## 10.4. Homogeneous offset list

Logical data

```text
["Ali", "YoungLion", "Çağ"]
```

Descriptor:

```text
ELEMENT_TYPE = STRING
COUNT = 3
OFFSET_WIDTH = 2
```

Offset table:

```text
00 00
03 00
0C 00
11 00
```

Payload:

```text
41 6C 69
59 6F 75 6E 67 4C 69 6F 6E
C3 87 61 C4 9F
```

Compute the LENGTH of an element as follows.

```text
OFFSET[i + 1] - OFFSET[i]
```

The offset table must contain N+1 entries.

Two equal consecutive offsets can represent an empty STRING.

NULL requires a separate validity bitmap.

## 10.5. MAP and TUPLE optimizations

A MAP descriptor must be able to specify the following properties independently.

```text
KEY_TYPE_MODE
COMMON_KEY_TYPE
KEY_WIDTH_POLICY

VALUE_TYPE_MODE
COMMON_VALUE_TYPE
VALUE_WIDTH_POLICY
```

For example, if all keys are STRING and all values are UINT, TYPE can be omitted from individual entries.

The type at each TUPLE position can be predetermined.

```text
Position 0: STRING
Position 1: UINT, WIDTH = 3
Position 2: BOOL
```

In this case, individual elements omit TYPE.

The specification must define equality, hashing, and uniqueness rules for SET.

---

# 11. DDM Schema System

The schema system must define data types and physical storage rules independently.

Example schema

```yaml
schema_id: 1
version: 1

fields:
  - id: 1
    name: user_id
    type: UINT
    encoding: FIXED_WIDTH
    byte_length: 3
    width_policy: GROW

  - id: 2
    name: age
    type: UINT
    encoding: FIXED_WIDTH
    byte_length: 1

  - id: 3
    name: name
    type: STRING
    encoding: INLINE_LENGTH
    length_width: 2

  - id: 4
    name: balance
    type: INT
    encoding: VARIABLE_WIDTH
```

The schema system must support the following features.

- Required fields.
- Optional fields.
- Nullable fields.
- Default values.
- Logical type constraints.
- Minimum and maximum values.
- Minimum and maximum encoded lengths.
- Fixed-width policy.
- Variable-width policy.
- Dynamic growth policy.
- Custom constraints.
- Nested schemas.
- Union types.
- Schema inheritance when needed.
- Field aliases.
- Field addition.
- Field removal.
- Field renaming.
- Schema migration.
- Schema versioning.
- Backward compatibility.
- Forward compatibility.
- Physical layout migration.

Preserve field IDs across schema migrations wherever possible.

Immediately reusing a deleted field's ID for a different logical field is hazardous. Define ID reuse rules explicitly.

## 11.1. Logical schema and physical schema

Example

```text
Logical:
    id = UINT
    name = STRING

Physical Layout Version 1:
    id WIDTH = 2
    name INLINE_LENGTH

Physical Layout Version 2:
    id WIDTH = 3
    name OFFSET_TABLE
```

The physical layout may evolve while the logical schema stays the same.

A physical optimization must therefore be possible without incrementing the logical schema version.

## 11.2. Width overflow policy

Support the following policies.

```text
STRICT
VALUE_GROW
BLOCK_GROW
SCHEMA_GROW
OVERFLOW_REF
RELOCATE
NEW_SEGMENT
```

When a value exceeds the current width, both decoder and writer must prevent silent truncation.

For example, writing 16,777,216 to a 3-byte UINT field requires 4 bytes.

The policy determines which action to take.

- Reject the operation with an explicit error.
- Create a new physical schema.
- Create a new block.
- Relocate the record.
- Use overflow storage.
- Convert the field to a variable-width encoding.

Older records must remain readable using their own layout metadata.

---

# 12. Variable-length data storage

Develop reusable encoding methods for STRING, BYTES, dynamic INT and UINT, nested RECORD, LIST, and other variable-length values.

## 12.1. Inline Length

```text
LENGTH | VALUE
```

Omit TYPE when the context already determines it.

This layout is simple.

Without an offset index, random access may require scanning preceding records.

## 12.2. Offset Table

```text
OFFSET[0]
OFFSET[1]
...
OFFSET[N]

VALUE_PAYLOAD
```

The length of a VALUE is the difference between its two bounding offsets.

Offsets must be nondecreasing and stay within the payload boundaries.

## 12.3. Width Table

```text
WIDTH[0]
WIDTH[1]
...
WIDTH[N-1]

VALUE_PAYLOAD
```

Store the lengths separately from the payload.

A prefix sum, checkpoint, or auxiliary offset index can support random access.

## 12.4. Fixed Capacity

```text
ACTUAL_LENGTH
RESERVED_CAPACITY_BYTES
```

Example

```text
Capacity = 8
Actual length = 3
Value = Ali
```

Binary:

```text
03 00 | 41 6C 69 00 00 00 00 00
```

Distinguish padding from actual data.

## 12.5. Dictionary Encoding

Store each distinct repeated value only once in the dictionary.

```text
00 -> admin
01 -> user
02 -> moderator
```

Payload:

```text
00 01 01 02 01 00 01 01
```

The context can determine the TYPE and LENGTH of a dictionary entry.

The dictionary index width is independent of the data's Type ID.

## 12.6. Overflow Reference

Values that exceed a given capacity may reside in a separate overflow block.

The inline descriptor must explicitly distinguish an inline VALUE from a reference to an external block.

```text
MODE_INLINE
MODE_OVERFLOW_REF
```

Overflow storage is especially important for RowPageDDM, KeyValueDDM, and DDM DB.

## 12.7. Chunked Value

A large VALUE can use the following structure.

```text
TOTAL_LOGICAL_LENGTH
CHUNK_COUNT
CHUNK_DIRECTORY
CHUNK_PAYLOADS
```

Each chunk must allow independent access and, when required, independent compression.

## 12.8. Small Value Optimization

Small values may fit directly in a descriptor, avoiding a separate allocation or external block.

Specify the inline capacity and the actual LENGTH explicitly.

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

# 15. StandardDDM

StandardDDM is the general-purpose DDM architecture designed for maximum flexibility.

Its basic binary field layout follows.

```text
HEADER:
    Field Registry
    Type Registry, if needed
    Root descriptor

BODY:
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
```

Omit TYPE from the body if the Field Registry determines it.

For a dynamic or union field, store a runtime type discriminator only if necessary.

Example

```text
Field 01 = name, STRING

01 03 00 41 6C 69
```

```text
Field 02 = age, UINT

02 01 00 14
```

The width of a VALUE in StandardDDM may vary by record.

When a new field definition is needed, update the registry or create a registry extension segment.

StandardDDM must support the following.

- Heterogeneous records.
- Nested records.
- Homogeneous lists.
- Heterogeneous lists.
- Maps.
- Sets.
- Tuples.
- Custom types.
- References.
- Optional schema validation.
- Unknown optional field preservation.
- Field lookup.
- Streaming decode.
- Optional index.

StandardDDM can support mutations without guaranteeing an in-place update for every operation.

Options include rewriting the file, appending a segment, or relocating data.

---

# 16. SchemaDDM

SchemaDDM stores recurring data structures using a shared schema.

Example

```text
Schema 01:
    Field 01: UINT, WIDTH = 3
    Field 02: UINT, WIDTH = 1
    Field 03: STRING, INLINE_LENGTH
```

Record:

```text
00 01 00 | 14 | 03 00 | 41 6C 69
```

The record decodes to

```text
Field 01 = 256
Field 02 = 20
Field 03 = Ali
```

Individual records omit the Field ID and TYPE.

Fixed fields also omit LENGTH because the schema supplies it.

Variable fields may use INLINE_LENGTH, OFFSET_TABLE, FIXED_CAPACITY, or OVERFLOW_REF.

SchemaDDM must support different record layouts.

- Fixed-width record.
- Variable-width record.
- Fixed prefix + variable tail.
- Offset-indexed record.
- Nullable record.
- Sparse optional record.
- Hybrid dynamic fields.
- Versioned record.

In particular, evaluate a layout with a fixed prefix and a variable tail.

Example

```text
RECORD HEADER
FIXED FIELDS
VARIABLE FIELD DIRECTORY
VARIABLE DATA
```

Readers can access fixed fields directly by offset.

Readers can locate variable fields through the directory.

---

# 17. PackedDDM

PackedDDM aims to maximize binary density and minimize repeated metadata.

## 17.1. Fixed-width sequence

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 3
COUNT = 4
```

Payload:

```text
0A 00 00
14 00 00
00 01 00
00 00 01
```

The shared descriptor supplies TYPE and LENGTH for every element.

Random access:

```text
offset = payload_start + index * element_width
```

## 17.2. Variable-width sequence

```text
ELEMENT_TYPE = UINT
COUNT = 4
```

Payload:

```text
01 00 0A
01 00 14
02 00 00 01
03 00 00 00 01
```

## 17.3. Block-adaptive sequence

Divide a collection into multiple blocks.

```text
BLOCK 0:
    TYPE = UINT
    WIDTH = 1
    COUNT = 1000

BLOCK 1:
    TYPE = UINT
    WIDTH = 2
    COUNT = 1000

BLOCK 2:
    TYPE = UINT
    WIDTH = 3
    COUNT = 1000
```

If collection-wide metadata supplies TYPE, omit it from the individual blocks.

One large VALUE must never force the entire collection to adopt a wider representation.

## 17.4. FixedRecordArray

Records with the same fixed-width schema must be storable as one contiguous binary array.

```text
RECORD_WIDTH = 12
RECORD_COUNT = N

RECORD_0
RECORD_1
RECORD_2
...
```

Schema offsets give access to the fields within a record.

Investigate PackedDDM optimizations for SIMD, cache locality, sequential scanning, and memory mapping.

Develop safe decoding algorithms for non-native widths such as 3 or 5 bytes.

---

# 18. RowPageDDM

Optimize RowPageDDM for disk-based record management and the OLTP storage engine of DDM DB.

Use slotted pages.

```text
PAGE START
+---------------------------+
| Page Header               |
+---------------------------+
| Slot Directory            |
| Slot 0: Offset, Length    |
| Slot 1: Offset, Length    |
+---------------------------+
| Free Space                |
+---------------------------+
| Record Payloads           |
+---------------------------+
PAGE END
```

Page size must be configurable.

Example page sizes

```text
4 KiB
8 KiB
16 KiB
32 KiB
64 KiB
```

Support sizes beyond these examples.

A page header may contain the following information.

```text
PAGE_ID
PAGE_TYPE
PAGE_VERSION
PAGE_GENERATION
SLOT_COUNT
FREE_SPACE_START
FREE_SPACE_END
PAGE_LSN
CHECKSUM
FLAGS
```

Slot directory:

```text
RECORD_OFFSET
RECORD_LENGTH
SLOT_GENERATION
SLOT_FLAGS
```

Record:

```text
SCHEMA_REFERENCE
RECORD_METADATA
FIELD_PAYLOAD
```

Simplified 32-byte page example

```text
0000: 01 01 02 00 10 00 16 00
0008: 16 00 05 00 1B 00 05 00
0010: 00 00 00 00 00 00
0016: 01 00 01 00 14
001B: 01 01 01 00 19
```

The first 8 bytes form the header. The next 8 bytes form the slot directory.

Slot identity must survive record relocation.

When a STRING or UINT grows, follow these steps.

1. Check the current slot capacity.
2. Check the free space on the page.
3. Relocate the record if necessary.
4. Update the slot offset.
5. Use an overflow page if needed.
6. Preserve referential integrity.
7. Update transaction and recovery metadata.

Develop mechanisms for page compaction, fragmentation management, free-space maps, and vacuuming.

---

# 19. ColumnarDDM

ColumnarDDM must organize physical storage by column.

Example data

```text
id       name      age
1        Ali       20
256      Ece       NULL
65536    Çağ       21
```

Logical schema

```text
id:   UINT
name: STRING
age:  UINT, nullable
```

Physical column descriptors:

```text
id:
    TYPE = UINT
    ENCODING = FIXED_WIDTH
    WIDTH = 3

name:
    TYPE = STRING
    ENCODING = OFFSET_TABLE

age:
    TYPE = UINT
    ENCODING = FIXED_WITH_VALIDITY
    WIDTH = 1
```

If the schema determines TYPE, the column directory may omit it.

A self-describing column section may include an independent TYPE definition. Determine whether one is needed from the context in which the section must be read.

## 19.1. Columnar layout

```text
COLUMNAR HEADER

SCHEMA_REFERENCE
COLUMN_COUNT
ROW_COUNT

COLUMN_DIRECTORY
    FIELD_ID
    ENCODING
    WIDTH
    OFFSET
    LENGTH

COLUMN_BLOCKS
```

A column descriptor may include TYPE or TYPE_REFERENCE when needed.

## 19.2. UINT column

```text
TYPE = UINT
WIDTH = 3
COUNT = 3

01 00 00
00 01 00
00 00 01
```

The payload occupies 9 bytes.

Individual values omit TYPE and WIDTH.

## 19.3. STRING column

```text
VALUES:
    Ali
    Ece
    Çağ
```

Offset table:

```text
00 00 03 00 06 00 0B 00
```

Data:

```text
41 6C 69
45 63 65
C3 87 61 C4 9F
```

The offset table occupies 8 bytes and the STRING data occupies 11 bytes.

The total is 19 bytes.

## 19.4. Nullable UINT column

```text
VALUES:
    20
    NULL
    21
```

Validity bitmap:

```text
00000101
```

Hexadecimal:

```text
05
```

Data:

```text
14 00 15
```

Complete payload

```text
05 14 00 15
```

The `00` in the NULL slot must never be interpreted as a VALUE.

## 19.5. Complete ColumnarDDM binary example

Each column descriptor in this example includes a TYPE field so that it can be read independently.

Local encoding codes

```text
01 = FIXED_WIDTH
02 = OFFSET_TABLE
03 = FIXED_WITH_VALIDITY
```

Column header:

```text
01
03 00
03 00
```

Column directory:

```text
01 03 01 03 00 20 00 09 00
02 05 02 00 00 29 00 13 00
03 03 03 01 00 3C 00 04 00
```

Each directory entry has this layout.

```text
FIELD_ID | TYPE | ENCODING | WIDTH | OFFSET | LENGTH
```

Payload:

```text
0000: 01 03 00 03 00 01 03 01 03 00 20 00 09 00 02 05
0010: 02 00 00 29 00 13 00 03 03 03 01 00 3C 00 04 00
0020: 01 00 00 00 01 00 00 00 01 00 00 03 00 06 00 0B
0030: 00 41 6C 69 45 63 65 C3 87 61 C4 9F 05 14 00 15
```

The total is 64 bytes.

This size excludes the global header and registries.

An optimized, schema-dependent version of this example may omit the TYPE fields from the column directory as well.

## 19.6. Row groups

It must be possible to store one million records across multiple column blocks.

```text
ROW_GROUP 0
    id WIDTH = 1

ROW_GROUP 1
    id WIDTH = 2

ROW_GROUP 2
    id WIDTH = 3

ROW_GROUP 3
    id WIDTH = 4
```

The logical column type remains UINT across all groups.

Each row group may carry its own encoding and compression metadata.

ColumnarDDM must support the following features.

- Column projection.
- Predicate pushdown.
- Zone maps.
- Block-level minimum and maximum.
- Null counts.
- Dictionary statistics.
- Vectorized scanning.
- Late materialization.
- Column pruning.
- Adaptive integer width.
- Variable-width STRING.
- Nested columns.
- List columns.
- Optional field bitmap.
- Block compression.
- Immutable column blocks.
- Update delta blocks.
- Compaction.

For nested LIST and RECORD columns, define the parent-child relationships for offsets, presence, and validity.

Updating a variable-width STRING must be possible without rewriting the entire file. Evaluate block-level replacement or delta storage.

---

# 20. KeyValueDDM

KeyValueDDM must optimize direct access to a VALUE by key.

A key can have types other than STRING.

Valid key types may include:

```text
STRING
INT
UINT
BYTES
TUPLE
Supported custom canonical types
```

Example of a heterogeneous key-value entry:

```text
KEY_TYPE | KEY_LENGTH | KEY
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Binary:

```text
05 01 00 61 | 03 01 00 FF
05 01 00 62 | 03 02 00 00 01
```

Omit TYPE when a shared descriptor determines the key and VALUE types.

KeyValueDDM may include the following components:

```text
HASH_DIRECTORY
BUCKETS
KEY_VALUE_BLOCKS
OVERFLOW_STORAGE
FREE_SPACE_MANAGER
```

Resolving a hash collision requires checking logical key equality as well as comparing hashes.

When a value grows, the implementation may relocate it or use an append-only update.

Develop a persistent hash table with dynamic resizing, bucket splitting, and collision management.

---

# 21. IndexDDM

IndexDDM must represent persistent index data structures.

Evaluate the following index types and integrate them into a common Index Profile infrastructure:

```text
BTree
BPlusTree
Hash
Inverted
Bitmap
Composite
Prefix
Spatial
Vector
NestedPath
Unique
```

Example of a B+ tree leaf:

```text
KEY_TYPE = UINT
KEY_WIDTH = 3
ENTRY_COUNT = 3

01 00 00 | 01
00 01 00 | 04
00 00 01 | 06
```

Each entry has this layout:

```text
KEY | RECORD_REFERENCE
```

The metadata specifies the common key type and width, so individual keys carry no TYPE or LENGTH prefix.

Variable-width keys may use an offset table or length-prefixed entries.

IndexDDM must support:

- Internal nodes.
- Leaf nodes.
- Node splitting.
- Node merging.
- Root replacement.
- Range scans.
- Duplicate keys.
- Unique keys.
- Composite keys.
- Prefix compression.
- Posting lists.
- Stable record references.
- Index checksums.
- Index versioning.
- Transaction visibility.
- Recovery.

Do not sort integers by directly comparing their little-endian byte sequences lexicographically.

The comparator must understand the logical data type.

Different physical widths for the same UINT value must compare as logically equal.

Example:

```text
01
01 00
01 00 00
```

All three encodings represent the UINT value 1.

---

# 22. SortedRunDDM

SortedRunDDM is an immutable sorted segment format for LSM trees and log-structured storage engines.

Architecture:

```text
Mutable MemTable
        |
        v
Immutable MemTable
        |
        v
SortedRunDDM Segment
        |
        v
Compaction
```

Each segment may contain:

```text
RUN_HEADER
DATA_BLOCKS
SPARSE_INDEX
BLOOM_FILTER
BLOCK_STATISTICS
FOOTER
```

Example entry:

```text
KEY_LENGTH | KEY | SEQUENCE | OPERATION
VALUE_TYPE | VALUE_LENGTH | VALUE
```

The key type may come from a shared descriptor.

Support both PUT and DELETE operations.

A delete may use a tombstone.

Define version ordering explicitly.

Compaction must:

- Merge older versions.
- Preserve versions required by active snapshots.
- Avoid discarding tombstones prematurely.
- Be crash-safe.
- Update the manifest atomically.

Prepare benchmarks for read amplification, write amplification, and space amplification.

---

# 23. JournalDDM

Use JournalDDM for DDM DB's crash recovery and durability infrastructure.

Use append-only, framed journal records.

Example:

```text
LSN | TX_ID | OPERATION | LENGTH | PAYLOAD | CHECKSUM
```

Operation types:

```text
BEGIN
INSERT
UPDATE
DELETE
COMMIT
ABORT
CHECKPOINT
PAGE_UPDATE
COMPENSATION
```

Simplified binary fragment:

```text
64 00 00 | 07 | 01 | 00 00
65 00 00 | 07 | 02 | 05 00 | 2A 03 01 00 14
66 00 00 | 07 | 03 | 00 00
```

The implementation must precisely define:

- Record framing.
- Journal version.
- Transaction identity.
- Target record or page identity.
- Undo and redo information.
- Checksums.
- Truncated record detection.
- Segment sequence.
- Flush ordering.

JournalDDM alone provides no transaction guarantees.

Design the recovery algorithm in conjunction with the transaction manager, the durable commit policy, and the operating system's flush behavior.

---

# 24. EventDDM

EventDDM stores the application's logical events.

Keep JournalDDM and EventDDM separate.

JournalDDM serves physical or logical database recovery.

EventDDM records domain event history.

Example:

```text
InitialValue = 100
ValueAdded   = 20
ValueRemoved = 5
```

Binary event fragment:

```text
EVENT_ID | OBJECT_REF | TYPE | LENGTH | VALUE

01 01 03 01 00 64
02 01 03 01 00 14
03 01 03 01 00 05
```

Omit TYPE when the event schema specifies the event payload type in advance.

EventDDM must be able to support:

- Event ordering.
- Event ID.
- Aggregate identity.
- Timestamp.
- Event schema version.
- Snapshot.
- Replay.
- Idempotency metadata.
- Retention policy.

Replay must avoid arbitrary external side effects.

---

# 25. GraphDDM

GraphDDM must represent data as an object graph.

Objects must be able to reference each other, and GraphDDM must support cyclic graphs.

```text
OBJECT 01 -> OBJECT 02
OBJECT 02 -> OBJECT 01

OBJECT 01 -> OBJECT 03
OBJECT 02 -> OBJECT 03
```

Object Registry:

```text
01 = Object A
02 = Object B
03 = Shared Object C
```

Edge Registry:

```text
01 = FRIEND
02 = MEMBER_OF
```

Edge payload:

```text
01 01 02
02 01 01
01 02 03
02 02 03
```

Entry:

```text
SOURCE_REF | EDGE_TYPE | TARGET_REF
```

Evaluate the following features for GraphDDM:

- Directed edges.
- Undirected edges.
- Edge properties.
- Node properties.
- Shared object identity.
- Cyclic references.
- Adjacency lists.
- Adjacency blocks.
- CSR/CSC-style layouts.
- Reverse adjacency index.
- Graph traversal.
- Referential integrity.
- Deleted object policy.
- Lazy reference resolution.
- Garbage collection.

To construct a cyclic graph, the decoder may establish object identities first and then resolve references.

Reference resolution must avoid exhausting the stack through recursion.

---

# 26. ImmutableDDM

ImmutableDDM must provide immutable data blocks and a snapshot architecture.

Updating a VALUE leaves its previous value intact.

```text
ROOT VERSION 1
    REF A
    REF B

ROOT VERSION 2
    REF C
    REF B
```

Both versions may share the unchanged block B.

ImmutableDDM may support:

```text
COPY_ON_WRITE
CONTENT_ADDRESSING
MERKLE_TREE
SNAPSHOTS
DEDUPLICATION
VERSIONED_ROOTS
```

Canonical encoding is particularly important here.

The same logical UINT value may have different physical widths.

When calculating a logical content hash, normalize these encodings to the same canonical representation.

Distinguish the hash of the physical bytes from the logical content hash.

Explicitly specify the cryptographic hash algorithm ID and the digest length.

A hash alone provides neither a digital signature nor proof of authenticity.

Garbage collection must preserve active snapshots and references.

---

# 27. DeltaDDM

DeltaDDM must store only data that has changed.

Example:

```text
BASE:
    health = 100
    gold = 255
    name = Ali

DELTA:
    gold = 256
    name = YoungLion
```

Patch operations:

```text
SET
REMOVE
INSERT
REPLACE
ADD
SUBTRACT
MERGE
MOVE
```

When the Field Registry provides TYPE, omit it from the SET operation.

Example:

```text
01 02 02 00 00 01
01 03 09 00 59 6F 75 6E 67 4C 69 6F 6E
```

Entry:

```text
OPERATION | FIELD_ID | LENGTH | VALUE
```

DeltaDDM must distinguish the following cases:

```text
SET NULL
REMOVE FIELD
UNCHANGED
SET EMPTY
```

When applying a patch, verify the base identity or base hash.

Never apply a delta to the wrong base.

Implement delta chain limits, snapshot generation, conflict detection, and atomic patch application.

---

# 28. LazyDDM

Design LazyDDM to load data on demand.

Distinguish the following concepts:

```text
LAZY_STORAGE
LAZY_COMPUTATION
```

Lazy storage reads an existing VALUE from disk when needed.

Lazy computation evaluates a function or expression to produce a VALUE when needed.

Example descriptor:

```text
FIELD_ID
MODE
LOCATION or FUNCTION_REFERENCE
```

Mode:

```text
INLINE
OFFSET_AND_LENGTH
OBJECT_REFERENCE
COMPUTED_FUNCTION_REFERENCE
CHUNKED_REFERENCE
```

When the registry provides the field type, omit TYPE from the descriptor.

The following profiles must support lazy loading:

```text
StandardDDM
SchemaDDM
ColumnarDDM
PackedDDM
GraphDDM
BlobDDM
ContainerDDM
```

Opening a LazyDDM file must be possible without loading every VALUE into RAM.

Implement memory budgeting, cache eviction, prefetching, and dependency-aware cache invalidation.

Executing computed fields requires explicit permission.

---

# 29. MappedDDM

MappedDDM represents binary layouts suitable for memory-mapped file access.

Never store native memory pointers in the file.

Use the following fields instead:

```text
RELATIVE_OFFSET
LENGTH
ALIGNMENT
```

Memory mapping must be compatible with the following physical layouts:

- Fixed-width sequences.
- FixedRecordArray.
- Column blocks.
- Offset-indexed STRING.
- Tensor blocks.
- Immutable objects.
- Read-only pages.

Never cast non-native widths, such as a three-byte integer, directly to a native integer pointer.

Distinguish zero-copy byte access from zero-copy native typed access.

Define:

- Mapping lifetime.
- Read-only and writable mappings.
- File truncation behavior.
- Page alignment.
- Endianness conversion.
- Safe bounds.
- Concurrent file modification.
- Reference invalidation.
- Platform abstraction.
- Buffer ownership.

Direct typed access may be unavailable for compressed or encrypted blocks.

It must be possible to combine memory mapping as an access policy with other DDM profiles.

---

# 30. BlobDDM

Optimize BlobDDM for large BYTES, STRING, or encoded resource payloads.

Architecture:

```text
BLOB_DESCRIPTOR
CHUNK_DIRECTORY
CHUNK_PAYLOADS
```

Blob descriptor:

```text
LOGICAL_TYPE
TOTAL_LOGICAL_LENGTH
CHUNK_COUNT
CHUNK_SIZE_POLICY
CODEC
CONTENT_METADATA
```

Example of an eight-byte blob:

```text
DE AD BE EF AA BB CC DD
```

Chunk directory:

```text
00 00 | 03 00
03 00 | 03 00
06 00 | 02 00
```

Payload:

```text
DE AD BE
EF AA BB
CC DD
```

Each chunk may carry:

```text
OFFSET
STORED_LENGTH
LOGICAL_LENGTH
OPTIONAL_CHECKSUM
CODEC_REFERENCE
```

Distinguish the stored length from the logical length.

Evaluate the following features for BlobDDM:

- Streaming read.
- Streaming write.
- Partial read.
- Random access.
- Independent chunk compression.
- Optional authenticated encryption.
- Content hashing.
- Deduplication.
- External resource reference.
- Large file support.

---

# 31. SparseDDM

Develop SparseDDM for data structures in which most values are default or empty.

Example:

```text
[0, 0, 0, 256, 0, 0, 0, 1000, 0, 0]
```

Descriptor:

```text
TYPE = UINT
VALUE_WIDTH = 2
LOGICAL_COUNT = 10
STORED_COUNT = 2
DEFAULT_VALUE = 0
```

Payload:

```text
03 00 | 00 01
07 00 | E8 03
```

Each entry has this layout:

```text
INDEX | VALUE
```

Evaluate the following layouts for SparseDDM:

```text
COORDINATE
BITMAP
CSR
CSC
RUN_BASED
DEFAULT_EXCEPTIONS
SPARSE_TENSOR
```

Distinguish DEFAULT VALUE, MISSING VALUE, and NULL.

Select sparse encoding only when it saves space.

The optimizer must analyze cost using density, index width, and VALUE width.

---

# 32. TimeSeriesDDM

TimeSeriesDDM must optimize time-based measurements and events.

Example:

```text
Timestamp   Value

1000        20
1060        21
1120        25
1180        22
```

Descriptor:

```text
TIME_UNIT = SECOND
BASE_TIMESTAMP = 1000
INTERVAL = 60
COUNT = 4
VALUE_TYPE = UINT
VALUE_WIDTH = 1
```

Value payload:

```text
14 15 19 16
```

Timestamp:

```text
timestamp(i) = base + i * interval
```

Irregular time intervals may use deltas:

```text
BASE = 1000
DELTAS = [60, 70, 60]
```

Evaluate the following features for TimeSeriesDDM:

- Fixed interval.
- Irregular interval.
- Delta timestamps.
- Delta-of-delta timestamps.
- Time partitioning.
- Time range queries.
- Block statistics.
- Out-of-order insertion.
- Retention.
- Downsampling.
- Missing samples.
- Multiple measurements.
- Adaptive integer width.
- Floating-point compression.

Explicitly define the metadata for the timestamp unit and epoch.

Support signed timestamps and pre-epoch values.

---

# 33. TensorDDM

Develop TensorDDM for multidimensional numerical data structures.

Keep the element type independent of its physical width.

Example matrix:

```text
1  256   2
3  1000  4
```

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 2
RANK = 2
SHAPE = [2, 3]
LAYOUT = ROW_MAJOR
```

Payload:

```text
01 00 00 01 02 00
03 00 E8 03 04 00
```

TensorDDM must be able to support these layouts:

```text
ROW_MAJOR
COLUMN_MAJOR
STRIDED
TILED
BLOCK_ADAPTIVE
SPARSE
RAGGED
```

Each tile may use a different physical width.

The logical element type must remain the same.

Tensor metadata may include:

- Shape.
- Rank.
- Stride.
- Element type.
- Element width.
- Layout.
- Alignment.
- Quantization metadata.
- Scale.
- Zero point.
- Tile shape.
- Sparse index.
- Compression.

Use safe arithmetic for tensor shape products and stride calculations.

DDM can store arbitrary-width integers. Do not assume that hardware can process every width directly.

GPU interoperability must use a separate physical compatibility layer.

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

# 36. Managing metadata and VALUE overflow

DDM has two distinct growth problems.

## 36.1. VALUE width overflow

Example:

```text
UINT WIDTH = 1
VALUE = 255

ADD 1

REQUIRED WIDTH = 2
VALUE = 256
```

The profile and width policy must determine how to handle the overflow.

## 36.2. Metadata width overflow

Example:

```text
LENGTH_WIDTH = 1
Maximum representable length = 255
```

A one-byte LENGTH_WIDTH cannot represent the length of a 256-byte STRING.

In this case, consider:

- Header migration.
- Section-specific width override.
- New segment.
- Chunking.
- Explicit alternative metadata encoding.

Never silently change the width in the global header.

Existing binary data must remain readable using its original width.

## 36.3. Arithmetic safety

Avoid the following unsafe check in the decoder:

```cpp
if (offset + length > file_size) {
    return ERROR;
}
```

After verifying host type conversions, use subtraction-based bounds checks or checked arithmetic instead.

```cpp
if (offset > file_size ||
    length > file_size - offset) {
    return ERROR;
}
```

Check all of the following operations:

```text
OFFSET + LENGTH
COUNT * WIDTH
HEADER_SIZE + BODY_SIZE
INDEX * STRIDE
SHAPE PRODUCT
ALLOCATION SIZE
DECOMPRESSION SIZE
```

The format may support arbitrary-precision values without requiring a decoder to allocate unlimited RAM.

Treat resource limits and format capacity as separate concepts.

---

# 37. DDM Function System

DDM must be able to store portable behavior definitions alongside VALUEs when needed.

The function system must be independent of any particular programming language's callable representation.

Evaluate these function categories:

```text
UniversalFunction
IRFunction
WASMFunction
NativeFunction
ExternalFunction
ExpressionFunction
LazyFunction
RemoteFunction
FunctionRef
```

Distinguish the logical function type, implementation type, and execution policy.

## 37.1. Function Registry

A function must be able to carry the following metadata:

```text
FUNCTION_ID
FUNCTION_NAME
FUNCTION_VERSION
PARAMETERS
RETURN_TYPE
SIGNATURE
IMPLEMENTATION_COUNT
DEPENDENCIES
CAPABILITIES
EXECUTION_POLICY
```

It must be possible to store implementations of one function in multiple programming languages.

Example:

```text
FUNCTION: add

SIGNATURE:
    a: INT
    b: INT
    return: INT

IMPLEMENTATIONS:
    DDM-IR
    C++
    Rust
    WASM
```

The runtime may select an implementation it supports and has authorization to execute.

All implementations of a function must meet the same logical contract.

Do not assume that language-specific native code runs on every platform.

## 37.2. Dependency Registry

It must be possible to declare function dependencies.

```text
LANGUAGE
LANGUAGE_VERSION
RUNTIME
LIBRARY
LIBRARY_VERSION
ABI
PLATFORM
ARCHITECTURE
RESOURCE_REFERENCE
CONTENT_HASH
```

Dependencies may use version constraints when needed.

Opening a file must never automatically download dependencies from the internet or execute them.

## 37.3. FunctionRef

A FunctionRef must avoid storing the entire function again at each use.

```text
FUNCTION_REF -> Function Registry entry
```

A RECORD field, a LIST item, a computed schema field, or another function may carry a FunctionRef.

Define precise rules for FunctionRef identity and version binding.

## 37.4. Closure

A closure may carry:

```text
FUNCTION_REFERENCE
CAPTURED_VALUES
CAPTURED_REFERENCES
CAPTURE_MODE
```

The captured environment must consist of portable DDM VALUEs.

Never serialize arbitrary native memory pointers or process-local state.

---

# 38. DDM-IR and Runtime

Develop DDM-IR as a language-independent intermediate representation.

Universal functions must follow the same logical rules across platforms.

Example:

```text
FUNCTION add(a: INT, b: INT) -> INT

LOAD_ARG 0
LOAD_ARG 1
ADD
RETURN
```

Evaluate these opcode categories:

```text
CONSTANT
LOAD
STORE
ARITHMETIC
COMPARISON
BOOLEAN
BITWISE
CONTROL_FLOW
CALL
RETURN
COLLECTION
RECORD
REFERENCE
CONVERSION
ERROR_HANDLING
```

The runtime must support arbitrary-precision integer operations.

Example:

```text
UINT(255) + UINT(1) = UINT(256)
```

The physical width must be able to grow automatically.

The runtime must provide:

- Bytecode verification.
- Type checking.
- Stack or register validation.
- Instruction budget.
- Memory budget.
- Recursion limit.
- Execution deadline.
- Capability enforcement.
- Dependency validation.
- Deterministic execution mode.
- Error handling.

File parsing and function execution must be separate stages.

Default behavior:

```text
OPEN FILE:
    Parse only.

EXECUTE FUNCTION:
    Explicit authorization required.
```

By default, DDM functions must have no access to:

```text
File system
Network
Shell
Process spawning
Native library loading
Credentials
Host memory
```

Grant permissions through an explicit capability model and enforce them in the runtime.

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

# 41. DDM Optimizer

The DDM Optimizer must be able to choose the profile, encoding, and physical width appropriate to the data's intended use.

Properties to analyze:

```text
Dataset size
Field count
Schema stability
Type distribution
Integer magnitude distribution
String repetition
String length distribution
Null density
Default density
Read/write ratio
Random access requirement
Sequential scan requirement
Available memory
Disk characteristics
Mutation frequency
Reference density
Compression potential
```

Optimization targets:

```text
MINIMUM_SIZE
MAXIMUM_READ_SPEED
MAXIMUM_WRITE_SPEED
LOW_MEMORY
LOW_LATENCY
FAST_RANDOM_ACCESS
FAST_SEQUENTIAL_SCAN
BALANCED
```

The optimizer must vary its profile recommendations according to the data.

Example:

```text
Repeated structured records:
    SchemaDDM

Large analytical dataset:
    ColumnarDDM

Write-heavy key-value data:
    SortedRunDDM

Large homogeneous numbers:
    PackedDDM

Mostly empty values:
    SparseDDM

Large binary payload:
    BlobDDM
```

A deterministic option must make the optimizer's choice reproducible.

The optimizer report must include:

```text
Selected profile
Selected encoding
Estimated physical size
Metadata cost
Expected access characteristics
Compatibility restrictions
Conversion warnings
```

The optimizer must avoid lossy conversions by default.

If a conversion to a profile is impossible, return an explicit error or use a lossy conversion explicitly selected by the user.

---

# 42. DDM Analyzer, Validator, and Converter

Develop independent tools for DDM.

The analyzer must be able to display:

```text
File header
Format version
Profile
Root mode
Registry contents
Section list
Physical offsets
Logical values
Metadata size
Payload size
Compression ratio
Type distribution
Schema distribution
Reference graph
```

The validator must perform the following checks:

```text
Magic validation
Version validation
Header validation
Width validation
Registry validation
Section bounds
Field consistency
Type validation
Length validation
Schema validation
Reference validation
Checksum validation
Encoding validation
Resource limits
```

The converter must consider the following conversions:

```text
Standard -> Schema
Schema -> Packed
RowPage -> Columnar
Columnar -> Standard
Packed -> Sparse
Sparse -> Packed
Graph -> Reference-preserving standard representation
Container -> Individual sections
```

Each conversion may apply to only a subset of datasets.

Validate conversions for logical type preservation, references, NULL/MISSING, collection ordering, and custom types.

---

# 43. DDM Database Engine — Overall vision

DDM DB must be a standalone database engine.

Its responsibilities must extend beyond opening a large StandardDDM file and loading every record into RAM.

It must have a full database engine architecture.

```text
DDM DATABASE
    |
    +-- Query Layer
    |     Parser
    |     Binder
    |     Optimizer
    |     Planner
    |     Executor
    |
    +-- Transaction Layer
    |     Transaction Manager
    |     Lock Manager
    |     MVCC
    |     Recovery
    |
    +-- Catalog Layer
    |     Databases
    |     Tables
    |     Schemas
    |     Indexes
    |     Functions
    |
    +-- Storage Engines
    |     Row Engine
    |     Columnar Engine
    |     Key-Value Engine
    |     LSM Engine
    |     Graph Engine
    |     Time-Series Engine
    |
    +-- Storage Foundation
          Page Manager
          Record Manager
          Buffer Pool
          Journal
          Free Space Manager
          File Manager
```

DDM DB must preserve the logical type system of DDM Core.

Do not introduce new logical types such as UINT8, UINT16, or INT64 specifically for DDM DB.

Each table must be able to select its physical storage profile.

---

# 44. Database Catalog

The Database Catalog must be persistent and versioned.

Store the following metadata.

```text
DATABASE_ID
TABLE_ID
TABLE_NAME
SCHEMA_ID
SCHEMA_VERSION
STORAGE_ENGINE
ROOT_REFERENCE
INDEX_REFERENCES
CONSTRAINTS
STATISTICS
```

The catalog itself may use SchemaDDM, RowPageDDM, or other suitable DDM profiles.

The System Catalog must represent the following concepts.

```text
Databases
Namespaces
Tables
Columns
Logical types
Physical layouts
Indexes
Constraints
Sequences
Transactions
Functions
Views
Permissions
Statistics
```

Catalog changes must be transaction-safe.

The catalog and stored data must remain consistent with each other after a database crash.

---

# 45. DDM DB storage engines

## 45.1. Row Storage Engine

Base storage profile

```text
RowPageDDM
```

Optimize this engine for OLTP workloads.

Required operations

```text
INSERT
UPDATE
DELETE
POINT LOOKUP
RANGE SCAN
PRIMARY INDEX
SECONDARY INDEX
```

## 45.2. Columnar Storage Engine

Base storage profile

```text
ColumnarDDM
```

Optimize this engine for OLAP, aggregation, and analytical scans.

Required capabilities

```text
Column projection
Predicate pushdown
Vectorized execution
Row groups
Dictionary encoding
Zone maps
Delta updates
Compaction
```

## 45.3. Key-Value Storage Engine

Base storage profile

```text
KeyValueDDM
```

Target low-latency exact lookups.

## 45.4. LSM Storage Engine

Base storage profiles

```text
SortedRunDDM
JournalDDM
```

Optimize this engine for write-heavy workloads.

It may use a memtable, immutable segments, Bloom filters, and compaction.

## 45.5. Graph Storage Engine

Base storage profiles

```text
GraphDDM
IndexDDM
```

Use this engine to traverse nodes, edges, and relationships.

## 45.6. Time-Series Storage Engine

Base storage profiles

```text
TimeSeriesDDM
ColumnarDDM
```

Support timestamp range queries, retention, and time partitioning.

## 45.7. Hybrid storage

Different tables in a single database must be able to use different storage engines.

Example

```text
users         -> RowPageDDM
analytics     -> ColumnarDDM
sessions      -> KeyValueDDM
event_logs    -> SortedRunDDM
relationships -> GraphDDM
measurements  -> TimeSeriesDDM
attachments   -> BlobDDM
```

The first release need not deliver transaction support for every storage engine at once.

Design the common storage interface and transaction contract from the outset.

An unsupported cross-engine transaction must never silently proceed with partial atomicity.

---

# 46. Page Manager

The Page Manager manages physical pages on disk.

Responsibilities

```text
Allocate page
Read page
Write page
Free page
Extend file
Validate checksum
Resolve page identity
Manage page generation
Track free space
```

A page ID can differ from its physical offset.

A page directory or page mapping can support relocation.

Page types

```text
DATA_PAGE
INDEX_PAGE
OVERFLOW_PAGE
CATALOG_PAGE
FREE_PAGE
LOB_PAGE
MANIFEST_PAGE
```

Page allocation and free-space management must be crash-safe.

A generation number can reduce the risk of stale references when a page is reused.

Handle torn pages, partial writes, and checksum mismatches.

---

# 47. Record Manager

The Record Manager manages logical record identities and physical storage locations.

Required operations

```text
INSERT RECORD
UPDATE RECORD
DELETE RECORD
READ RECORD
RELOCATE RECORD
SCAN RECORDS
RESOLVE RECORD_ID
```

Give records stable identities.

Example

```text
RecordID
    Logical object identity

PhysicalLocation
    File / Segment
    Page ID
    Slot ID
    Generation
```

A growing record may move to a different page.

Preserve its logical identity so indexes and references remain valid.

Manage the row schema and the physical layout version separately.

---

# 48. Buffer Pool and Cache

DDM DB must be able to operate without loading all data into RAM.

The Buffer Pool must manage disk pages in memory.

Features

```text
Page frames
Pin / unpin
Dirty page tracking
Eviction policy
Prefetch
Background flushing
Memory budget
Read-ahead
```

Evaluate LRU, CLOCK, or other suitable replacement algorithms.

Cache categories

```text
Page cache
Schema cache
Catalog cache
Index cache
Decoded value cache
Query plan cache
Column block cache
```

Define explicit rules for cache invalidation.

Flushing dirty pages must respect WAL ordering rules.

---

# 49. Transaction System

DDM DB must provide working transaction mechanisms.

Transaction lifecycle

```text
BEGIN
ACTIVE
PREPARE, if required
COMMIT
ABORT
RECOVERY
```

ACID properties

```text
Atomicity
Consistency
Isolation
Durability
```

Document in detail which mechanism provides each property.

Test the following scenarios in particular.

- Multiple record mutations.
- Updating a record and its index.
- Catalog mutation.
- Constraint enforcement.
- A transaction left incomplete by a crash.
- Rollback.
- Savepoints.
- Commit failure.
- Disk full.
- Interrupted write.

If cross-engine transactions are required, design a common transaction coordinator.

Each storage engine must have an explicit contract for commit and rollback.

---

# 50. WAL and Recovery

DDM DB may use write-ahead logging (WAL) based on JournalDDM.

Write-ahead rule

Before writing a change to a persistent data page, make the WAL record required for that change durable.

Acknowledge a commit only after the commit record is durable as required by the selected durability policy.

Recovery

```text
Open database
    |
Read recovery metadata
    |
Validate journal
    |
Identify relevant transactions
    |
Redo required operations
    |
Undo or discard incomplete work
    |
Restore consistency
```

Depending on the chosen algorithm, recovery may use undo/redo or copy-on-write.

Document the decisions on steal/no-steal and force/no-force buffer policies.

Consider ARIES-style recovery if appropriate.

A checkpoint may include the following information.

```text
Checkpoint LSN
Active transactions
Dirty pages
Durable state information
```

Rotate or truncate the WAL only after verifying that recovery, snapshots, and replication no longer require the old records.

Crash recovery tests must be able to interrupt the process at every possible write boundary.

---

# 51. MVCC and Concurrency

DDM DB must support multiple readers and writers.

If MVCC is implemented, each record version may carry an appropriate subset of the following metadata.

```text
BEGIN_VERSION
END_VERSION
CREATING_TRANSACTION
DELETING_TRANSACTION
PREVIOUS_VERSION_REF
```

Define snapshot visibility rules precisely.

Evaluate each isolation level separately.

```text
READ COMMITTED
SNAPSHOT ISOLATION
SERIALIZABLE
```

Distinguish snapshot isolation from serializable isolation.

Test concurrency anomalies such as write skew, phantom reads, lost updates, and dirty reads.

Concurrency mechanisms may include the following.

```text
Transaction locks
Row locks
Page latches
Index latches
Deadlock detection
Lock timeout
Version visibility
```

MVCC must allow old versions to be reclaimed.

Vacuum or garbage collection must preserve versions that active snapshots still need.

---

# 52. DDM DB Index Engine

Build the database index system on IndexDDM.

Supported logical index types

```text
PRIMARY
SECONDARY
UNIQUE
COMPOSITE
NESTED_PATH
FULL_TEXT
RANGE
HASH
BITMAP
```

Example path for a nested index

```text
profile.address.city
```

Preserve DDM's nested data model in the database.

Index keys must support arbitrary-precision INT and UINT.

Physical width differences must preserve logical equality.

When updating a record, follow these steps.

1. Identify the old index key.
2. Compute the new index key.
3. Check the constraints.
4. Update the affected index entries.
5. Manage the record mutation and index mutation in the same transaction.

Keep the index current.

Define rules for index rebuilding, online or offline index creation, and recovery.

---

# 53. DDM Query Language

Develop a SQL-like language or a suitable independent DDM Query Language for DDM DB.

The query language must work directly with DDM's logical type system.

Example

```sql
CREATE TABLE users (
    id UINT WIDTH 3 GROW,
    name STRING VARIABLE,
    age UINT WIDTH 1,
    balance INT VARIABLE,

    PRIMARY KEY (id)
)
USING ROW_PAGE;
```

This syntax is an initial proposal.

`WIDTH` does not select a Type ID.

`UINT WIDTH 3` and `UINT WIDTH 8` have the same logical type, UINT.

Columnar example

```sql
CREATE TABLE analytics (
    event_id UINT ADAPTIVE,
    timestamp TIMESTAMP,
    event_name STRING DICTIONARY,
    duration UINT ADAPTIVE
)
USING COLUMNAR;
```

Basic operations to support

```text
CREATE TABLE
ALTER TABLE
DROP TABLE
INSERT
UPDATE
DELETE
SELECT
CREATE INDEX
DROP INDEX
BEGIN
COMMIT
ROLLBACK
```

Consider the following query language features.

- Nested path access.
- LIST operations.
- MAP operations.
- NULL checks.
- MISSING checks.
- Type predicates.
- Arithmetic.
- Comparison.
- Sorting.
- Grouping.
- Aggregation.
- Joins.
- Subqueries.
- Parameterized statements.
- Prepared statements.
- Query limits.
- Transactions.
- Schema introspection.
- Explain plans.

Example nested query

```sql
SELECT
    name,
    profile.address.city,
    inventory.item_id
FROM users
WHERE
    tags CONTAINS 'premium'
    AND balance > 1000;
```

Define distinct query semantics for NULL and MISSING.

---

# 54. Query Parser, Binder, and Planner

Queries must pass through the following stages.

```text
Lexer
Parser
Abstract Syntax Tree
Binder
Semantic Validation
Logical Plan
Optimizer
Physical Plan
Executor
```

The binder must perform these tasks.

- Table resolution.
- Column resolution.
- Nested path resolution.
- Function resolution.
- Type checking.
- Schema validation.

The logical plan can represent operators such as the following.

```text
Scan
Filter
Projection
Join
Aggregate
Sort
Limit
```

The physical plan can select storage-aware operators such as the following.

```text
SequentialScan
IndexScan
ColumnarScan
HashJoin
NestedLoopJoin
MergeJoin
HashAggregate
SortAggregate
```

The optimizer may apply the following techniques.

```text
Predicate pushdown
Projection pruning
Index selection
Join ordering
Constant folding
Partition pruning
Cost estimation
```

Base planning decisions on actual statistics and measurements.

---

# 55. Query Executor

The executor must be able to process data without materializing everything at once.

Evaluate these execution models.

```text
Iterator-based execution
Batch execution
Vectorized execution
Streaming execution
```

The row engine must be able to use record batches and the columnar engine must be able to use column vectors.

Arbitrary-width integer operations must use the following.

- A native fast path for small values.
- An arbitrary-precision fallback for large values.
- Checked aggregation.
- Safe comparison.

For example, a SUM can exceed the width of its source column.

```text
Column element:
    UINT WIDTH = 1

SUM result:
    UINT WIDTH = 5
```

The result is still UINT.

Aggregate operations must never silently produce incorrect results on overflow.

---

# 56. Database constraints and schema evolution

Constraints to support

```text
PRIMARY KEY
UNIQUE
NOT NULL
CHECK
FOREIGN KEY
DEFAULT
```

Keep constraints on arbitrary-precision integers distinct from their physical storage width.

A UINT field stored in three bytes need not have a logical maximum of 16,777,215. Its growth policy determines the limit.

Schema migration must distinguish the following operations.

```text
ADD FIELD
REMOVE FIELD
RENAME FIELD
CHANGE CONSTRAINT
CHANGE LOGICAL TYPE
CHANGE PHYSICAL WIDTH
CHANGE ENCODING
CHANGE STORAGE PROFILE
```

Some migrations may affect only metadata.

Others may require rewriting records or rebuilding indexes.

If online migration is implemented, define the rules for concurrent access and transactions across the old and new layouts.

---

# 57. Database file organization

DDM DB may support single-file or multi-file operation.

## Single-file mode

```text
database.ddmdb

    Database Header
    Catalog
    Table storage sections
    Index sections
    Overflow sections
    Manifest
```

If a journal is required, it may reside in a separate durable file or in a dedicated crash-safe segment.

## Multi-file mode

```text
database/
    manifest
    catalog
    data segments
    index segments
    journal segments
    overflow segments
```

All components may use suitable DDM profiles.

Define file extensions and the physical directory layout in the specification.

The proposed `.ddm` and `.ddmdb` extensions are provisional.

Format identification must validate the magic bytes and header. The file extension alone is insufficient.

---

# 58. Database maintenance

Design the following maintenance operations.

```text
CHECKPOINT
VACUUM
COMPACT
REINDEX
ANALYZE
VERIFY
BACKUP
RESTORE
RECOVER
```

Vacuum must perform or support these tasks.

- Remove obsolete record versions.
- Preserve active snapshots.
- Reclaim free space.

Compaction must meet these requirements.

- Reduce fragmentation.
- Support merging SortedRun segments.
- Support merging column deltas.
- Remain crash-safe.

Backup must provide the following capabilities.

- Produce a consistent snapshot.
- Support incremental backups.
- Be able to use ImmutableDDM and DeltaDDM.
- Verify integrity.

Restore must perform the following tasks.

- Check the database version.
- Verify the manifest.
- Detect missing segments.
- Replay the journal if necessary.
- Check catalog and index consistency.

---

# 59. Performance goals

Base DDM performance measurements on actual, reproducible benchmarks.

Metrics to measure

```text
Encoded size
Metadata overhead
Encode throughput
Decode throughput
Random access latency
Sequential scan throughput
Peak RAM
Allocation count
CPU usage
Disk reads
Disk writes
Write amplification
Read amplification
Startup latency
Compression ratio
```

DDM DB benchmarks

```text
Single record insert
Batch insert
Point lookup
Range query
Update
Delete
Concurrent reads
Concurrent writes
Transaction commit
Rollback
Recovery time
Column aggregation
Index build
Compaction
```

Datasets

- Small, heterogeneous records.
- One million similar records.
- Large arbitrary-precision integers.
- STRING values with widely varying lengths.
- Repeated STRING values.
- Sparse data.
- Nested records.
- A cyclic graph.
- A large binary blob.
- Time series.
- Numeric tensor.
- Database OLTP workload.
- Database OLAP workload.

Where appropriate, compare DDM with JSON, MessagePack, CBOR, and similar serialization formats.

Consider suitable columnar formats for storage comparisons, and SQLite and suitable alternatives for database operations.

Account for differences in semantics and durability guarantees when comparing systems.

Claim a performance advantage only after running actual benchmarks.

---

# 60. Security and safe binary parsing

The DDM parser must be able to open untrusted files.

Provide safeguards against the following risks.

```text
Integer overflow
Buffer overflow
Out-of-bounds read
Out-of-bounds write
Use-after-free
Malformed header
Invalid widths
Corrupt lengths
Invalid offsets
Overlapping sections
Invalid UTF-8
Invalid type IDs
Duplicate registry IDs
Recursive nesting attacks
Cyclic reference attacks
Decompression bombs
Excessive allocation
Hash collision denial of service
Malformed bytecode
Untrusted function execution
```

Every parser must check lengths and resource limits before allocating memory.

Cycles are valid in a reference graph. Traversal and materialization algorithms must handle them safely.

The following default limits must be configurable.

```text
Maximum file size
Maximum logical value length
Maximum allocation
Maximum nesting depth
Maximum registry entries
Maximum decoded elements
Maximum decompression ratio
Maximum runtime instructions
Maximum function recursion
```

Return a clear, structured error when a limit is exceeded.

---

# 61. Error model

DDM must use a structured error system.

Example categories

```text
INVALID_MAGIC
UNSUPPORTED_VERSION
UNSUPPORTED_PROFILE
UNSUPPORTED_ENCODING
INVALID_HEADER
INVALID_WIDTH
INVALID_LENGTH
TRUNCATED_INPUT
INVALID_OFFSET
TYPE_MISMATCH
SCHEMA_VIOLATION
WIDTH_OVERFLOW
REFERENCE_ERROR
CHECKSUM_MISMATCH
RESOURCE_LIMIT
UNSUPPORTED_FEATURE
EXECUTION_DENIED
TRANSACTION_CONFLICT
DATABASE_CORRUPTION
```

Where possible, error metadata must include the following information.

```text
Error code
File offset
Section ID
Field ID
Schema ID
Expected value
Actual value
Context
```

Malformed data must never cause undefined behavior.

Distinguish parser errors, recoverable database errors, and fatal corruption errors.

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

# 63. Proposed project organization

Create a standalone, modular repository structure.

```text
DDM/
├── CMakeLists.txt
├── README.md
├── LICENSE
├── CHANGELOG.md
│
├── specification/
│   ├── index.md
│   ├── terminology.md
│   ├── logical-model.md
│   ├── type-system.md
│   ├── binary-format.md
│   ├── header.md
│   ├── registries.md
│   ├── root-modes.md
│   ├── containers.md
│   ├── schemas.md
│   ├── references.md
│   ├── canonical-encoding.md
│   ├── compatibility.md
│   ├── security.md
│   ├── profiles/
│   ├── encodings/
│   ├── runtime/
│   └── database/
│
├── include/
│   └── ddm/
│
├── src/
│   ├── core/
│   ├── types/
│   ├── bigint/
│   ├── binary/
│   ├── registry/
│   ├── schema/
│   ├── encoding/
│   ├── profiles/
│   ├── references/
│   ├── storage/
│   ├── access/
│   ├── codecs/
│   ├── security/
│   ├── runtime/
│   ├── optimizer/
│   ├── validation/
│   ├── converter/
│   ├── analyzer/
│   └── database/
│       ├── catalog/
│       ├── pages/
│       ├── records/
│       ├── buffer/
│       ├── indexes/
│       ├── engines/
│       ├── transactions/
│       ├── wal/
│       ├── recovery/
│       ├── mvcc/
│       ├── concurrency/
│       ├── query/
│       │   ├── lexer/
│       │   ├── parser/
│       │   ├── binder/
│       │   ├── planner/
│       │   ├── optimizer/
│       │   └── executor/
│       └── maintenance/
│
├── tools/
│   ├── cli/
│   ├── inspect/
│   ├── convert/
│   ├── validate/
│   └── benchmark/
│
├── examples/
├── test-vectors/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── conformance/
│   ├── fuzz/
│   ├── property/
│   ├── security/
│   ├── compatibility/
│   ├── database/
│   └── crash-recovery/
│
├── benchmarks/
├── docs/
└── scripts/
```

This layout is a proposal.

Avoid unnecessary directories or files that create artificial divisions between modules.

Components that depend directly on each other may be combined where it makes sense.

---

# 64. Test strategy

Testing DDM requires more than a handful of happy-path unit tests.

The following test categories are mandatory.

## 64.1. Golden binary vectors

Create fixed binary examples for every supported profile and encoding.

The tests must perform the following checks.

```text
Decode known bytes -> expected logical data
Encode logical data -> expected canonical bytes
Decode encoded data -> original logical data
```

Programmatically verify the offsets, counts, and LENGTH values in every hex example.

## 64.2. Integer boundary tests

Test these boundaries.

```text
127 -> 128
255 -> 256
32767 -> 32768
65535 -> 65536
16777215 -> 16777216
Maximum native unsigned value -> larger value
-128 -> -129
```

Also test arbitrary-precision integers requiring 9, 17, 33, 100, and more than 100 bytes.

## 64.3. STRING tests

```text
Empty string
ASCII
UTF-8 multibyte characters
Embedded null
Very long string
Invalid UTF-8
Fixed capacity overflow
Offset table corruption
Dictionary corruption
```

## 64.4. Collection tests

```text
Heterogeneous list
Homogeneous variable-width list
Homogeneous fixed-width list
Nested mixed list
Map with mixed values
Tuple with schema
Set uniqueness
Empty collection
Large collection
```

## 64.5. Schema tests

```text
Optional fields
Nullable fields
Missing fields
Default values
Schema evolution
Physical width growth
Unknown fields
Invalid type
Rollback after invalid mutation
```

## 64.6. Reference tests

```text
Shared object
Cyclic object
Dangling reference
Cross-section reference
Reference relocation
Duplicate identity
Deleted object
```

## 64.7. Fuzzing

Randomly mutate header, registry, descriptor, TYPE, LENGTH, OFFSET, and COUNT fields.

For malformed input, test for the following outcomes.

```text
No crash
No undefined behavior
No unchecked allocation
No out-of-bounds access
```

## 64.8. Database crash tests

Interrupt the database process at every critical write stage.

Examples

```text
After WAL append
Before WAL flush
After WAL flush
During page write
Before commit record
After commit record
During checkpoint
During compaction
During catalog update
```

After recovery, verify that committed transactions remain durable and that rollback and visibility behave correctly for incomplete transactions.

## 64.9. Concurrency tests

```text
Concurrent readers
Concurrent writers
Reader during update
Write-write conflict
Deadlock
Snapshot visibility
Index consistency
Vacuum during active snapshot
```

---

# 65. CLI tools

Create a standalone CLI for inspecting DDM files.

Example commands

```bash
ddm inspect file.ddm

ddm validate file.ddm

ddm dump file.ddm --hex

ddm dump file.ddm --logical

ddm info file.ddm --sections

ddm analyze file.ddm

ddm optimize input.ddm output.ddm

ddm convert input.ddm output.ddm --profile columnar

ddm extract container.ddm --section 03

ddm benchmark
```

Database CLI

```bash
ddmdb create database.ddmdb

ddmdb inspect database.ddmdb

ddmdb query database.ddmdb

ddmdb verify database.ddmdb

ddmdb recover database.ddmdb

ddmdb backup database.ddmdb backup.ddm
```

These commands are proposals.

The CLI must support stable exit codes, machine-readable output, and a verbose diagnostic mode.

---

# 66. Development phases

Avoid attempting a superficial implementation of the entire system at once.

At each phase, deliver a working, tested, and documented foundation.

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

## Phase 2 — Binary Core

- Safe reader.
- Safe writer.
- Arbitrary-precision INT and UINT.
- Header parser.
- Field Registry.
- StandardDDM.
- Nested collections.
- Binary test vectors.

## Phase 3 — Basic Profiles

- SchemaDDM.
- PackedDDM.
- HomogeneousSequence.
- FixedRecordArray.
- ContainerDDM.
- BlobDDM.
- Offset tables.
- Width tables.

## Phase 4 — Advanced Encoding

- Dictionary.
- RLE.
- Bit packing.
- Delta.
- Frame-of-reference.
- Block adaptive.
- Sparse encoding.
- Canonical encoding.

## Phase 5 — Storage Foundation

- Section manager.
- Stable references.
- Lazy access.
- Memory mapping.
- Immutable storage.
- Delta storage.
- Chunking.
- Overflow storage.

## Phase 6 — Database Core

- Database catalog.
- Page Manager.
- Record Manager.
- RowPageDDM.
- Buffer Pool.
- Primary index.
- Basic CRUD.

## Phase 7 — Transactions

- JournalDDM.
- WAL.
- Recovery.
- Commit.
- Rollback.
- Concurrency control.
- Crash testing.
- Secondary indexes.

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

---

# 67. Engineering standards

Follow these rules throughout development.

- Avoid large, monolithic changes.
- Divide tasks into small, independent logical stages.
- Record each meaningful, completed change in a separate atomic commit.
- Write English commit messages in Conventional Commits format.
- Separate tests, documentation, refactoring, features, and fixes into distinct commits where appropriate.
- Commit a nonworking intermediate state only when necessary.
- Avoid unnecessary or artificial commits.
- Verify that existing tests still pass at each stage.
- Document changes to public interfaces and the binary format.
- Avoid undefined behavior in native code.
- Avoid unnecessary third-party dependencies.
- Provide portable fallbacks for platform-specific optimizations.
- Accurately report unsupported features as such.
- Clearly identify placeholder implementations.
- Report only genuine benchmark results.
- Report a test as passing only after it passes.

Consider the following techniques where appropriate for performance-critical code.

```text
SIMD
Cache-friendly layouts
Batch processing
Memory pooling
Arena allocation
Zero-copy views
Memory mapping
Lazy decoding
Sequential I/O
Parallel scanning
```

Optimizations must preserve logical type semantics, security, and binary compatibility.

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

# 70. Final deliverables

The project must produce the following deliverables.

```text
Complete DDM Specification

DDM Reference Core

Safe Binary Reader and Writer

Arbitrary-Precision INT and UINT

StandardDDM

SchemaDDM

PackedDDM

All Specialized DDM Profiles or Clearly Documented Extension Points

DDM Registry System

DDM Reference System

DDM Encoding Library

DDM Storage Layer

DDM Runtime Specification and Implementation

DDM Database Engine

DDM Query Language

DDM CLI

Analyzer

Validator

Converter

Optimizer

Documentation

Examples

Binary Test Vectors

Conformance Suite

Security Tests

Fuzz Tests

Database Crash Recovery Tests

Benchmarks

Build and Release Infrastructure
```

The delivery report must state the actual status of each component.

```text
Implemented
Tested
Partially implemented
Specification only
Extension point
Not implemented
```

Never report an incomplete component as complete.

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

---

Use this draft specification to design DDM as a standalone, long-lived, extensible data technology. Its scope extends beyond binary serialization to a common standard for data types, encodings, storage profiles, references, functions, and database engines.

First, critically review the current design, identify technical ambiguities, complete the missing binary rules, and prepare the normative specification. Then implement the architecture incrementally.

Preserve DDM's core rules. Where other technical solutions offer better performance, lower overhead, stronger security, or greater extensibility, evaluate their rationale, alternatives, and consequences.
