# gUFO-RFC 3986

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uri#`. Turtle prefix `uri`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

RFC 3986, STD 66, January 2005, is the tracked edition (`references/rfc3986.txt`). No erratum is pinned. Normative references with a public text are pinned beside it: RFC 2234 (November 1997) and RFC 3629 (November 2003). ANSI X3.4-1986 and ISO/IEC 10646:2003 have no local text.

The board mark for this text is free-to-copy. The archetype copyright value is `original`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

`uri:URI` is the one URI class, an abstract individual. `uri:UriSyntax` is the grammar, a formal language. The match algorithm is recorded. Later specifications import this ontology and use `uri:URI`.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uri:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition and incorporated texts (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. uri:URI and uri:UriSyntax
ontology/foundational-abox.ttl Phase 1 examples, including one URI and the grammar
ontology/clauses.ttl           leaves 1.1, A, and B
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map is `docs/clause-map.md`. This phase declares `uri:URI` and `uri:UriSyntax` and no other domain class. Do not add a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

## Event-B

This ontology stays in OWL. No Event-B artifact is added.

The reasoned module is `https://hiltonroscoe.com/ns/gufo/uri#`. It imports gUFO and `https://hiltonroscoe.com/ns/gufo/markup#`, and it declares `uri:URI` and `uri:UriSyntax`. gUFO-markup has no Event-B model; its README on main records that it stays unrefined. RFC 2234, RFC 3629, ANSI X3.4-1986, and ISO/IEC 10646:2003 are citations. Scheme specifications, IDNA (RFC 3490), and a name-lookup system are not imported.

A machine names a class only from the closure of the module that declares the clause. Clauses 1.1 and A are that closure: an identifier and a grammar, present together, and disjoint. Every other clause of the pinned edition has no class in this repository, so it has no closure document. The algorithms in the edition change components, octets, and buffers. This ontology does not declare those individuals, and the spine is not selected merely so that a target can be named `uri:URI`.

| Clause | Reading |
|---|---|
| 1.1 | `uri:URI` is an abstract individual, disjoint from the grammar and from `gufo:Object`. The identifier and the resource it distinguishes are present together. How a scheme assigns or dereferences that identifier is left to the scheme specification. |
| 1.1.1 | A generic parser splits a reference into its major components, and scheme-specific parsing follows. The components are undeclared. |
| 1.1.3 | A locator and a name are uses of the one URI class. Later documents say URI. |
| 1.2 | Transcription, the separation of identification from interaction, and hierarchical naming are constraints on that same identifier. |
| 1.3 | The syntax notation is the cited ABNF of RFC 2234. |
| 2 | A URI is a character sequence drawn from a limited set. A protocol element uses that protocol's character encoding; otherwise the URI uses the encoding of the surrounding text. The coded character set is the cited ASCII. |
| 2.1 | A percent-encoding is the triplet for one octet. The two cases of a hexadecimal digit are the same value, and producers write the upper case. |
| 2.2 | Reserved characters delimit components. Replacing one with its percent-encoding changes how the identifier is read. The sets are part of the grammar. |
| 2.3 | Unreserved characters are data. A normalizer decodes a percent-encoded unreserved octet back to the character. The alphabet is part of the grammar. |
| 2.4 | Percent-encoding is applied while a URI is produced from its parts. On dereference, scheme-significant components are separated before a reserved octet is decoded. An unreserved octet may be decoded at any time. A data percent sign is written `%25`. The same string is encoded or decoded once. |
| 2.5 | Local encoding, the public interface, the URI repertoire, the data format, and the protocol are successive encodings of one name. A scheme that carries Universal Character Set text encodes it as the cited UTF-8 and then percent-encodes octets outside the unreserved set. |
| 3 | Scheme, authority, path, query, and fragment are parts of one identifier and are present together. When an authority is present, the path is empty or begins with `/`. That shape is not a phase. |
| 3.1 | The scheme names the specification that assigns identifiers within it. The assignment rules are that specification's. |
| 3.2 | User information, host, and port are parts of one authority. |
| 3.2.2 | Host is an IP literal, an IPv4 address, or a registered name, taken by first match. An implementation omits the version flag on the IPv4 and IPv6 forms. An unknown `v` literal, on dereference, is an unsupported address mechanism. A non-ASCII registered name is a UTF-8 percent-encoding. A DNS lookup uses the IDNA encoding of RFC 3490. Registered-name syntax past interoperability is left to each application's operating system. Those encodings and that lookup are citations. |
| 3.3–3.5 | Path, query, and fragment are further parts of the same identifier. Dot segments are for relative references and are removed by the algorithm in clause 5.2.4. |
| 4.1 | A URI reference is a URI or a relative reference. Parsing yields the five components, and first-match-wins is the grammar's disambiguation of those co-existing alternatives. |
| 4.2 | The target of a relative reference is the result of clause 5. A colon in the first segment is written as a dot-segment so it stays a path. |
| 4.3 | An absolute URI has a scheme and has no fragment. Scheme specifications define syntax inside that rule and leave fragment syntax to this document. |
| 4.4 | A same-document reference, dereferenced for retrieval, stays inside the current representation, so the dereference performs no new retrieval. Normalization before that comparison is allowed and is rarely done. |
| 4.5 | A suffix reference is completed by heuristics the edition leaves unspecified, and it is avoided where a relative reference is expected. |
| 5.1 | Except for a fragment-only reference, a base URI is established before a relative reference is parsed, and it matches `absolute-URI`. The sources, from innermost to outermost, are content, the encapsulating entity, the retrieval URI, and an application default. Embedding inside a media type is outside this specification. The application default varies by application. A reference used as a base is made absolute and loses its fragment first. |
| 5.2 | Resolution maps a reference and a base to the five components of a target that matches the URI rule. The base is parsed first; normalizing it is optional, and a reference is transformed to its target before that normalization. A non-strict parser may clear a scheme equal to the base scheme. Another implementation is accepted when its result matches this one. |
| 5.2.3 | Merge writes a relative path onto the base path, or onto `/` when the base has an authority and an empty path. |
| 5.2.4 | `remove_dot_segments` copies an input buffer into an output buffer, removing `.` and `..` segments, until the input is empty. The output is the path of the target. |
| 5.3 | Recomposition writes the five components back to one string and keeps an absent component distinct from an empty one. |
| 5.4 | The listed references are results of clause 5.2 against one base. They are the same algorithm. |
| 6.1 | An implementation compares strings, together with rules from the scheme definition. Comparison does not show that two URIs name different resources. Relative references are resolved before comparison. A comparison that selects a retrieval excludes the fragment. |
| 6.2.1 | Two URIs that are the same codepoint sequence, in one character encoding, are equivalent. |
| 6.2.2 | Syntax normalization lowercases the scheme and the host, uppercases the hexadecimal digits of a percent-encoding, decodes unreserved percent-encodings, and removes dot segments. |
| 6.2.3 | An empty path under an authority becomes `/`. An empty port, or the scheme's default port, is removed with its colon. The fragment is left as written. An empty authority is removed only when the scheme says so. Further rules, including the `http` port examples, belong to the scheme specification. |
| 6.2.4 | A client that has observed a redirect may later treat the two URIs as equivalent. The edition leaves that conclusion to the client. |
| 7 | Reliability, misleading user information, rare IP forms, back-end transcoding, and sensitive data are warnings. The edition fixes no single processor after-state for them. |
| 8 | This document requests no IANA action. Scheme registration stays with BCP 35. |
| A | `uri:UriSyntax` is the collected grammar, one formal language. The productions are parts of that one rule-set. |
| B | Appendix B's regular expression splits a reference into components. The OWL coverage already records that character-level match. The appendix declares no class. |

Clauses 1.1 and A are the whole closure, and that closure has no event class and no component class. The OWL modules are the formalization.
