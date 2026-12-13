# Canon Map — Reading Path Through the WFI Scientific Canon

This is a **navigation document** for humans and AI tools. It gives an explicit
reading path through the WFI scientific canon. It does not define methodology
and makes no new scientific claims; the canonical content lives in the files it
points to. Where a status marker (draft, provisional, deprecated, open question)
applies, defer to the referenced file.

See also `AI_USE.md` for responsible-use rules and `README_FOR_AGENTS.md` for the
agent-facing summary.

---

## Start here

If you are new to the canon, read in this order:

1. [`README.md`](README.md) — what the repository is, its scope, and the WFF
   Analytical Architecture at a glance.
2. [`canon/analytical_architecture.md`](canon/analytical_architecture.md) — the
   distinction between the complete modular architecture and the embedded
   Causal-Affective Cascade.
3. [`AI_USE.md`](AI_USE.md) — responsible-use rules for AI systems.
4. [`canon/terminology.md`](canon/terminology.md) — the core human-readable
   terminology canon.
5. This map — to locate module-specific and topic-specific files.

---

## Canonical reading order

1. [`canon/principles.md`](canon/principles.md) — foundational principles.
2. [`canon/analytical_architecture.md`](canon/analytical_architecture.md) —
   module relationships, analytical functions, and the Causal-Affective
   Cascade.
3. [`canon/terminology.md`](canon/terminology.md) — core terms, grouped by
   conceptual role and module.
4. [`canon/intensity_categories_pain.md`](canon/intensity_categories_pain.md) and
   [`canon/intensity_categories_pleasure.md`](canon/intensity_categories_pleasure.md)
   — operational definitions of the intensity categories.
5. [`canon/evidence_standards.md`](canon/evidence_standards.md) and
   [`canon/uncertainty_principles.md`](canon/uncertainty_principles.md) — how
   evidence and uncertainty are handled.
6. [`canon/scientific_lane.md`](canon/scientific_lane.md) and
   [`canon/visualization_conventions.md`](canon/visualization_conventions.md) —
   scope of scientific claims and presentation conventions.
7. The module files (below), in numerical reading order I → VI, with Ψ as an
   optional module. This is a pedagogical reading order, not a claim that all
   information flows through one strictly linear pipeline.
8. [`glossary/wff_terms.yaml`](glossary/wff_terms.yaml) — machine-readable term
   definitions.
9. [`sources/`](sources/) — source registry and citation policy.
10. [`review/`](review/) — open questions, unresolved issues, resolved decisions,
    source conflicts, and architecture-review notes.

---

## Architecture at a glance

### Causal-Affective Cascade

```text
Circumstances → Biological Consequences → Affective Experiences
```

This cascade is a central causal and evidential decomposition within the WFF.
It is not the complete framework.

The transition from Affective Experiences to Welfare Metrics is an Affective
Quantification and accounting transformation, not another biological causal
effect.

### Principal module dependencies

```text
                                   ┌──────── Module III ────────┐
Module I ───────→ Module II ───────┤                            │
   │                               └──────── Module IV ────────┤
   │                                          ↑                ↓
   ├──── scope, populations, Life-Fates ──────┘             Module V
   └──── productivity and denominator inputs ────────────────┘
                                                              ↓
                                                          Module VI

Species and comparative evidence ─────→ Module Ψ ─────────→ Module VI
                                         optional
```

The arrows show principal information dependencies. They do not replace the
more precise module specifications, and they do not constitute an exhaustive
dynamical model of animal biology.

---

## Module-specific reading map

Each module is specified in its module file and elaborated in the corresponding
section of `canon/terminology.md`.

### Module I — Zootechnical Description
- [`modules/i_zootechnical_description.md`](modules/i_zootechnical_description.md)
- `canon/terminology.md` §3 (Module I terms)
- Defines the object of assessment and provides inputs to Modules II, IV, and V.

### Module II — Veterinary Inventory
- [`modules/ii_veterinary_inventory.md`](modules/ii_veterinary_inventory.md)
- `canon/terminology.md` §4 (Module II terms)
- Develops the Causal-Affective Cascade and provides candidate Affective
  Experiences to Modules III and IV.

### Module III — Affective Quantification
- [`modules/iii_affective_quantification.md`](modules/iii_affective_quantification.md)
- `canon/terminology.md` §5 (Module III terms)
- `canon/intensity_categories_pain.md` and
  `canon/intensity_categories_pleasure.md` (intensity-category definitions)
- Produces episode-level Cumulative Pain and Cumulative Pleasure,
  disaggregated by intensity category.

### Module IV — Epidemiological Review
- [`modules/iv_epidemiological_review.md`](modules/iv_epidemiological_review.md)
- `canon/terminology.md` §6 (Module IV terms)
- Estimates population distribution, Prevalence, Occurrence, Affective Episode
  Rate, denominators, representativeness, and uncertainty. It can proceed partly
  in parallel with Module III.

### Module V — Econometric Calculation
- [`modules/v_econometric_calculation.md`](modules/v_econometric_calculation.md)
- `canon/terminology.md` §7 (Module V terms)
- Integrates inputs from Modules I, III, and IV through Life-Fate Accounting,
  like-with-like aggregation, uncertainty propagation, and reference-denominator
  calculation.
- Note: "Aggregation and Standardization" is the **deprecated** name for this
  module. See `glossary/deprecated_terms.yaml`.

### Module VI — Welfare Footprints: Expression and Notation
- [`modules/vi_expression_notation.md`](modules/vi_expression_notation.md)
- `canon/terminology.md` §8 (Module VI terms)
- Governs Scope Qualifiers, Analytical Boundaries, expression, uncertainty,
  assumptions, comparability conditions, and Traceability. It does not create a
  new primary welfare estimate.

### Module Ψ — Interspecific Scaling / Interspecific Affect
- [`modules/psi_interspecific_scaling.md`](modules/psi_interspecific_scaling.md)
- `canon/terminology.md` §9 (Module Ψ terms)
- This is an **optional** module and parts of it are marked provisional; defer to
  the status markers in the referenced files.
- It takes species and comparative evidence as inputs and supplies explicit
  scenario assumptions to Module VI when interspecific comparison is attempted.

---

## Pain and pleasure intensity categories

The intensity categories are valence-specific and must not be treated as
opposite points on a single common scale.

- Pain: [`canon/intensity_categories_pain.md`](canon/intensity_categories_pain.md)
- Pleasure: [`canon/intensity_categories_pleasure.md`](canon/intensity_categories_pleasure.md)
- Surrounding terminology (Pain, Pleasure, Affective State, Pain-Track,
  Pleasure-Track, Cumulative Pain, Cumulative Pleasure):
  `canon/terminology.md` §5.

Cumulative Pain and Cumulative Pleasure are the primary WFF outputs and remain
disaggregated by valence and intensity category. For how AI systems must handle
this, see `AI_USE.md`.

---

## Terminology and deprecated terms

- Human-readable terminology: [`canon/terminology.md`](canon/terminology.md)
- Analytical architecture: [`canon/analytical_architecture.md`](canon/analytical_architecture.md)
- Machine-readable terms: [`glossary/wff_terms.yaml`](glossary/wff_terms.yaml)
- Deprecated terms and their replacements:
  [`glossary/deprecated_terms.yaml`](glossary/deprecated_terms.yaml)
- Change history of terms:
  [`glossary/term_change_log.md`](glossary/term_change_log.md)
- Worked terminology examples:
  [`examples/terminology_examples.md`](examples/terminology_examples.md)

Use **Causal-Affective Cascade** for
`Circumstances → Biological Consequences → Affective Experiences`. Do not use
**WFF Chain** or **WFF causal chain** as an unqualified name for the complete
framework.

---

## Sources, citations, and source conflicts

- Source registry: [`sources/source_registry.yaml`](sources/source_registry.yaml)
- Citation policy and primary citation:
  [`sources/citation_policy.md`](sources/citation_policy.md)
- Recorded source/canon conflicts:
  [`review/source_conflicts.md`](review/source_conflicts.md)

Registered sources are evidence inputs, not automatically canon. A source/canon
conflict must be recorded in `review/source_conflicts.md` and routed to human
review, not silently resolved.

---

## What to read when terms or relationships appear to conflict

When files or interpretations appear to disagree, consult these in order and
stop at the first that resolves the question:

1. [`canon/principles.md`](canon/principles.md)
2. [`canon/analytical_architecture.md`](canon/analytical_architecture.md)
3. [`canon/terminology.md`](canon/terminology.md)
4. [`glossary/wff_terms.yaml`](glossary/wff_terms.yaml)
5. [`review/resolved_methodological_decisions.md`](review/resolved_methodological_decisions.md)
6. The relevant module file's role descriptions (the `modules/` file for the
   module in question)
7. [`sources/source_registry.yaml`](sources/source_registry.yaml)

Module role descriptions are module-specific and are not independent glossaries.
If a module file appears to conflict with canon, flag the discrepancy for human
review rather than silently resolving it.
