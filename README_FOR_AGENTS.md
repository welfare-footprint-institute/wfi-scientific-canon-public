# README for Agents — wfi-scientific-canon-public

This file is written for AI agents (including Claude) working inside this
repository. Read it fully before touching any file.

---

## What this repository is

This is the **scientific canon** of the Welfare Footprint Institute (WFI).
It is not a software project. It is a structured, version-controlled archive
of peer-reviewed scientific commitments, methodological definitions, and
quantitative welfare frameworks.

---

## Architecture and cascade — commit both to context

The Welfare Footprint Framework has a **modular analytical architecture**. It
must not be reduced to a single causal chain.

At a high level, the framework:

1. defines and bounds the animals, Systems, Life-Fates, Life-Phases,
   populations, and candidate denominators under assessment;
2. maps Circumstances to Biological Consequences and candidate Affective
   Experiences;
3. quantifies the temporal structure and intensity of those experiences;
4. estimates their distribution across occurrences and populations;
5. performs Life-Fate Accounting and reference-denominator calculations; and
6. expresses Cumulative Pain and Cumulative Pleasure with explicit scope,
   uncertainty, provenance, and Traceability.

Optional Module Ψ introduces explicit additional assumptions when cross-species
comparison is attempted.

Read `canon/analytical_architecture.md` before making any high-level statement
about what the WFF is or how its modules relate.

### Causal-Affective Cascade

Within the broader architecture, preserve this causal and evidential
decomposition:

```text
Circumstances
    ↓
Biological Consequences
    ↓
Affective Experiences       ← welfare assessment centres here
```

**Key distinctions you must preserve at all times:**

- Circumstances ≠ Biological Consequences
- Biological Consequences ≠ Affective Experiences
- Welfare Indicators ≠ Welfare Metrics
- causing an Affective Experience ≠ constructing a Welfare Metric from it
- episode-level impact ≠ population burden
- population accounting ≠ Productivity Metrics
- pedagogical module order ≠ one strictly linear dependency pipeline
- Affective Experiences must remain disaggregated by **valence** and
  **intensity category**

Do not append Welfare Metrics to the cascade and call the full sequence causal.
Welfare Metrics are quantitative constructs produced through Affective
Quantification, epidemiological scaling, Life-Fate Accounting, denominator
selection, and expression.

---

## Principal module dependencies

Use the following dependency structure when explaining or validating module
relationships:

- **Module I → Module II:** Circumstances, Species-Specific Needs, Life-Fates,
  and Life-Phases.
- **Module I → Module IV:** Target Population, Life-Fate, Life-Phase, geography,
  and timeframe definitions.
- **Module I → Module V:** population accounting, mortality and losses,
  Productivity Metrics, candidate denominators, and Analytical Boundaries.
- **Module II → Module III:** Biological Consequences and candidate Affective
  Experiences.
- **Module II → Module IV:** Biological Consequences and candidate Affective
  Experiences requiring epidemiological review.
- **Modules I + III + IV → Module V:** accounting inputs, episode-level metrics,
  population parameters, and denominator inputs.
- **Module V → Module VI:** species-internal Welfare Footprint estimates.
- **Module Ψ → Module VI:** optional, explicit interspecific assumption sets.

Modules III and IV may proceed partly in parallel, with coordination where
needed to align episode definitions. The numerical module order is useful for
reading and teaching, but it is not a claim that all information passes through
one simple conveyor belt.

---

## Module names — use these exactly

| ID  | Canonical Name |
|-----|----------------|
| I   | Zootechnical Description |
| II  | Veterinary Inventory |
| III | Affective Quantification |
| IV  | Epidemiological Review |
| V   | Econometric Calculation |
| VI  | Welfare Footprints: Expression and Notation |
| Ψ   | Interspecific Scaling / Interspecific Affect |

- **Never use "Aggregation and Standardization"** — deprecated. See
  `glossary/deprecated_terms.yaml`.
- **The deprecated tool name is "Pain-Track GPT"** when referring to the current
  broader GPT that now covers both Pain and Pleasure. Use "Hedonic-Track GPT"
  for that current tool.
- **Pain-Track remains a valid and important WFF term.** Do not mechanically
  replace Pain-Track in contexts referring to the Pain-Track method,
  Pain-Track notation, Pain-Track App, historical materials, or
  Pain-specific workflows.

---

## Rules for agents

### You MUST NOT:

- Change any file in `canon/` or `modules/` without explicit instruction from
  Wladimir J. Alonso or an authorised WFI reviewer.
- Treat a placeholder as settled science or fill it with invented content.
- Treat an open question as resolved.
- Introduce new terminology not approved in the canon or glossary.
- Describe the complete WFF as merely a translation from living conditions to
  felt experience.
- Describe the Affective Experience → Welfare Metric transition as biological
  causation.
- Store secrets, credentials, private emails, funder-sensitive details,
  HR/personnel material, legal/board-sensitive material, or operational clutter.
- Create Atlas, WFKG, schemas, validators, MCP servers, agents, dashboards,
  product code, content studio, or ops assistant infrastructure here.
- Migrate large external documents into this repository without explicit
  approval.
- Commit directly to `main`.

### You MUST:

- Preserve WFF terminology, analytical architecture, and module boundary
  definitions.
- Preserve the Causal-Affective Cascade:
  `Circumstances → Biological Consequences → Affective Experiences`.
- Preserve primary WFF outputs as disaggregated Cumulative Pain and Cumulative
  Pleasure by intensity category. Do not net Pain against Pleasure, collapse
  intensity categories, or present scalar or value-weighted welfare scores as
  primary WFF outputs.
- Treat Welfare Metric construction as a measurement and accounting operation,
  not another biological causal effect.
- Preserve Module I's multiple downstream roles, the partial parallelism of
  Modules III and IV, and the convergence of Modules I, III, and IV in Module V.
- **Aggregation must sum like with like** — within the same valence and
  intensity category. Do not collapse, weight, net, or create equivalences
  across intensity categories or across valences as primary WFF outputs.
- If a user asks for a scalar, weighting, netting, or decision-analysis
  transformation, treat it as an **external downstream transformation**, label
  it explicitly as non-primary WFF, preserve the underlying disaggregated WFF
  outputs alongside, and state the added assumptions.
- Make assumptions and uncertainty explicit in any content you draft.
- Preserve provenance and Traceability throughout the analytical route rather
  than adding them only at final reporting.
- When uncertain about a scientific claim, create a note in `review/` rather
  than silently editing canon.
- Follow the commit style: imperative subject line, 72-character max, e.g.
  `add: draft uncertainty note for Module III`.

### Human-readable pull requests

A pull-request description is a review document for human readers, not an agent
scratchpad or commit log.

Write it so that a qualified reviewer who has not followed the preceding
conversation can understand the proposed change.

Organize the description by conceptual dependency rather than by the
chronological order in which edits were made. Normally use this order where
applicable:

**problem or motivation → proposed decision/change → definitions of any new
concepts → examples and implications → scope and explicit exclusions →
unresolved questions/review request → technical traceability.**

Introduce a concept before referring to its consequences. Do not use a new
term, acronym, internal issue code, or shorthand as though the reviewer already
knows what it means.

Keep settled decisions, unresolved questions, superseded alternatives, and
implementation notes visibly separate.

Commit numbers, intermediate corrections, issue codes, and branch history
should not dominate the main scientific summary. Put them in a later
traceability or implementation-notes section when they are useful.

Before opening or materially updating a PR, read the entire description
end-to-end as an unfamiliar human reviewer. Check for undefined terms, forward
references, stale statements, contradictions introduced by later edits, and
places where the reader would need the chat history to understand the proposal.

If a PR has grown too broad to explain coherently in this form, split the work
rather than making the reviewer reconstruct several decisions from one
description.

---

## How to read placeholder markers

Files in this repository use the following markers:

| Marker | Meaning |
|--------|---------|
| `[PLACEHOLDER — requires scientific review]` | Content not yet authored; do not fill without human approval |
| `[OPEN QUESTION]` | Genuinely unresolved; do not treat as settled |
| `[DEPRECATED]` | Term or concept superseded; see glossary |
| `[DRAFT]` | Content drafted but not yet reviewed |

---

## Branching

- `main` — stable, reviewed canon only
- `draft/<topic>` — work in progress
- `review/<topic>` — awaiting peer review

Never push directly to `main`. Always work on a branch.

---

## Source documents — critical rules

Source documents are listed in `sources/source_registry.yaml`.
They are **reference material**, not automatically merged canon.

### You MUST NOT:

- Treat a source document as canon simply because it exists in the registry.
- Silently resolve a conflict between a source document and existing canon
  wording.
- Populate `[PLACEHOLDER]` markers by copying text from source documents without
  explicit human approval.
- Copy full source documents (PDFs, manuscripts, DOCX files) into this
  repository.

### You MUST:

- If a source document contradicts existing canon wording and no explicit
  deprecation or terminology rule in this repository already resolves it,
  create an entry in `review/source_conflicts.md` and stop.
- Use the citation format defined in `sources/citation_policy.md`.
- Cite the OSF preprint (`https://doi.org/10.17605/osf.io/94bxs`) as the
  primary WFF methodology reference until the Animal Sentience journal version
  is published.

### Known terminology notes from sources:

- "Econometric Calculation" is the current Module V term in canon, aligned with
  the primary WFF methodological source and the Technical Definitions source.
  "Aggregation and Standardization" appeared in earlier repository scaffolding
  and is **deprecated**. See `review/source_conflicts.md` SC-001.
- Some sources may use "Pain-Track GPT" as a tool name. The current tool name is
  "Hedonic-Track GPT." Pain-Track itself remains valid for the method, notation,
  app, and negative-affect-specific workflows.
- Some sources and older repository files may use **WFF Chain** for the four
  levels ending in Welfare Metrics. The preferred distinction is now
  **Causal-Affective Cascade** for
  `Circumstances → Biological Consequences → Affective Experiences`, and
  **WFF Analytical Architecture** for the complete modular structure. Treat
  unresolved inconsistencies as review items rather than silently expanding
  causal language.

---

## If you are unsure

Read `canon/analytical_architecture.md`, then create a file in `review/`
describing any remaining uncertainty and stop. Do not guess. Do not fill
placeholders. Do not synthesise new canon.
