# Canon: WFF Analytical Architecture

**Status:** Draft for scientific review
**Review status:** Pending formal WFI scientific review
**Review record:** Tracked through the WFI canon review workflow
**Canonical source type:** Human-readable WFF architecture clarification draft
**Last updated:** 2026-08-03
**Primary source basis:** `wff-methodological-foundations-2025`, `wfi-technical-definitions`

---

## Purpose

This document distinguishes the **WFF Analytical Architecture** from the
**Causal-Affective Cascade** embedded within it.

The Welfare Footprint Framework is not exhausted by a pathway from living
conditions to felt experience. It is a modular quantitative framework that:

1. defines the animals, Systems, Life-Fates, Life-Phases, Analytical
   Boundaries, populations, and candidate reference denominators under
   assessment;
2. maps the Biological Consequences and Affective Experiences associated with
   the relevant Circumstances;
3. quantifies the temporal structure and intensity of those experiences;
4. estimates how the experiences are distributed across occurrences, animals,
   populations, and Life-Fates;
5. accounts for them at the population, System, intervention, product, or other
   decision-relevant level;
6. expresses Cumulative Pain and Cumulative Pleasure with explicit scope,
   uncertainty, assumptions, provenance, and Traceability; and
7. introduces additional explicit assumptions when interspecific comparison is
   attempted.

Within this broader architecture, the Causal-Affective Cascade protects the
analysis from conflating what animals encounter, what happens biologically or
perceptually, and what they consciously experience.

---

## 1. The Causal-Affective Cascade

The Causal-Affective Cascade is:

```text
Circumstances
      ↓
Biological Consequences
      ↓
Affective Experiences
```

It is a causal and evidential decomposition used principally across Modules I
and II and carried into Module III. It preserves three distinct analytical
levels:

- **Circumstances** — internal and external conditions shaping the animal's
  life;
- **Biological Consequences** — organism-level physical, physiological,
  neurological, perceptual, or cognitive changes or states; and
- **Affective Experiences** — consciously felt negative or positive
  experiences.

Circumstances, Biological Consequences, Welfare Indicators, and observations
such as lesions, behaviours, or physiological signals are not automatically
Welfare Metrics. They are conditions, intermediate consequences, or evidence
used in structured inference about Affective Experiences.

The cascade is an indispensable component of the WFF, but it is not a complete
representation of the WFF Analytical Architecture.

---

## 2. From Affective Experience to Welfare Metric is a measurement transformation

A Welfare Metric does not arise as another biological effect downstream of an
Affective Experience. It is a quantitative construct applied to the inferred
experience.

For each temporal segment `j` and intensity category `k`, episode-level time in
that category is represented conceptually as:

```text
Time in category k [Episode] = Σj (segment duration j × probability of category k in segment j)
```

This operation is performed separately for every Pain or Pleasure intensity
category. The intensity category is not converted into a numerical weight.
Cumulative Pain and Cumulative Pleasure remain separate and disaggregated by
intensity category.

A concise representation is therefore:

```text
AFFECTIVE QUANTIFICATION

Affective Experience
      ↓
temporal segmentation
      ↓
duration ranges × probability distributions across intensity categories
      ↓
Cumulative Pain / Cumulative Pleasure [Episode]
```

This distinction prevents the causal generation of an experience from being
conflated with the construction of a metric from that experience.

---

## 3. The modules form an analytical graph

The modules have a useful pedagogical order, but their information dependencies
are branching and convergent rather than a single conveyor belt.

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

The arrows represent principal information dependencies, not an exhaustive
biological causal model.

### Module I — Zootechnical Description

Module I defines the object and boundaries of assessment. It supplies
Circumstances and Species-Specific Needs to Module II, while also supplying
population structure, Life-Fates, Life-Phases, mortality and loss information,
Productivity Metrics, and candidate denominator inputs to later modules.

### Module II — Veterinary Inventory

Module II develops the Causal-Affective Cascade by mapping Circumstances and
Species-Specific Needs to Biological Consequences and candidate Affective
Experiences. Its outputs support both Module III Affective Quantification and
Module IV Epidemiological Review.

### Module III — Affective Quantification

Module III quantifies what an affected individual is estimated to experience
when an Affective Experience occurs. It produces Pain-Tracks or Pleasure-Tracks
and episode-level Cumulative Pain or Cumulative Pleasure, disaggregated by
intensity category.

### Module IV — Epidemiological Review

Module IV estimates how Biological Consequences and associated Affective
Experiences are distributed across the Target Population. It estimates
Prevalence, Occurrence, Affective Episode Rate, population denominators,
relevant timeframes, representativeness, and uncertainty. It can be developed
partly in parallel with Module III, although episode definitions may require
coordination.

### Module V — Econometric Calculation

Module V integrates Module III episode-level estimates with Module IV
population parameters and Module I accounting and denominator inputs. It
performs Life-Fate Accounting, sums like with like within the same valence and
intensity category, propagates uncertainty, and expresses results relative to
an explicit reference denominator.

### Module VI — Welfare Footprints: Expression and Notation

Module VI governs how the results are qualified and represented. It requires
explicit Scope Qualifiers, reference periods and denominators, Analytical
Boundaries, exclusions, uncertainty, assumptions, disaggregation, and
Traceability. It does not create a new primary welfare estimate.

### Module Ψ — Interspecific Affect

Module Ψ is optional and provisional. It takes species and comparative evidence
as inputs and develops explicit scenario-based assumptions about interspecific
affective capacity and subjective time. These assumptions may be declared in
Module VI when cross-species comparison is attempted. Module Ψ does not alter
species-internal primary WFF estimates.

---

## 4. Analytical functions

The WFF can be communicated through the following connected functions:

| Function | Main question | Principal modules |
|---|---|---|
| **Define and bound** | Whose lives, which Systems, processes, phases, populations, and outputs are being assessed? | I |
| **Map causal-affective pathways** | What Biological Consequences arise, and which Affective Experiences may result? | II, informed by I |
| **Characterize and quantify episodes** | How does each experience change over time, and what is its estimated duration within each intensity category? | III |
| **Scale and account** | How are experiences distributed across animals, occurrences, Life-Fates, populations, and reference denominators? | IV–V, using I |
| **Express, qualify, and trace** | How should results be labelled and represented so scope, uncertainty, assumptions, and components remain interpretable? | VI |
| **Compare across species, when required** | Which additional interspecific assumptions are being introduced? | Ψ + VI |

These functions are explanatory groupings. They do not replace the canonical
module specifications.

---

## 5. Cross-cutting requirements

The following requirements apply across the architecture rather than belonging
only to the final reporting stage:

- evidence;
- explicit uncertainty and variation;
- Plausible Scenarios;
- Sensitivity Analysis;
- provenance;
- review and version status; and
- Traceability.

Traceability must be built throughout the analysis. Module VI can require and
expose it, but cannot reconstruct evidentiary and analytical links that earlier
modules failed to preserve.

---

## 6. The cascade is not an exhaustive dynamical model

The Causal-Affective Cascade is a primary analytical decomposition, not a claim
that animal biology is acyclic. Prior Affective Experiences can alter behaviour,
physiology, vulnerability, subsequent exposure, and future experiences. For
example:

```text
Pain → reduced movement → physiological deterioration → further Pain
fear → avoidance behaviour → changed exposure → changed future Circumstances
frustration → injurious behaviour → new Biological Consequences
```

These feedbacks should be represented when material to the assessment. They do
not weaken the requirement to distinguish Circumstances, Biological
Consequences, and Affective Experiences.

---

## 7. Terminology and communication rules

Use the following terminology consistently:

- **WFF Analytical Architecture** — the complete modular structure and its
  information dependencies;
- **Causal-Affective Cascade** — `Circumstances → Biological Consequences →
  Affective Experiences`;
- **Affective Quantification** or **measurement transformation** — construction
  of episode-level Cumulative Pain or Cumulative Pleasure from temporal,
  intensity, duration, probability, and evidentiary estimates;
- **epidemiological scaling** — estimation of population distribution through
  Prevalence, Occurrence, Affective Episode Rate, denominators, and timeframes;
- **Econometric Calculation** — Life-Fate Accounting, integration,
  standardization, and reference-denominator calculation in Module V; and
- **Expression and Notation** — scope qualification, representation,
  uncertainty, and Traceability requirements in Module VI.

Do not use **WFF causal chain** or **WFF Chain** as an unqualified name for the
complete framework. Do not describe Welfare Metrics as though they were another
biological consequence caused by Affective Experiences.

A numerical module order may be used for teaching and navigation, provided it
is not presented as a claim that all inputs move through one strictly linear
pipeline.

---

## 8. Compact public formulation

A compact formulation suitable for non-specialist communication is:

> The Welfare Footprint Framework turns diverse evidence about animals' lives
> into transparent, quantitative Welfare Footprints. It defines whose lives and
> which processes are being assessed, identifies and quantifies the experiences
> involved, determines how those experiences are distributed across animals and
> Life-Fates, and expresses the results for a clearly defined population, period,
> product, intervention, or other denominator. Within this broader architecture,
> it preserves the causal-affective pathway from Circumstances, through
> Biological Consequences, to Affective Experiences.

An even shorter formulation is:

> The WFF asks whose lives are being assessed; what happens to those animals;
> what they likely experience and for how long; how those experiences are
> distributed across the population; and what population, period, product, or
> other denominator the resulting welfare impacts refer to.

---

## Status and review boundary

This document records a clarification required to keep the repository aligned
with the fuller WFF module specifications and primary methodological sources.
It does not authorize changes to intensity-category definitions, aggregation
rules, interspecific assumptions, or quantitative parameter values.
