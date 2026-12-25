# DDM specification

DDM is a language-independent binary data standard and the foundation for a database and a portable function runtime. A logical UINT may occupy one byte in a record and three bytes in a packed column. A reader obtains the type and physical boundaries from the active registry, schema or layout descriptor. Both representations must yield the same logical value.

## Where to start

| If you need to… | Read |
|---|---|
| Recover the original goals, examples or terminology | [Complete English architecture brief, sections 1–71](SOURCE.md) |
| Read master architecture and numbered requirements | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Track unresolved wire decisions | [WD register](docs/OPEN-WIRE-DECISIONS.md) |
| Understand the type, framing and compatibility constraints | [Design requirements](DESIGN.md) |
| Check what has been approved and what remains open | [Architecture decision report](DECISIONS.md) |
| Find the repository responsible for a requirement | [Coverage and evidence index](COVERAGE.md) |
| Plan work across the eleven program phases | [Program roadmap](ROADMAP-PROGRAM.md) |
| Prepare a proposal for the standard | [Granular roadmap with architecture line references](ROADMAP.md) and [contribution rules](AGENTS.md) |

## Project boundaries

The standard owns the meaning of bytes across languages. The C++ reference library owns the behavior of its APIs and tools. Independent fixtures allow an implementation in another language to demonstrate interoperability without linking the reference library. Database durability and explicit function execution have their own contracts and tests.

| Repository | Deliverable |
|---|---|
| [ddm-core](https://github.com/YoungLionOrganization/ddm-core) | Reader, writer, storage primitives, conversion, inspection and command-line tools |
| [ddm-db](https://github.com/YoungLionOrganization/ddm-db) | Catalog, storage engines, recovery, concurrency and query processing |
| [ddm-runtime](https://github.com/YoungLionOrganization/ddm-runtime) | Function metadata, IR verification and explicitly authorized execution |
| [ddm-conformance](https://github.com/YoungLionOrganization/ddm-conformance) | Portable vectors, compatibility evidence and reproducible results |

The brief contains candidate identifiers, layouts and examples. Their final wire assignments require a versioned grammar. The first reader release has owner-approved scope decisions in the decision report. COLOR, UUID and GRADIENT remain proposed wire allocations until reviewed grammar and independent fixtures. A specification milestone closes when a second implementer can derive the expected output or error from the published rule and its examples.

## License

This revision is licensed under the [GNU Lesser General Public License v3.0 only](LICENSE) (`LGPL-3.0-only`), except where separately noted. The LGPL incorporates the [GNU GPL v3](COPYING). Include both texts when redistributing this project.
