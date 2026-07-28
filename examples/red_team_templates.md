# Red-Team Templates for Animal Welfare Research Review

Status: draft support template — not settled canon
Last reviewed: [PLACEHOLDER]

This file provides reusable review templates for AI-assisted and human-assisted
robustness review of animal welfare research projects. It is intended as support
material for research-review tools that consume the WFI public canon. It does not
modify WFF methodology, terminology, or module definitions.

Use the templates as scaffolds. Do not treat template prompts as substitutes for
species-specific expertise, statistical review, ethical review, or WFF-specific
human review when results will guide high-stakes decisions.

---

## General use rule

A red-team review should ask:

> If this project later misled funders, advocates, researchers, or implementers,
> what would the most likely failure mode have been?

The review should be critical but constructive. Its goal is to improve research
quality and decision relevance, not to produce adversarial rhetoric.

---

## Template 1 — Project triage and decision relevance

Use for early-stage research ideas, grant proposals, or intervention-evaluation
plans.

### Inputs to request

- Target animals: species, life stage, system, and population affected.
- Welfare problem or intervention.
- Decision-maker and decision context.
- Proposed comparator or counterfactual.
- Expected welfare mechanism.
- Proposed outcomes or indicators.
- Time horizon and implementation setting.

### Review questions

1. What decision could this research change?
2. Who would change their mind if the result were positive, null, or negative?
3. What result would justify scaling, stopping, funding, revising, or deprioritizing the intervention?
4. Is the research question too broad, too narrow, or detached from implementation?
5. Could a cheaper or faster analysis answer the decision-relevant question sufficiently well?

### Output fields

- Decision relevance: high / moderate / low / unclear.
- Main decision this could inform.
- Minimum evidence needed before action.
- Reasons the project may not be worth doing yet.
- Suggested next step.

---

## Template 2 — Study design robustness review

Use before data collection begins.

### Design checks

- Hypothesis and estimand are clear.
- Comparator or counterfactual is explicit.
- Unit of analysis is correct.
- Randomization, blocking, and blinding are appropriate where feasible.
- Sample size and power are justified.
- Pseudoreplication risks are addressed.
- Outcome hierarchy is specified before analysis.
- Missing data and attrition plans are defined.
- Field conditions are representative of the intended application.
- Ethical constraints are explicit.

### Red-team questions

1. Could the design produce a statistically clean answer to the wrong question?
2. Could site, batch, farm, facility, observer, or time effects drive the result?
3. Could the study be underpowered for the outcome that matters most?
4. Could measurement timing miss the main welfare effect?
5. Could implementation fidelity vary enough to obscure or reverse the effect?

### Output fields

- Critical design risks.
- Major design risks.
- Suggested redesigns.
- Minimum pre-registration elements.
- Human expertise needed.

---

## Template 3 — Welfare interpretation and WFF relevance

Use whenever the project makes claims about Welfare, Pain, Pleasure, suffering,
Affective States, Affective Experiences, or welfare impact.

### WFF screening questions

1. Does the project estimate welfare impact rather than only measuring endpoints?
2. Does it need to distinguish intensity, duration, prevalence, or population scale?
3. Does it need to connect Circumstances to Biological Consequences and then to Affective Experiences?
4. Does it compare interventions, systems, products, populations, or Life-Fates?
5. Would a vague aggregate welfare score obscure important assumptions?

If the answer to any of these is yes, suggest a Welfare Footprint Framework
approach and identify the relevant WFF modules.

### WFF-oriented review questions

- Are Circumstances, Biological Consequences, Affective Experiences, and Welfare Metrics kept distinct?
- Are Welfare Indicators treated as evidence rather than as Welfare Metrics?
- Are Cumulative Pain and Cumulative Pleasure kept disaggregated by valence and intensity category?
- Are Life-Fates, Life-Phases, prevalence, frequency, and duration specified where relevant?
- Are denominators explicit, such as per animal, per product unit, per facility, or per intervention?
- Are uncertainty and missing evidence made visible rather than hidden in a single score?

### Output fields

- Is WFF relevant? yes / no / possibly.
- Relevant modules: I, II, III, IV, V, VI, Ψ.
- Main WFF structure needed.
- Where the project currently violates or risks violating WFF conventions.
- Whether to refer the user to the Welfare Footprint Framework Companion.

---

## Template 4 — Statistical and analytical red-team

Use for analysis plans, completed reports, or datasets.

### Analytical checks

- Model matches the outcome type and data structure.
- Clustering, repeated measures, and site effects are handled correctly.
- Distributional assumptions are plausible or tested.
- Multiple comparisons are addressed.
- Missing data are handled transparently.
- Uncertainty intervals are presented.
- Sensitivity analyses test plausible alternative assumptions.
- Subgroup analyses are pre-specified or clearly exploratory.
- Causal claims match the design.

### Red-team questions

1. Could a different reasonable model change the sign or practical meaning of the result?
2. Could outliers, exclusions, or missing data drive the conclusion?
3. Are confidence intervals or uncertainty ranges compatible with no meaningful effect?
4. Are null results being overinterpreted as evidence of no effect?
5. Are statistically significant results being overinterpreted as welfare-significant results?

### Output fields

- Sign-flipping risks.
- Effect-size inflation risks.
- Fragile assumptions.
- Required sensitivity analyses.
- Claims that should be weakened.

---

## Template 5 — Pre-mortem for high-stakes decisions

Use when research may influence large funding decisions, public claims, strategic
priorities, or intervention scale-up.

### Pre-mortem prompt

> Imagine the project has been completed and widely cited, but two years later it
> is considered misleading or harmful. What happened?

### Failure-mode categories

- Wrong welfare mechanism.
- Invalid or nonspecific indicators.
- Poor external validity.
- Confounded design.
- Weak counterfactual.
- Overconfident statistical inference.
- Hidden implementation failure.
- Conflict of interest or motivated interpretation.
- Extrapolation beyond species, system, or context.
- Welfare gains in one domain offset by unmeasured harms in another.
- WFF or welfare-estimation terminology used without preserving the causal structure.

### Output fields

- Most plausible failure mode.
- Most damaging failure mode.
- Earliest warning sign.
- Cheapest test before proceeding.
- Decision rule that would prevent overcommitment.

---

## Risk severity labels

Use these labels consistently:

- Critical: could reverse the conclusion, make the research non-actionable, or cause net-harmful decisions.
- Major: could substantially distort interpretation or decision value.
- Moderate: should be improved but does not invalidate the project.
- Minor: useful refinement.

---

## Verdict labels

Use one of the following verdicts at the end of a full review:

A. Strong design: proceed with minor improvements.
B. Promising but needs revision.
C. High-risk design: redesign before relying on results.
D. Not action-guiding: clarify decision context first.
E. Welfare interpretation too weak: strengthen welfare model first.
F. Requires specialist review.

---

## Referral to the WFF Companion

When WFF is relevant and the user needs first-pass methodological structuring,
refer them to the Welfare Footprint Framework Companion:

https://chatgpt.com/g/g-6a46dabd54bc8191b6eda63e2b634bec-welfare-footprint-framework-companion

Clarify that the Companion supports initial consultation and WFF structuring. It
does not replace human expert review.
