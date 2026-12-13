# WFI Scientific Canon

**Organization:** Welfare Footprint Institute
**Repository:** `welfare-footprint-institute/wfi-scientific-canon-public`
**Status:** Curated public mirror of the WFI scientific canon

> **Curated public mirror.** This repository is a curated public mirror of the Welfare Footprint Institute scientific canon, maintained separately from the WFI internal working repository. Some files are marked as draft, provisional, deprecated, or open questions. These markers are part of the canon-governance process and should not be interpreted as settled methodology. The current primary methodological citation is the OSF preprint listed in `sources/citation_policy.md`.

---

## Purpose

This repository is a curated public mirror of the version-controlled scientific
canon of the Welfare Footprint Institute (WFI). It holds the authoritative or review-tracked definitions, methodological
commitments, module specifications, and terminology that underpin all WFI
quantitative welfare work. Some entries remain draft, provisional, or pending
scientific review.

It is a **reference archive**, not a software product. Changes to canonical
content require explicit human scientific review.

---

## Scope and relationship to other WFI repositories

This repository is intended to hold the **public WFF scientific canon**:
methodology, terminology, module specifications, evidence standards, and the
source registry.

- This is **not** the Welfare Footprint Atlas implementation repository.
- Downstream WFI tools — Atlas, Processograms, Hedonic-Track GPT, AffectMap GPT,
  Zootechnical Mapper GPT, Interspecific Affect GPT, and others — may **cite or
  consume** the canon, but they are developed in separate repositories.
- Schemas, validators, MCP servers, dashboards, product code, content studio,
  ops infrastructure, and internal strategy material do **not** belong here.

This public mirror is maintained separately from the WFI internal working
repository, which has its own development history and scientific review
workflow. This mirror may lag behind internal development and should be treated
as the current public teaching and reference snapshot of the canon.

**Curated export (December 2026).** This repository was last updated in
December 2026 as a curated public export of the internal canon. It is not an
exact copy of any single internal version: selected items still under
scientific review are not yet included, and internal working files are
omitted.

---

## WFF Analytical Architecture

The Welfare Footprint Framework is a modular quantitative framework. It defines
whose lives and which processes are being assessed; maps the Biological
Consequences and Affective Experiences involved; quantifies those experiences;
estimates how they are distributed across animals, occurrences, populations,
and Life-Fates; accounts for them relative to explicit reference denominators;
and expresses Cumulative Pain and Cumulative Pleasure with transparent scope,
uncertainty, assumptions, provenance, and Traceability.

The six core modules are presented in a logical numerical order, but their
information dependencies are branching and convergent rather than a single
linear conveyor belt. Module I supplies system, population, Life-Fate,
Life-Phase, boundary, and denominator information to multiple later modules;
Modules III and IV may proceed partly in parallel; and Modules I, III, and IV
converge in Module V. Optional Module Ψ supplies explicit interspecific
assumption sets for expression in Module VI.

See [`canon/analytical_architecture.md`](canon/analytical_architecture.md) for
the complete architecture clarification.

### Causal-Affective Cascade

Within the broader architecture, the WFF preserves this indispensable causal
and evidential decomposition:

```text
Circumstances
    ↓
Biological Consequences
    ↓
Affective Experiences
```

These three levels are **distinct and must not be conflated**. Welfare
assessment centres on **Affective Experiences**.

The transition from an Affective Experience to a Welfare Metric is not another
biological causal effect. It is an Affective Quantification and accounting
operation that uses temporal segmentation, duration ranges, probability
distributions across intensity categories, epidemiological parameters,
Life-Fate Accounting, and explicit denominators to construct disaggregated
Cumulative Pain and Cumulative Pleasure estimates.

Do not use the Causal-Affective Cascade as a synonym for the complete WFF
Analytical Architecture.

---

## Repository Structure

```text
wfi-scientific-canon-public/
├── canon/          Core principles, architecture, terminology, intensity scales, evidence standards
├── modules/        WFF module specifications (I–VI + Ψ)
├── sources/        Source registry and citation policy
├── glossary/       Term definitions, deprecated terms, change log
├── examples/       Failure modes, boundary examples, terminology examples
├── visualization/  Machine-readable canonical intensity color palette
└── review/         Open questions, unresolved issues, source conflicts, external review notes
```

---

## WFF Modules

| Module | Name |
|--------|------|
| I      | Zootechnical Description |
| II     | Veterinary Inventory |
| III    | Affective Quantification |
| IV     | Epidemiological Review |
| V      | Econometric Calculation |
| VI     | Welfare Footprints: Expression and Notation |
| Ψ      | Interspecific Scaling / Interspecific Affect |

> Module V was provisionally named "Aggregation and Standardization" in early
> repository scaffolding. That term is **deprecated**. The current term,
> "Econometric Calculation," aligns with the primary WFF methodological source
> and the Technical Definitions source. See `glossary/deprecated_terms.yaml`.

---

## Primary citation

> Alonso, W. J., & Schuck-Paim, C. (2025). *Welfare Footprint Framework:
> Methodological Foundations and Quantitative Assessment Guidelines.*
> Center for Welfare Metrics (São Paulo).
> https://doi.org/10.17605/osf.io/94bxs
>
> *(Under review at Animal Sentience. Cite the OSF preprint until the
> journal version is published. See `sources/citation_policy.md`.)*

---

## Contributing

- All changes to `canon/` and `modules/` require explicit human approval.
- Use `draft/<topic>` branches for work in progress.
- Use `review/<topic>` branches for content under peer review.
- Do not treat placeholders or open questions as settled canon.
- If uncertain, open a review note in `review/` rather than editing canon directly.
- Source documents do not automatically become canon — all canon updates
  require reviewed PRs. See `sources/citation_policy.md`.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution scope and review
requirements, [`LICENSE.md`](LICENSE.md) for licensing (CC BY 4.0 for the
textual canon), and [`CITATION.cff`](CITATION.cff) for how to cite this work.

---

## What WFI Does and Does Not Do

WFI provides:
- Evidence summaries tied to scientific sources
- Transparent, quantitative welfare metrics
- Structured comparisons across species and conditions
- Explicit assumptions and uncertainty estimates

WFI does **not** issue institutional moral verdicts.

---

## Maintainers

- Wladimir J. Alonso
- Cynthia Schuck-Paim
- Additional maintainers to be added through CODEOWNERS
