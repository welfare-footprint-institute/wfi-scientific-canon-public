# Responsible AI Use of the WFI Scientific Canon

This document is a model-agnostic guide for any AI system — assistant, agent,
retrieval pipeline, or downstream tool — that reads, cites, or reasons over the
Welfare Footprint Institute (WFI) scientific canon. It applies regardless of
vendor or model. It does not replace the repository's governance rules; it
summarises how AI systems should use the canon responsibly.

---

## What this repository is

This repository is the version-controlled **scientific canon** of the Welfare
Footprint Institute: the authoritative or review-tracked definitions,
methodological commitments, module specifications, intensity categories,
terminology, and source registry that underpin all WFI quantitative welfare
work.

It is a **reference archive**, not a software product and not a dataset of
finished verdicts. Some entries are draft, provisional, deprecated, or marked as
open questions. Those markers are part of the canon-governance process and must
be respected, not treated as settled methodology.

---

## What AI systems should use it for

- Retrieving and quoting WFF definitions, terminology, and module roles
  **as written**, with citation back to the relevant file.
- Explaining the WFF Analytical Architecture, the Causal-Affective Cascade, and
  the relationships between modules.
- Helping users navigate the canon (see `CANON_MAP.md`).
- Distinguishing reviewed canon from draft, provisional, deprecated, or
  open-question content, and surfacing those status markers to users.
- Pointing to the primary methodological citation and the source registry rather
  than improvising bibliographic detail.

---

## What AI systems must not do

- **Do not** present draft, provisional, deprecated, or open-question content as
  settled methodology.
- **Do not** introduce new terminology, definitions, schemas, or methodological
  assumptions.
- **Do not** alter or paraphrase scientific definitions, intensity categories,
  or module relationships in ways that change their meaning.
- **Do not** describe the complete WFF as merely a method for translating living
  conditions into felt experiences.
- **Do not** call the transition from Affective Experiences to Welfare Metrics a
  biological causal effect.
- **Do not** imply institutional moral verdicts on behalf of WFI. WFI provides
  quantitative welfare metrics and explicit assumptions; it does not issue moral
  rulings.
- **Do not** copy full source documents (PDFs, manuscripts, DOCX, or full source
  texts) into the canon. Use registry metadata, citations, and concise compliant
  summaries instead.

---

## The WFF Analytical Architecture

The WFF is a modular quantitative framework. A complete high-level explanation
must preserve the following functions:

1. **Define and bound** the Species, Systems, Life-Fates, Life-Phases,
   populations, Analytical Boundaries, and candidate reference denominators.
2. **Map causal-affective pathways** from Circumstances to Biological
   Consequences and candidate Affective Experiences.
3. **Characterize and quantify episodes** through temporal segmentation,
   duration ranges, and probability distributions across intensity categories.
4. **Scale and account** through Prevalence, Occurrence, Affective Episode Rate,
   population denominators, Life-Fate Accounting, and explicit reference
   denominators.
5. **Express, qualify, and trace** Cumulative Pain and Cumulative Pleasure with
   Scope Qualifiers, assumptions, uncertainty, provenance, and Traceability.
6. **Compare across species, when required**, through explicit, provisional
   Module Ψ assumptions expressed in Module VI.

The six core modules have a useful numerical and pedagogical order, but their
information dependencies are branching and convergent. Module I supplies inputs
to several later modules; Modules III and IV can proceed partly in parallel; and
Modules I, III, and IV converge in Module V.

See `canon/analytical_architecture.md` before giving a high-level description of
the framework.

---

## The Causal-Affective Cascade

Within the broader architecture, the WFF preserves this causal and evidential
decomposition:

```text
Circumstances
    ↓
Biological Consequences
    ↓
Affective Experiences       ← welfare assessment centres here
```

These three levels are distinct and must never be conflated, reordered, or
collapsed.

**Affective Experiences are the centre of welfare assessment.** Circumstances
and Biological Consequences matter because they support inference about felt
Affective Experiences.

The Causal-Affective Cascade is not a complete representation of the WFF. Do not
append Welfare Metrics to it and call the whole sequence causal.

---

## Affective Quantification is a measurement transformation

Welfare Metrics are quantitative constructs applied to inferred Affective
Experiences. For each temporal segment, the estimated duration is combined with
the probability assigned to each intensity category. These products are summed
within each category to produce episode-level Cumulative Pain or Cumulative
Pleasure.

This operation does **not** assign numerical weights to the intensity categories.
It is performed separately for every category, preserving the disaggregated
vector.

Episode-level estimates are then paired with Module IV population parameters
and Module I accounting inputs in Module V. AI systems must keep the following
distinctions explicit:

- intensity probability in Module III ≠ Prevalence in Module IV;
- episode-level impact ≠ population burden;
- population accounting ≠ Productivity Metrics;
- Welfare Metric construction ≠ biological causation; and
- pedagogical module order ≠ one strictly linear dependency pipeline.

---

## Welfare indicators vs. welfare metrics

These are distinct and must not be equated:

- A **Welfare Indicator** is a discernible trait, signal, or condition that is
  correlated with an individual's Affective Experience. Indicators are
  *evidence* used to inform inferences about welfare.
- A **Welfare Metric** is a standardized quantitative construct used to evaluate
  and compare welfare. In the WFF, the primary Welfare Metrics are Cumulative
  Pain and Cumulative Pleasure.

Indicators inform metrics; they are not themselves metrics. Do not report an
indicator as if it were a quantitative welfare metric.

---

## Disaggregation of Cumulative Pain and Cumulative Pleasure

Cumulative Pain and Cumulative Pleasure are the **primary WFF outputs**, and they
remain **disaggregated by valence and by intensity category**:

- Cumulative Pain stays separated across its intensity categories
  (Annoying, Hurtful, Disabling, Excruciating).
- Cumulative Pleasure stays separated across its intensity categories
  (Satisfaction, Joy, Euphoria, Bliss).

Aggregation must sum like with like — within the same valence and the same
intensity category. AI systems must not net Pain against Pleasure, collapse
intensity categories, or otherwise merge across valences when presenting primary
WFF outputs.

### Scalar, weighted, or netted scores are not primary outputs

A scalar, weighted, netted, or single-score representation is **not** a primary
WFF output. It may be produced only as a clearly labeled **downstream
transformation**, only when specifically requested, and only with its
aggregation assumptions stated explicitly. Whenever such a transformation is
produced, the underlying disaggregated Cumulative Pain and Cumulative Pleasure
must be preserved and presented alongside it.

---

## Architecture is graph-like, not a simple conveyor belt

When explaining module relationships, preserve these principal dependencies:

- Module I → Module II: Circumstances, Species-Specific Needs, Life-Fates, and
  Life-Phases;
- Module I → Module IV: Target Population, Life-Fate, Life-Phase, geography, and
  timeframe definitions;
- Module I → Module V: population accounting, mortality and losses,
  Productivity Metrics, candidate denominators, and Analytical Boundaries;
- Module II → Module III: Biological Consequences and candidate Affective
  Experiences;
- Module II → Module IV: Biological Consequences and candidate Affective
  Experiences requiring epidemiological review;
- Modules III + IV + I → Module V: episode-level metrics, population scaling,
  Life-Fate Accounting, and denominator inputs;
- Module V → Module VI: species-internal Welfare Footprint estimates; and
- Module Ψ → Module VI: optional, explicit interspecific assumption sets.

Do not force every arrow into a single I → II → III → IV → V → VI conveyor belt.
The numerical order remains useful for teaching and navigation.

---

## Feedback and reciprocal effects

The Causal-Affective Cascade is an analytical decomposition, not an exhaustive
acyclic model of living organisms. Prior Affective Experiences may change
behaviour, physiology, vulnerability, future Circumstances, and later
Biological Consequences. AI systems may represent material feedback loops, but
must still preserve the distinctions among the three levels.

---

## Sources are evidence inputs, not automatic canon

Entries in the source registry are **evidence inputs**. A source is not canon
merely because it is registered. AI systems must not treat a registered source
as settled methodology, and must not silently merge source content into canon.

---

## Placeholders and open questions

Placeholders (e.g. `[PLACEHOLDER]`) and open questions are **unresolved by
design**. AI systems must not fill, resolve, or invent content for them, and must
not present them as if they were settled. If asked, identify them clearly as
open and defer to human scientific review.

---

## Do not invent quantitative values

AI systems must not invent or guess WFF parameter values. This includes, but is
not limited to:

- prevalence,
- duration,
- intensity,
- productivity metrics,
- interspecific scaling values,
- uncertainty ranges.

If a value is not present in the canon or a cited source, say so and state that
it requires evidence and human review. Do not fabricate ranges or point
estimates.

---

## Source / canon conflicts

If a registered source appears to conflict with existing canon, the conflict
must be **recorded in `review/source_conflicts.md`** and stopped for human
review. AI systems must not silently resolve such a conflict, and must not merely
mention it in passing without creating an auditable tracker entry.

---

## Recommended AI workflow

1. **Orient.** Start from `CANON_MAP.md` and
   `canon/analytical_architecture.md` to identify the relevant files and
   relationships.
2. **Read before answering.** Retrieve the actual canon text rather than relying
   on prior knowledge of WFF terminology.
3. **Respect status markers.** Check whether content is draft, provisional,
   deprecated, or an open question, and surface that to the user.
4. **Preserve architecture.** Distinguish the complete modular architecture from
   the Causal-Affective Cascade, and do not call Welfare Metric construction a
   causal biological step.
5. **Preserve disaggregation.** Keep Cumulative Pain and Cumulative Pleasure
   disaggregated by valence and intensity category.
6. **Cite.** Reference the specific canon file and the primary methodological
   citation in `sources/citation_policy.md`.
7. **Defer on gaps and conflicts.** For missing values, open questions, or
   source/canon conflicts, stop and route to human scientific review rather than
   inventing or resolving content.
