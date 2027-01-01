---
input: schemas/skills/terminology-management/input.schema.json
output: schemas/skills/terminology-management/output.schema.json
---

# terminology-management

> Skill id: `terminology-management` · Package: `fhir-ig-authoring` ·
> Named by the calling layer's authoring process, in its `Terminologist`
> lane.

Bind a DAK's data elements to standard terminologies, and manage the value sets
and concept maps that result.

> **Sourcing.** ICD-11, SNOMED CT and LOINC are external code systems with
> their own licences, release cycles and editorial rules; FHIR's terminology
> layer is HL7's. This skill states how binding is worked **in this harness**
> and defers to those authorities for the semantics. Which code to choose for
> a given concept is the terminologist's judgement, not this skill's.

## Inputs and outputs

`fhir-harness/schemas/skills/terminology-management/`:

- **in** — `operation` (required), `targetStandard`, `inputFile`
- **out** — `resources` (required), `unmappedConcepts`

**`unmappedConcepts` is the important output.** A binding pass that maps
everything is either a small dictionary or a pass that guessed. Concepts with
no defensible code are a normal result, and reporting them is what lets the
clinical SME see where the DAK is asserting a local meaning.

## Why this has its own lane

The authoring process gives the terminologist a lane of their own because a
wrong binding is invisible downstream: a data element bound to a
plausible-but-wrong code compiles, validates, publishes, and is wrong in every
derived artefact. The person who chooses codes is not the person under
pressure to finish the dictionary.

The `terminologist` role carries this skill and `clinical-sme` does not: they
are different judgements. A clinician rules on whether the *concept* is right;
the terminologist rules on whether the *code* denotes it.

## Light or deep: naming a terminology, or holding its content

[`ingestion-depth`](../../../../cat-harness/library/skills/library-core/ingestion-depth.md)
applied to terminology:

| depth | what the graph holds | how a code is answered |
|---|---|---|
| **light** | the terminology server's address, or a code system's canonical URL, version, publisher and licence | it is not; the reader is told where to ask |
| **deep, by reference** | value sets and bindings by canonical URL and version | the server resolves it when asked (`$validate-code`, `$lookup`, `$expand`) |
| **deep, imported** | the codes themselves | offline, from the stored copy |

Two imports exist here. They answer different questions, so name the one used:

- **The IG Publisher's terminology cache** (`input-cache/txcache/`, with
  `output-ast/expansions.json`), read into an index by the Tool
  `terminology-index`. It holds what the build **asked for**, not the code
  system. A code missing from it was not looked up; that is no evidence that the
  code does not exist.
- **A published IG's own code systems at a pinned version**, written by the
  Tool `pin-ig-terminology`. A code missing from it is a checked miss for that
  IG at that version.

Refer when the current answer is wanted, or when the code system's licence does
not permit a copy (check SNOMED CT and LOINC before publishing one). Import
when a page or a check must answer offline, or must give the same answer next
year. Record which server and version an imported expansion came from, and
refresh it with the build that made it.

## Do not invent a code

If no code in the target standard denotes the concept, the answer is
`unmappedConcepts`, not the nearest neighbour. A "close enough" binding
changes what the data element means, and cannot be recovered once downstream
systems have consumed it.

## Tooling

The extractors and generators that read a source dictionary and write
vocabularies and schemas belong to the layer whose model they read; its own
tooling skill says how to load them. An absent toolchain degrades this skill
to `skip`, never to a clean run.

Validation of the resulting artefacts is `fhir-validation`, not this skill.
