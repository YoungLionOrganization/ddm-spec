# Bootstrap and StandardDDM field-root candidate

This candidate implements the section 9 worksheet in [the architecture brief](SOURCE.md). The file version in the bytes below is 1.0. The planned C++ library release is v0.1.0. Further profiles, extension framing and registry scoping require versioned grammar decisions before the interoperability release.

## Header

All multibyte integers in this candidate use little-endian order. The 16-octet prefix is the layout in section 6.1. Magic is `44 44 4D 00`, major/minor is `01 00`, profile is `01`, and base flags and root options are zero. Other versions, profiles, flags or root modes produce an unsupported-feature error. Width bytes at offsets 8–12 independently select 1 through 8 octets. The two-byte header length includes the prefix and registry and must fit inside the input.

The registry occupies the entire area from offset 16 to the header end. Its count is LENGTH_WIDTH bytes. Each entry has an ID of ID_WIDTH bytes, a type of TYPE_WIDTH bytes, and a name with a byte length of LENGTH_WIDTH bytes. IDs are unique within this registry. Names are UTF-8, with no implicit terminator or normalization. The candidate recognizes NULL (0), BOOL (1), INT (2), UINT (3), STRING (5) and BYTES (6). A different type produces an unsupported-feature error when its value is requested or validated.

## Body and access

The body begins at header length. The field count uses LENGTH_WIDTH bytes. A field consists of ID, payload byte length and those payload bytes. The field ID must resolve in the registry and occur at most once in the body. Full validation consumes exactly the declared field count and ends at the source size. A lookup may stop at its target. It validates the structural boundaries of earlier entries and skips their payload bytes.

INT is a nonempty little-endian two's complement byte string. UINT is a nonempty little-endian magnitude. The read API exposes every byte of either integer along with its logical type, including inputs wider than eight bytes. STRING permits embedded zero and requires valid UTF-8, including only Unicode scalar values. BYTES is uninterpreted and may be empty.

Readers apply caller-configured header, entry-count and individual value limits. Validate lengths against the remaining source before reading or allocating. Failure to produce a complete span reports truncation, duplicate or unresolved IDs report invalid structure, and budget failures report a resource limit. The reader reports absolute file offsets for these diagnostics.

Candidate fixture: [STD-FIELD-001](https://github.com/YoungLionOrganization/ddm-conformance/blob/test/v0.1.0-standard-field/fixtures/standard-field.md).

## StandardDDM list-root candidate

Root options byte 1 selects a list. The header registry must be empty and its
zero count still occupies LENGTH_WIDTH bytes. Start the body at header length.
The body begins with a one-byte mode followed by an element count of
LENGTH_WIDTH bytes. In mode 0 each element carries TYPE_WIDTH bytes of type,
LENGTH_WIDTH bytes of byte length, then its value. Mode 1 carries one shared
TYPE_WIDTH-byte type after the count and repeats byte length and value per
element. Mode 2 carries the shared type and a LENGTH_WIDTH-byte, nonzero
stride after the count and then consecutive values of that width. Mode 2
derives element offsets by stride and must fit exactly within the file.
Other modes are reserved in this candidate.

Validate every element and require exact end of input during full validation.
A lookup by zero-based index validates the chosen payload. Sequential layouts
scan earlier framing without interpreting earlier payloads. A request for an
index at or above the declared count returns absence. The entry budget applies
to the declared element count, and the per-value budget applies to each
value requested or validated. The payload rules for the four candidate types
are shared with field roots.

## PackedDDM scalar sequence candidate

PackedDDM uses bootstrap profile 3 and list root options 1. Its registry is
empty. Modes 1 and 2 use the same shared type and payload framing as
StandardDDM lists. Mode 3 carries the total element count, shared type and
a LENGTH_WIDTH-byte block count. Each block is encoded as its LENGTH_WIDTH-byte
element count, LENGTH_WIDTH-byte stride and contiguous fixed-width payload.
The count and stride of a block are both positive. Blocks must sum to the
declared total count and consume the file exactly. An empty sequence has
zero blocks. Apply the entry budget to both block and element counts.

When opening, readers validate block descriptors and ranges without
decoding their payloads. The logical index resolves to a block and a
zero-based offset within the block. No type or length is repeated per
element. Fixed record arrays will use schema descriptors described separately.

## Offset-indexed StandardDDM lists

StandardDDM mode 4 adds an offset-indexed homogeneous list. After count and
shared type, read a validity flag of one byte. Flag 0 means all values are
present. Flag 1 is followed by ceil(count / 8) validity bytes, low bit first.
Next read count+1 OFFSET_WIDTH-byte offsets relative to the beginning of
the following data region. The first offset is zero, offsets are monotone,
and the last offset equals the data region size. An invalid bit requires
an empty span and reports a logical NULL. A valid bit with equal offsets
reports a zero-byte value of the shared type. Zero-byte integer payloads
remain invalid. Other flag values are unsupported.

For scalar values, NULL has type ID 0 and a zero-byte payload. BOOL has
type ID 1 and exactly one payload byte of 0 or 1.

## Schema-directed record sequences

SchemaDDM uses profile 2 and PackedDDM fixed record arrays use profile 3.
Both select list root 1 and mode 5. The file registry remains empty.
After the record count, the descriptor carries ID_WIDTH bytes of schema ID,
LENGTH_WIDTH bytes of schema revision and LENGTH_WIDTH bytes of field count.
In declaration order, each field has ID_WIDTH bytes of field ID,
TYPE_WIDTH bytes of logical type, and LENGTH_WIDTH bytes of physical width.
Field IDs must be unique. Schema ID and revision identify this descriptor.

A positive width gives the exact byte extent. A zero width in SchemaDDM
selects an inline LENGTH_WIDTH-byte value length. PackedDDM requires a
positive width for every field. If all widths are positive, a record is
the concatenation of its fields and the sequence has exact extent
record count times the sum of field widths. If any field is variable,
each record starts with its own LENGTH_WIDTH-byte byte length. The fields
must consume that record body exactly. Field IDs and types appear only in
the descriptor. This candidate covers fixed and inline variable records.
Additional layouts receive distinct framing rules.

## Mixed-profile ContainerDDM candidate

Profile 0x14 with root options 0 is a container. The bootstrap registry is
empty. Its body starts with a LENGTH_WIDTH-byte section count, then the
directory. Each entry contains ID_WIDTH bytes of section ID, one byte of
profile ID, one required flag byte (0 optional, 1 required), OFFSET_WIDTH
bytes of absolute offset relative to this container, and LENGTH_WIDTH bytes
of stored length. Section IDs are unique. Entries are sorted by ascending
offset. Extents are contiguous, start immediately after the last directory
entry, and end at the container size. Each extent is nonempty.

Known sections each contain a complete DDM file with its own bootstrap,
widths and registry. Its internal offsets are relative to its own start.
Opening a container validates the directory. Selecting a section opens
its bounded file and verifies that its profile agrees with the directory.
Full validation visits all known sections, skips unknown optional sections
and rejects unknown required sections. Enforce a configurable container
nesting limit. Diagnostic locations are relative to the document on which
the API operation was called. Cross-section references and transformed
sections require additional grammar.

### Section-root references

REFERENCE type 0x15 has a payload of exactly REF_WIDTH little-endian bytes
containing a section ID in the immediate enclosing container. The target
must be a known section in that directory. The reference identifies a
section root through its stable ID, independently of its physical offset.
Full validation checks ID resolution but does not recursively follow value
references. Cycles therefore do not cause recursive validation.

## StandardDDM mixed root

StandardDDM root option 2 uses an empty file registry and the same bounded
directory framing as a container with exactly two entries. Section 0 is a
required StandardDDM field root. Section 1 is a required StandardDDM list
root. Directory order is field section then list section. Each component
uses the widths and metadata in its own header. Either component may
contain zero entries. The mixed-root field and index APIs address the
corresponding components independently.

### Nullable and optional SchemaDDM records

SchemaDDM mode 6 extends mode 5. Each field descriptor ends with a flags
byte. Bit 0 permits omission and bit 1 permits NULL. Other bits are
unsupported. Every record carries a length envelope regardless of field
widths. Its body begins with ceil(field count / 8) presence bytes and the
same number of validity bytes. Bits follow descriptor order, low bit first.
A missing field must permit omission and have a clear validity bit. A
present field with a clear validity bit must permit NULL. Both forms omit
physical field data. An explicit null returns a typed NULL. An omitted
field returns absence. Present valid fields use the same fixed or inline
payload framing as mode 5.
