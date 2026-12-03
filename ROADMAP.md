# Specification delivery milestones

The specification describes DDM independently of a language ABI, native pointer size or database implementation. A maintainer should be able to hand each published grammar to another implementation team together with its fixtures.

| Milestone | Work product | Exit criterion |
|---|---|---|
| Logical model | Type identities, equality, ordering, width independence, nullability, missing versus empty, canonical representations and extension constraints | Two readers agree on the meaning of a value represented with different permissible physical widths. Each exception has a named rule. |
| Bootstrap | File signature, version discovery, header lengths, base widths, extension envelopes, features and section directory | Hand-decode a complete file from byte zero. Reject a header shorter than its prefix, a directory outside its container and an unknown required feature. |
| Registry and root grammar | Scoped IDs, reserved ranges, inheritance rules, schema references and field/list/mixed roots | Two child scopes may reuse an ID with distinct meanings. Duplicate definitions in one scope and unresolved required types produce specified outcomes. |
| Layout catalog | Independent grammar for each profile plus valid encoding, storage and access combinations | Publish addressing, growth, validation and conversion examples per layout. Mark framing origin and size units on every offset and length. |
| Compatibility | Read/write capability claims, version negotiation, unknown values, allowed migration and canonicalization | Exercise older and newer readers on the same fixture pair. Demonstrate how a converter handles a field it cannot interpret. |
| Publication | Versioned rule set, allocation tables, linked fixtures, unresolved items and release notes | The coverage table names an owner for each original requirement. Every supported wire claim resolves to a rule, fixture and result. |

## A worked review for one numeric rule

Start with a logical UINT of 256. Its minimal little-endian unsigned payload in the brief is `00 01`. A three-byte fixed-width schema stores `00 01 00`. Both must decode to 256. A one-byte slot raises the declared overflow behavior. A test that accepts 0 after truncation fails this rule. Repeat the review for a signed INT at the sign boundary and for a value that exceeds 64 bits. Publish the profile, width source and expected byte consumption with each case.

## How to close a milestone

Record the published spec revision, the exact decision for any provisional IDs, all fixture IDs and the consuming implementation revisions. Use the status vocabulary in section 70. A specification-only feature may have diagrams and example bytes while its reference implementation remains pending. Keep that distinction visible in the release report.
