# DDM-03-S · BlobDDM 1.1 range behavior

Candidate implementation notes, 2026-12-25. The existing [mode 10](../FORMAT-1.1.md#chunked-blobddm)
and [mode 13](../FORMAT-1.1.md#authenticated-blobddm-chunks) grammar governs.
This adds no reader requirement for earlier versions. WD-029 and the
10.5.2–3 freeze decisions remain open. Scheduling, indexing, limits and
diagnostic choices below describe Core. A portable forward-only API and
uniform cancellation precedence across implementations remain proposals.

## Behavior table

| 1.1 rule or observed Core behavior | Independent DDM-03-C probes |
| --- | --- |
| Logical bytes concatenate positive chunk lengths. Check each physical extent and prefix sum before addition. The final length need not equal its predecessor. A raw count of zero permits only the empty range. Mode 13 needs at least one chunk. | B-cross, B-empty, B-tail, B-malformed |
| Use the half-open interval [start,start+length). Require start ≤ size and length ≤ size−start, including length zero. Reject invalid requests at the logical start. | B-eof, B-range, B-overflow, B-large-4294967333 |
| Indexed open checks framing, including skipped chunks. Truncation of a declared extent is reported at its encoded payload start. A short forward transfer reports the first missing encoded byte. | B-short, B-truncated, B-input |
| A range verifies only touched payloads. CRC32C covers stored bytes. A damaged second payload leaves the first readable. Full validation checks all chunks. | B-before, B-middle, B-full |
| Raw 0 requires equal sizes. Zstd 1, LZ4 2 and zlib DEFLATE 3 require exactly one fully consumed frame and the declared logical output. Unknown codecs fail at the descriptor. Assigned but unavailable codecs fail on access at the encoded payload. | B-zstd, B-lz4, B-deflate, corresponding B-pipe cases and [frame controls](https://github.com/YoungLionOrganization/ddm-conformance/blob/b4d0c6d/fixtures/blob-codecs.md) |
| Mode 13 checks ciphertext CRC before provider, key resolution and GCM verification including identity and placement. Authenticate before decoding or releasing even a slice. Missing key, unavailable provider and failed tag are distinct. | B-auth, B-tag, B-pipe-auth, B-pipe-tag |
| Serial and parallel sinks receive verified slices in logical order. Consume errors in the same order even if speculative verification finishes first. Cancellation may preempt a pending error at a checkpoint. Discard queued results on failure. | B-order, B-middle, B-cancel, B-during |
| A caller-owned stream can retain an earlier prefix or part of a failed write. Core reports the logical start of the failed write. Treat the entire sink as unsuccessful. File publication must stage privately and commit only after successful completion under the destination policy. | B-sink, B-middle and Core tests/revisions.cpp collision and invalid edit checks |
| Share input, work, live allocation, materialization, expansion and output budgets across workers. A short slice cannot evade a chunk limit. Serial fallback still enforces the operation limits. | B-budget, B-cap, B-large-1048574 and Core tests/blob_stream.cpp |
| Private extent tables and verified cache entries belong to one immutable snapshot. Reopen after replacement. Retained readers on an old file handle keep their original extents. Borrowed memory must stay immutable. | B-index and Core tests/revisions.cpp replacement |
| The forward-only Core operation consumes a known-size encoded document once, skips untouched payloads and checks final framing and range at EOF. A late failure can follow writes. It creates no reusable reader. | B-forward, B-truncated and B-pipe cases |

## Independent examples and reconciliation

The [oracle](https://github.com/YoungLionOrganization/ddm-conformance/blob/b4d0c6d/tools/blob_cases.py)
uses ASCII chunks `123456789`, `123456789`, `xyz`. [7,21) yields
`89123456789xyz`. The second payload begins at encoded byte 42.
Its corruption yields only the first nine bytes when streaming from zero.

For the sparse case let (i,k) be quotient and remainder modulo 1048576.
The first and last two positions of each full block and the first two
positions and last byte of the final 37-byte block carry
`1 + (73 + 17*k + 31*(i mod 7)) mod 255`. Other bytes are zero.
B-large-4294967294 straddles 2^32 and yields hex `39 4a 69 7a`.
B-large-4294967331 selects the final two bytes. Reproduce in ddm-conformance:

```sh
PYTHONPATH=tools python3 -B - <<'PY'
from blob_cases import large_cases, expected
assert large_cases()['B-large-4294967294'] == '394a697a'
assert (b'123456789'*2+b'xyz')[7:21].decode() == expected([])['B-cross']
print(large_cases())
PY
```

Core `f709147` and corpus `b4d0c6d` matched on Linux with one and four
requested workers, including all four large probes with providers disabled.
OpenSSL, Zstd and DEFLATE matched the small enabled expectations.
No byte discrepancy was observed. Indexed and forward truncation diagnostics
differ as shown above. B-index observes a LazyReader cache hit on raw data.
Authenticated plaintext caching remains off by default. These API observations
do not establish profile approval or a wire-level error taxonomy.
