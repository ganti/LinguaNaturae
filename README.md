# Lingua Naturæ

**A common language for describing life.**

For centuries, naturalists have observed, measured, compared and written down what they saw. Their work describes the flora, fauna and funga of the world. Yet this knowledge is scattered across thousands of works, each in its own words and its own order. It can be read, but it cannot be combined, queried or easily built upon.

Lingua Naturae is an open schema for describing organisms. It turns descriptions into structured, machine-readable statements. Recognised institutions maintain it, specialists extend it, and it grows with our understanding of nature, like a mycelium.

Fungi are the first domain and serve as the example throughout.

## Why

Science increasingly depends on data that machines can read: to compare taxa, to build identification tools, to analyse at scale. Descriptive knowledge has not caught up. It is still written as prose, and every project that wants to structure it starts again from scratch, with its own terms and its own hierarchy.

Lingua Naturae offers a shared structure instead of yet another private one. It is open, maintained by the people who know each group of organisms best, and designed to change without breaking the data built on it.

## How a description is structured

A description is a tree. A taxon has groups of characters, the groups contain structures, and the structures have properties.

Every node has a persistent identifier (URN), so that tools, datasets and publications refer to exactly the same element.

```mermaid
flowchart TB
    F["Mushroom species"] --> MA["Macroscopic features"]
    F --> MI["Microscopic features"]
    MA --> CAP["Cap"]
    CAP --> C1["colour"]
    CAP --> C2["diameter"]
    MI --> SP["Spores"]
    SP --> P1["shape"]
    SP --> P2["size"]
```

*A simplified hierarchy for a mushroom species. Structures are capitalised, properties are in lower case.*

### Statements

A statement assigns a value to one property of one structure of one taxon. A value can be a single term, a set of alternatives (`OR`) or a range (`BETWEEN`), with its unit where one applies.

Take the sentence «The cap of *Amanita muscaria* is red to orange, with a diameter of 10–20 cm when mature». It becomes two statements:

```mermaid
flowchart TB
    T["Amanita muscaria"] --> CAP["Cap"]
    CAP --> C["colour"]
    C --> O["OR"]
    O --> O1["red"]
    O --> O2["orange"]
    CAP --> D["diameter"]
    D --> U["unit = cm"]
    D --> B["BETWEEN"]
    B --> B1["min = 10"]
    B --> B2["max = 20"]
    D --> Q["when: mature"]
```

## Built to connect

- **Persistent identifiers.** Every node, term and record has a URN. Taxa are referenced by the identifiers of nomenclatural databases, for fungi for example Index Fungorum. The scientific name is only a label, because names change.
- **Controlled vocabularies.** Colours, developmental stages and units are terms from shared vocabularies, not free text, so a term means the same in every dataset.
- **Mappings.** Where an equivalent exists in another vocabulary, nodes and terms are mapped to it.
- **Queries across sources.** Because every statement hangs on a defined node, a single query such as «all taxa with a red cap, a ring and spores longer than 10 µm» runs across all datasets at once.
- **Stable over time.** Every record states the schema version it follows, and identifiers are never withdrawn. Data recorded today remain readable after the schema has changed.

## Authorities and forks

For each group of organisms, an **authority** maintains the reference schema: a scientific institution or society that the field recognises for that group. The authority publishes the schema and the taxon records.

Anyone can build on it. A working group can reuse the authority's building blocks, add what is missing and run its own version, locally or on its own infrastructure. If the authority accepts the addition, it becomes part of the next reference version.

```mermaid
flowchart TB
    A1["Authority schema v1"] -- defines --> R1["Records v1"]
    A1 -. fork .-> W["Working group adds a new part"]
    W -- proposes --> M{"Authority reviews"}
    M -- accepted --> A2["Authority schema v2"]
    R1 -- migration --> R2["Records v2"]
    A2 -- defines --> R2
    W -- contributed records --> R2
```

A fork does not copy the tree. It points to the authority's nodes by their identifiers and contains only what it adds.

```mermaid
flowchart TB
    subgraph AUTH["Authority schema"]
        S["Mushroom species"] --> MA["Macroscopic features"]
        S --> MI["Microscopic features"]
    end
    subgraph FORK["Fork: only the new block"]
        T["Toxicity"] --> T1["toxins"]
        T --> T2["symptoms"]
    end
    T -. "attached to" .-> S
```

Everything else is inherited and follows the authority's releases. A fork is independent and may live as long as it is needed. Extensions the authority does not adopt remain valid; they are simply maintained by their own authors.

## A schema that can change

Knowledge moves. New characters are studied, terms are refined, a structure turns out to need finer division. A schema that cannot change becomes obsolete; one that changes without control breaks the data built on it. Lingua Naturae is therefore versioned the way software is.

```mermaid
flowchart TB
    P["Proposal<br/>(authority or a fork)"] --> RV["Review<br/>by the authority"]
    RV --> REL["Release<br/>new version + migration"]
    REL --> MIG["Migration<br/>all records converted"]
    MIG --> CHK["Check<br/>unclear cases flagged"]
```

1. **Proposal.** A change is proposed, usually from a fork where it has already been tested on real data.
2. **Review.** The authority decides whether it becomes part of the reference schema.
3. **Release.** The version number tells what kind of change it is: additions are backward-compatible, restructurings are marked as breaking.
4. **Migration.** Every restructuring ships with the code that converts existing records. The authority, every fork and every local copy run the same migration. No record is rewritten by hand.
5. **Check.** A record that cannot be converted unambiguously is flagged for an expert, never assigned by guess.

### An example

Version 1 records colour directly on the cap. Version 2 divides the cap into surface and flesh, because the two often differ in colour.

```mermaid
flowchart TB
    subgraph V1["Version 1"]
        C1["Cap"] --> K1["colour"]
    end
    subgraph V2["Version 2"]
        C2["Cap"] --> S2["Surface"] --> K2["colour"]
        C2 --> F2["Flesh"] --> K3["colour"]
    end
    K1 -- "migrated automatically" --> K2
```

Here the mapping is clear. In descriptive practice, cap colour means the colour of the cap surface, so every existing statement moves there automatically. The old identifier `…:cap:colour` stays valid and resolves to `…:cap:surface:colour`, so links from other datasets and publications keep working.

Not every change is this clear. If a single size measurement were split into length and width, a statement like «size 10 µm» could not be placed. It is flagged, not guessed.

### Principles

- **Additions never break anything.** A new optional property leaves existing records untouched.
- **Nothing is deleted.** A superseded node is marked deprecated and points to its replacement.
- **Every record knows its version.** The structure it follows is always explicit.
- **Forks keep up.** A fork can adopt a new release at any time, and the same migration converts its records.

## Where the structure comes from

A hierarchy designed from first principles will miss things. Lingua Naturae derives it from what is already known. Existing descriptions are broken down into single statements, and each statement is sorted by the structure and property it describes. Across many descriptions, the characters and their hierarchy emerge. The authority then reviews this draft with its own expertise and resolves what does not fit.

The method is being developed on fungi and will be published, so that botanists, zoologists and anyone else who needs structured descriptions can follow the same path.

## Roadmap

1. **Tools.** Identifiers, validation, forks, releases and migration.
2. **Fungi.** A reference schema for macrofungi, built from current knowledge.
3. **Method.** Published, so other fields can repeat it.
4. **Extensions.** The first working groups build on the reference schema.
5. **A second domain.** Another group of organisms, to show that the approach is general.

## Status and contributing

Lingua Naturae is at the concept stage. The schema and the first tools will follow in this repository.

Comments, criticism and expressions of interest, especially from institutions and specialists, are very welcome. Please open an issue.
