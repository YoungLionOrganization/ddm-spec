# DDM 1.1 format specification in development

## Bootstrap and feature envelopes

The 16-byte prefix, registry entry framing and existing profile bodies in
[the 1.0 draft](BOOTSTRAP-DRAFT.md) apply unless this document specifies a
version-specific rule. Byte 4 is the major version and byte 5 is the minor
version. The new writer writes 1.1. Readers retain explicit dispatch for
1.0 and 1.1 and reject other versions. In 1.0, the last registry entry must
end at the declared header boundary.

In 1.1, bytes between the end of the registry and the header boundary are
feature envelopes. Each comprises a 16-bit feature ID, one flags byte, a
32-bit payload byte length, and that many payload bytes. All multibyte
fields are little-endian. Flag bit 0 marks a feature required. Other flag
bits are unsupported. ID zero is reserved and IDs are unique per header.
There is no padding and no envelope count. A reader must prove each extent
fits inside the header before processing its payload. The required
feature assignments follow the sections that define their payloads.

An unsupported required feature prevents opening the document. An unknown
optional feature is opaque metadata. Preserve its ID, flags, payload, and
relative envelope order when re-encoding without an explicit request to
discard it. An empty feature sequence is valid. All existing profile
payload rules remain applicable when optional unknown feature envelopes
are present.

## Nested StandardDDM values

LIST (0x11) and TUPLE (0x14) bodies start with LENGTH_WIDTH bytes of
element count. Each item is TYPE_WIDTH bytes of logical type, LENGTH_WIDTH
bytes of byte length and the payload. LIST and TUPLE share the framing and
preserve their distinct logical identities.

RECORD (0x10) bodies start with LENGTH_WIDTH bytes of field count. Each
field is ID_WIDTH bytes of field ID, LENGTH_WIDTH bytes of byte length and
the payload. The current document's field registry supplies each field
type. Each ID must be declared and may occur once in a record. The same
registry may therefore declare fields used only in nested records.

UNION (0x19) carries one typed item encoded as in a LIST, without a count.
Its discriminator is the item's TYPE_WIDTH value.

Each nested value must consume its bounded payload exactly. A child extent
cannot cross the enclosing value boundary even when bytes remain in the
file. A caller-configured nesting limit and nested element budget apply
to recursively validated values. Lookup by ordinal is zero-based. A
missing position or record field returns absence.

## List-root field registry

Required feature ID 0x0001 adds a document-local field registry to a
StandardDDM or PackedDDM list root. The bootstrap registry count remains
zero. The envelope payload begins with a one-byte registry descriptor
version of 1, followed by a LENGTH_WIDTH-byte positive declaration count.
Each declaration uses the bootstrap registry entry framing and the same
document metadata widths. IDs are unique within this descriptor, names
are UTF-8, and the payload ends after the last declaration.

The declarations resolve field IDs inside nested RECORD values anywhere
in the list's logical values, including inside tuples, unions and map
values. A child document uses its own registry. There is no inheritance
from a container, local body-field insertion, or repeated TYPE byte in a
RECORD. The existing lookup and validation rules apply to each nested
field. A reader that lacks this feature rejects the required envelope
before interpreting the list body.

Feature ID 0x0001 with optional flags remains opaque for compatibility
with documents written before the required assignment.

## Additional scalar values

FLOAT (0x04) encodes IEEE 754 binary32 or binary64 in little-endian order.
The enclosing extent selects the representation from exactly four or
eight bytes. Preserve bit patterns on read, including zero sign, subnormal
values, infinities and NaNs. A stored FLOAT payload has no implied arithmetic
or rounding operation.

DECIMAL (0x07) is exact coefficient times ten to the power of exponent.
Encode a LENGTH_WIDTH-byte coefficient byte count, a signed two's complement
coefficient, a LENGTH_WIDTH-byte exponent byte count, and a signed two's
complement exponent. Both integers are nonempty, arbitrary-width and
little-endian. The decimal's extent ends after its exponent. Reading raw
parts preserves scale and sign extension.

TIMESTAMP (0x08) encodes a signed arbitrary-width two's complement nanosecond
offset from 1970-01-01T00:00:00Z on the POSIX timeline, without leap seconds.
DURATION (0x09) encodes a signed arbitrary-width two's complement count of
nanoseconds. Both use little-endian bytes and allow negative values.

## PackedDDM run-length encoded sequence

Mode 7 keeps the PackedDDM list prefix: one mode byte, a LENGTH_WIDTH-byte
total logical count, and one shared TYPE_WIDTH-byte logical type. A
LENGTH_WIDTH-byte run count follows. Each run contains a LENGTH_WIDTH-byte
repeat count, a LENGTH_WIDTH-byte payload byte length, and one value.
A repeat count must be positive. Repeat counts must sum exactly to the
logical count. Runs must consume the payload exactly. Both counts are
bounded by the configured entry budget. Opening requires scanning the
run descriptors and extents. Index lookup decodes only the run payload
containing the ordinal, and full validation checks each distinct run
payload once.

## PackedDDM bit-packed UINT sequence

Mode 8 uses the same list prefix with shared type UINT. A one-byte
bit-width in the range 1–64 follows. Each element occupies that width in
a contiguous bitstream. Bit 0 of element 0 is the low bit of the first
byte. Element order and bit order both increase from the low bit toward
the high bit. The stream has exactly ceil(count × bit-width / 8) bytes.
Unused high bits of the final byte are zero. Bounds-checked index lookup
returns the selected value as a minimal, nonempty little-endian UINT.

## PackedDDM dictionary sequence

Mode 9 starts with the PackedDDM mode, logical count and shared type.
A LENGTH_WIDTH-byte dictionary count follows. Each entry is a
LENGTH_WIDTH-byte byte length and one value of the shared type. Entries have
zero-based ordinals in stored order. After the dictionary, the payload
contains exactly logical count fixed-width ID_WIDTH-byte indices. Both
counts are subject to the entry budget. Opening validates all dictionary
entry extents and the index region size. Lookup reads the selected index
and its value. Full validation checks every dictionary value and index.
An index outside the dictionary is invalid.

## MAP and SET with scalar identities

MAP (0x12) starts with LENGTH_WIDTH bytes of pair count. Each pair is a
typed key followed by a typed value, using the same framing as a LIST
item. Values can be any supported type. SET (0x13) starts with a
LENGTH_WIDTH-byte element count and uses the typed item framing.

Map keys and set members in this layout are NULL, BOOL, INT, UINT,
STRING, BYTES, TIMESTAMP or DURATION. Identity includes the logical type.
Compare strings by exact UTF-8 bytes and BYTES by their exact octets.
For unsigned integers remove redundant high zero bytes. For signed
integers and temporal scalars remove redundant high sign-extension
bytes. Retain one byte for zero and minus one. Duplicate map keys and
set members are invalid even when their encoded widths differ. Pair
and element lookup uses zero-based stored order. Canonical ordering of
all value types and composite keys require further rules.

## SchemaDDM defaults

Mode 7 under SchemaDDM extends the mode 6 descriptor and presence/validity
record framing. Descriptor flag bit 2 declares a default and requires the
optional bit to be set. After the flags, a default consists of LENGTH_WIDTH
bytes of byte length and one value of the field's declared logical type.
The field's physical width applies to present record values. The default
is independently length-delimited in metadata. A reader validates default
metadata during opening.

Raw access keeps an absent field absent. Resolved access using the
descriptor's schema identity and revision substitutes the default only
for an absent field in an existing record. A present NULL is unchanged.

## SchemaDDM fixed prefix and offset-indexed tail

SchemaDDM mode 8 uses the mode 5 field descriptors and a LENGTH_WIDTH-byte
record byte length. Width-zero descriptors select variable fields. At
least one is required. Each record body contains all fixed-width values in
descriptor order, then an offset table, then the variable payload. The
table has one OFFSET_WIDTH-byte offset for each variable field plus an
end offset. Offsets are relative to the beginning of the variable data.
The first is zero, offsets are monotone, and the last equals the data
length. Interpret values in descriptor order within each group. Equal
offsets represent an empty payload of the field's declared type.

## Chunked BlobDDM

Profile 0x10 with list root option 1 and mode 10 holds a BYTES resource.
The registry is empty. A LENGTH_WIDTH-byte chunk count follows the mode.
Each chunk has one codec byte, LENGTH_WIDTH bytes of stored length,
LENGTH_WIDTH bytes of logical length, four little-endian bytes of CRC32C
over the stored bytes, then the stored payload. Both lengths are positive.
The wire codec values are assigned independently of any library's provider
enum.

| Codec byte | Stored payload |
| --- | --- |
| 0 | Raw bytes with equal logical and stored lengths |
| 1 | A single Zstandard frame |
| 2 | A single LZ4 frame without an external dictionary |
| 3 | A single RFC 1950 zlib stream carrying DEFLATE without a preset dictionary |

A zero-chunk blob is empty. Compressed payloads require full consumption of
the extent. Concatenated frames, extra bytes and mismatched decoded lengths
are invalid. A reader lacking an assigned provider can still inspect the
directory and returns a provider error when it reads the affected chunk.

Readers index chunk extents on opening without reading their contents.
Each touched chunk is bounded by the configured value and expansion budgets.
Its CRC is verified before returning bytes or invoking a decompression
provider. Unknown codec bytes are distinguishable from disabled providers
and checksum failures. A range may cross chunks and may be empty at the
logical end.

## Authenticated ContainerDDM sections

For a 1.1 ContainerDDM directory, bit 0 of the flags byte marks a required
section and bit 1 marks an AES-256-GCM section. Other bits are reserved.
An encrypted section extent consists of an eight-byte little-endian key
ID, a 12-byte nonce, a 16-byte authentication tag, and ciphertext. The
ciphertext decrypts to a complete child document. Its size equals the
logical child size. The parent profile and section ID are stable during
relocation, and the encrypted child retains its own header and registry.

Authenticate 26 bytes of associated data in this order: the ASCII bytes
`DDM1SECT`, eight little-endian bytes of section ID, the one-byte child
profile, its complete flags byte, and eight little-endian bytes of key ID.
The key ID resolves through the caller's key provider. Verify the tag
before parsing or exposing any child bytes. Missing providers, missing
keys, and invalid tags produce distinct errors. Failures during validation
against encrypted child bytes are anchored at the stored section offset.

## Canonical value bytes

A canonical value is framed by a one-byte logical type and an unsigned
eight-byte little-endian body length. The body of a NULL, BOOL, STRING or
BYTES value retains its validated bytes. Normalize INT, UINT, TIMESTAMP
and DURATION using their minimal width while retaining one byte. A FLOAT
uses little-endian binary64, with a single quiet NaN bit pattern
0x7ff8000000000000 and positive zero for either sign of zero.

A DECIMAL stores the minimal signed coefficient and exponent, each
preceded by its canonical eight-byte little-endian length. Remove decimal
trailing zero digits from the coefficient and increase the exponent to
match. Encode zero as coefficient and exponent zero.

A composite starts with an eight-byte little-endian element count.
LIST, TUPLE and UNION keep their order and canonicalize each child.
RECORD sorts by numeric field ID, which precedes its canonical value as
an eight-byte little-endian ID. MAP sorts pairs by lexicographic
canonical key bytes. SET sorts by canonical member bytes. Both contain
canonical values including their own type and length framing. A MAP
count counts pairs. REFERENCE values require a separate identity context
and have no canonical value bytes in this revision.

## Persistent snapshot deltas

DeltaDDM uses profile 0x0D, list root 1 and mode 11 with an empty registry.
After the mode, a LENGTH_WIDTH-byte edit count precedes OFFSET_WIDTH-byte
base and target sizes, a 32-byte SHA-256 base digest, and a 32-byte target
digest. The digest covers complete stored document bytes. Each edit
contains OFFSET_WIDTH bytes of base offset, OFFSET_WIDTH bytes of removal
length, LENGTH_WIDTH bytes of insertion length, and its insertion bytes.

Edits are ordered in base coordinates and cannot overlap. Multiple
insertion-only edits at the same coordinate preserve directory order.
All removals fit the declared base. The combined edits produce exactly
the declared target length and consume the complete delta document.
Structural validation only requires the delta itself. Application requires
the matching base and digest, validates reconstructed bytes and the target
digest, and publishes the result at a fresh snapshot path.

## Dynamic and opaque fields

Type 0x1B is a dynamic descriptor in a field registry or record schema.
Its length-delimited field payload begins with the actual TYPE_WIDTH-byte
type followed by bytes of that type. The declared field length includes
the discriminator. A discriminator cannot be another dynamic descriptor.
Static fields keep their ID, length and payload framing without a type byte.

Type 0x1A is an opaque extension value. Preserve the entire payload in
the read API and during compatible writing. It has no canonical logical
representation until its extension identity and comparison rules are known.
Legacy 1.0 files do not use these type assignments.

StandardDDM 1.1 can also use PackedDDM mode 3 for homogeneous adaptive
blocks and mode 5 for sequences of records sharing a schema descriptor.

## SchemaDDM capacity slots with overflow storage

Mode 9 uses length-delimited records and mode 5 field descriptors. Here
the descriptor width is inline capacity. An additional one-byte flag
permits overflow when set to 1. Flag 0 disallows overflow. Each record
stores its fixed-size slots first, then an overflow tail.

A slot starts with one storage-kind byte, a LENGTH_WIDTH-byte value
length, and an OFFSET_WIDTH-byte overflow offset. Its inline area
occupies the declared capacity. Storage kind 0 requires an offset of zero,
a length no greater than capacity, and zero padding after the inline
payload. Kind 1 requires overflow permission, length greater than capacity,
and a zeroed inline area. Its offset is relative to the beginning of the
tail. Overflow regions are contiguous in field order and consume the
tail exactly. The record byte length bounds slots and overflow.

### SchemaDDM mode 12 with presence and capacity

Mode 12 is a SchemaDDM 1.1 record layout. The schema ID and logical
revision use the existing descriptor fields. The mode selects the
physical layout independently of that revision. Modes 5 through 9 keep
their original meanings.

Each field descriptor uses the mode 9 layout with flag bits 0 through 3
assigned to optional, nullable, default, and overflow respectively.
Other bits are reserved. A default requires the optional bit and uses
the mode 7 length-prefixed payload. A dynamic declaration includes its
type discriminator in any present payload and stored default.

Each length-delimited record starts with the mode 7 presence and
validity bitmaps, including zeroed unused high bits. All field slots
follow, including slots for absent or explicitly null values. An
absent field requires the optional bit, has a clear validity bit, and
has an all-zero slot. An explicitly null field requires the nullable
bit and also has an all-zero slot. A present and valid field follows
the mode 9 slot and overflow rules. Overflow offsets are relative to
the end of the slot region. Only present and valid fields consume
overflow bytes. A default is used only by resolved lookup when its
field is absent.

Migration between logical revisions uses stable field IDs. Editing the
schema descriptor does not reinterpret a file encoded under an older
revision. A migration must preserve missing, null, empty, and populated
values and fail when a requested mapping would silently drop data.

### Authenticated BlobDDM chunks

BlobDDM mode 13 uses the mode 10 chunk encodings and requires at least
one chunk. A 16-byte blob identity and an eight-byte little-endian key ID
follow the chunk count. Writers must provide a unique blob identity
for each independently authored blob under the same key.

The mode 10 per-chunk codec, sizes and CRC32C fields precede a 12-byte
AES-GCM nonce and a 16-byte tag. The stored length counts ciphertext
only. CRC32C covers the stored ciphertext. AES-256-GCM encrypts the
encoded chunk before it is stored. The raw codec has equal stored and
logical lengths. After authentication, a framed codec must decode to
the declared logical length.

Associated data is the four ASCII bytes `DDB1`, then the 16-byte blob
identity and one codec byte. Append the key ID, chunk count, starting
logical offset, stored byte length, and logical byte length, each as
an eight-byte little-endian integer. This binds ciphertext to the blob
identity and chunk position. A caller that expects a particular blob
can verify its identity against a trusted reference.

A reader may inspect chunk extents without keys. It verifies the stored
CRC, obtains the key by ID, authenticates the chunk and only then returns
its bytes or invokes a decompression provider. A missing provider and a
missing key are distinct from a failed authentication. Writers use a new
provider-generated nonce for every encrypted chunk.

A streaming writer can emit this framing to a nonseekable output. It
computes the chunk count from the declared logical extent and chunk
partition before writing the prefix. Each chunk's encoder determines its
stored length before sealing and emitting that chunk. Incomplete output
from a failed stream is not a published document.

## Document-local custom type registry

Required feature ID 0x0002, descriptor version 1, defines a local type
registry in a StandardDDM 1.1 field or list root. Its payload contains
these fields in order. All integers in this descriptor are little-endian.

| Field | Encoding |
| --- | --- |
| Descriptor version | One byte, 1 |
| Registry identity | 16 bytes, nonzero |
| Registry revision | Eight bytes, positive |
| Definition count | Two bytes, positive |
| Definitions | Repeated entries, ordered by increasing local type ID |

Each entry contains a two-byte local type ID in 0x0100–0xFFFF, a 16-byte
nonzero stable type identity, an eight-byte positive type revision, a
one-byte base type, a one-byte namespace byte count and a one-byte
display-name byte count, followed by the namespace and name bytes. Both
strings are nonempty UTF-8. The base type is a built-in BOOLEAN through
DURATION (0x01–0x09), RECORD through TUPLE (0x10–0x14), or UNION (0x19).
The descriptor ends after the last entry. Every local ID must fit the
document's TYPE_WIDTH. A registry cannot publish two local IDs for the
same namespace, stable type identity and type revision.

A declaration, dynamic discriminator or other explicit TYPE may select
a custom type in the same document. Its payload uses the base type's
framing and validation rules. This introduces no extra discriminator
into statically typed fields. The base does not consume a separate TYPE
in the payload. Nested RECORD lookups use the document's field registry
as usual. MAP keys and SET members retain the built-in scalar identity
rules. Custom values are therefore supported as MAP values and as
members of ordinary lists, tuples and records.

A type's identity tuple contains the namespace bytes, stable type
identity and type revision. Local ID, registry revision and display name
do not affect that tuple. A publisher must change the type revision when
its logical contract changes. Registry inheritance, retired IDs and
cross-document compound canonical identity have no framing in descriptor
version 1. A required registry cannot be inherited by a container child.
A reader that lacks this required feature rejects the document. Optional
feature ID 0x0002 retains its opaque interpretation. Unregistered custom
types are rejected when used, even if the producer declares a field that
refers to the custom type.

A scalar custom value's canonical node uses marker 0xFF and an
eight-byte body length. The body consists of an eight-byte namespace
length, namespace bytes, the stable type identity, the eight-byte type
revision, and the complete canonical node of the base value. The
registry ID, registry revision and display name are omitted. Its base
node remains typed, so definitions that disagree on the base do not
canonicalize to the same bytes. Canonicalization of custom compound
values is left to a later descriptor with stable field identities.
