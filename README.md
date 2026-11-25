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
