# ImmutableDDM block store

A block store is an auxiliary representation for immutable DDM snapshots.
The snapshot itself is a complete DDM document whose original wire version,
profile and logical contents are preserved.

A store names each block by 64 lowercase hexadecimal characters containing
its SHA-256 digest, followed by `.ddm-block`. Every nonterminal block has
the exact block size in the manifest. The terminal block contains the
remaining positive byte count, which may equal the block size. Inserts
create a fresh path. An existing block may be reused after its contents
have been checked against its identity.

## Snapshot manifest version 1

A manifest's fixed little-endian prefix is 64 bytes.

| Offset | Bytes | Meaning |
| --- | --- | --- |
| 0 | 8 | Magic and version `44 44 4D 42 01 00 00 00` |
| 8 | 8 | Positive block size in bytes |
| 16 | 8 | Positive logical document length |
| 24 | 8 | Block count |
| 32 | 32 | Ordered Merkle root |
| 64 | 32 × block count | Block SHA-256 digests in logical order |

Block count is the ceiling of logical length divided by block size.
The file ends after its final digest. The magic distinguishes this
auxiliary object from a DDM file. A host rejects an unrepresentable
block size and applies its own file, block count and allocation limits.

Use SHA256(`00` followed by the digest) for a leaf and SHA256(`01`
followed by the left and right child hashes) for a branch. Split a nontrivial
tree before its largest power-of-two prefix smaller than the tree size.
A Merkle root alone does not authenticate an untrusted manifest.

Restoration checks framing, the root, each block's identity and length, and
the complete assembled DDM document before publishing it. Publication uses
a fresh path. Failed snapshot construction can leave unreferenced blocks.
A future catalog or garbage collector needs a retention and concurrency
protocol before it can safely reclaim them.
