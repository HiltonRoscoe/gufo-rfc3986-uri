# Clause-to-phase map

RFC 3986, STD 66, January 2005. Uniform Resource Identifier (URI): Generic Syntax. No erratum is in force. The tracked copy is `references/rfc3986.txt`.

Normative documents incorporated by reference, pinned when a public text exists:

| Document | Where it is pinned | Row |
|---|---|---|
| RFC 2234, ABNF, November 1997 | `references/rfc2234.txt` | T4. Citation. No ontology models that edition. `https://hiltonroscoe.com/ns/gufo/abnf#` tracks RFC 5234, a different edition, and is not imported. ABNF classes are not declared here. |
| RFC 3629, UTF-8, STD 63, November 2003 | `references/rfc3629.txt` | T4. Citation. No ontology models that edition. `https://hiltonroscoe.com/ns/gufo/utf8#` is not imported. |
| ANSI X3.4-1986 | no local text | T4. Citation. |
| ISO/IEC 10646:2003, December 2003 | no local text | T4. Citation. The character-code chart is not axiomatized. |

Obsoleted specifications named by RFC 3986. Citation, not an import, and not a second URI class:

| Document | Row |
|---|---|
| RFC 2396, August 1998 | T4 |
| RFC 2732, December 1999 | T4 |
| RFC 1808, June 1995 | T4 |
| RFC 1738, December 1994 | T4 |

Later specifications import `https://hiltonroscoe.com/ns/gufo/uri#` and use `uri:URI`. They do not declare a second URI class.

## How this ontology refers to others

The rows above are copied into the comment of `ontology/foundational.ttl` before the class axioms.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | Every core module. Not a reference-table row. |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith. Not a reference-table row. |
| URI | New class `uri:URI` | Abstract individual, then `gufo:AbstractIndividualType`. Not a subclass of a markup class. |
| URI grammar | Narrowing `uri:UriSyntax` of `markup:FormalLanguage` | No owner axiom is false of this class. |
| Match algorithm | Recorded | Appendix B. Not a class. |

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. This spine has no `gufo:Kind` of `gufo:Object`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | 1.1 encoded by `uri:URI`. A encoded by `uri:UriSyntax`. B recorded. |

Sections other than these three leaves are not claimed in this phase. Resolution (section 5) and comparison (section 6) are algorithms of a later phase. They are not closed here.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- A numbered section with no child section is a leaf.
- The opening of a section that has children is its own leaf when that opening states a normative definition.
- Status is `encoded`, `shacl-encoded`, `term-encoded`, `regex-encoded`, `recorded`, or `not-applicable`.
- `recorded` needs `nonAxiomatizationRationale`. A normative production is not closed by a boilerplate rationale.
- `not-applicable` is only a numeric limit, and the manifest leaf sets `numericLimit true`.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML, XHTML, XML, and text file there. `ontology/extracted-manifest.txt` is that extraction, including section ids and production ids. `ontology/provisions.tsv` is the requirement rows. A `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, or `SHALL NOT` sentence cannot be closed by "not an axiomatizable concept", "not axiomatized as an ontology element", "motivational/informative", or "recorded elsewhere".
- Competency questions live in `cq/foundational-cq.ttl` and use `https://hiltonroscoe.com/ns/gufo/cq#`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Type / token

`uri:URI` is the type. `uri:sampleUri` is one token of that type. The grammar is one abstract individual, `uri:genericUriSyntax`, of the type `uri:UriSyntax`. The publication `uri:rfc3986` defines that individual. The publication is an object. The grammar is not that object. A URI is not a quality and does not carry a literal.
