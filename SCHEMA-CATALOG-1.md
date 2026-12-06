# Schema catalog entry format 1

A catalog can persist multiple physical layouts for one logical schema
revision. An entry key contains four unsigned integers: logical schema ID,
logical schema revision, physical layout ID and physical layout revision.
Both physical numbers are positive. The physical layout ID does not repeat
the mode byte. Each layout revision stores its own mode and widths.

The directory entry name is `schema-<id>-<revision>-<layout>-<revision>.ddm`.
Numbers use ASCII decimal without leading zeroes, except for zero itself.
The entry is a ContainerDDM 1.1 document with exactly two unencrypted,
required sections.

| Section ID | Profile | Contents |
| --- | --- | --- |
| 1 | StandardDDM 1.1 | Field root declaring exactly four UINT fields. Field IDs 1 through 4 correspond to the key components in order. Each payload is eight-byte little-endian UINT. The names are descriptive. |
| 2 | SchemaDDM 1.1 | A list root with zero records. Its schema ID and revision match the first two key components. Its physical descriptor includes fields, defaults, capacity and actual metadata widths. |

Readers check the expected key against both sections and validate the
container and children before returning a descriptor. A filename alone
does not establish a schema or layout identity. The same complete key
cannot be published twice. Physical revisions and distinct layouts can
coexist without replacing previous entries.

This format persists existing SchemaDDM descriptors without changing the
data file format or introducing a second schema grammar. Logical constraint,
growth and migration policy descriptors have no assignments in this version.
