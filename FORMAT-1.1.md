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
fits inside the header before processing its payload. No feature IDs are
assigned by this chapter.

An unsupported required feature prevents opening the document. An unknown
optional feature is opaque metadata. Preserve its ID, flags, payload, and
relative envelope order when re-encoding without an explicit request to
discard it. An empty feature sequence is valid. All existing profile
payload rules remain applicable when optional unknown feature envelopes
are present.
