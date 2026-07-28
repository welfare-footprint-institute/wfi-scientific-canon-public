# Research Review Output Examples

Status: draft support examples — not settled canon
Last reviewed: [PLACEHOLDER]

This file gives examples of weak and stronger outputs for AI-assisted review of
animal welfare research projects. It is support material for research-review
tools and does not modify WFF methodology, terminology, module definitions, or
intensity categories.

The examples are intentionally schematic. They illustrate output quality, not
species-specific scientific conclusions.

---

## General standard

A good review output should:

- identify the decision the project could change;
- distinguish empirical endpoints from welfare interpretation;
- reconstruct the causal path from Circumstances to Biological Consequences to Affective Experiences to Welfare Metrics when welfare impact is being assessed;
- identify whether the Welfare Footprint Framework is relevant and which modules may help;
- prioritize the most decision-relevant risks;
- state assumptions and uncertainty;
- invite the user to correct, disagree, or refine before moving to the next step.

A weak output usually:

- summarizes without reviewing;
- praises the proposal generically;
- treats welfare indicators as welfare conclusions;
- ignores comparators and counterfactuals;
- misses sign-flipping risks;
- recommends WFF mechanically without explaining why;
- collapses Cumulative Pain and Cumulative Pleasure into a vague score;
- gives too many low-priority comments and misses the critical flaw.

---

## Example 1 — Project diagnosis

### Weak output

> This is an interesting and important project. It could improve animal welfare
> by testing whether the intervention works. The study should use good indicators
> and robust statistics. More details would be helpful.

### Why this is weak

- It does not identify the decision context.
- It does not say what would change if the result were positive, null, or negative.
- It does not distinguish intervention success from welfare improvement.
- It gives generic advice that would apply to almost any project.

### Stronger output

> This appears to be an intervention-evaluation project, not merely a descriptive
> welfare study. The key decision is whether an implementer or funder should scale
> the intervention after a pilot. The current proposal is action-guiding only if
> it defines in advance what result would count as success, what comparator
> represents current practice, and whether the measured outcomes track the
> welfare mechanism that motivates the intervention. Before moving to study
> design, I would clarify: what decision would change if the estimated effect were
> small, null, or negative?

### Why this is stronger

- It classifies the project type.
- It identifies the decision relevance test.
- It shows what is missing and why it matters.
- It ends with a high-leverage next question.

---

## Example 2 — Welfare interpretation

### Weak output

> The study measures mortality, growth, and lesion scores, so it should provide a
> good picture of welfare. These outcomes can be combined into an overall welfare
> score.

### Why this is weak

- It treats indicators as if they were Welfare Metrics.
- It assumes productivity and health endpoints are sufficient for welfare.
- It collapses welfare into a single score without justification.
- It does not ask what Affective Experiences are being inferred.

### Stronger output

> The proposed measures are relevant, but they are Welfare Indicators, not
> Welfare Metrics. Mortality, growth, and lesion scores may inform welfare
> assessment, but they do not by themselves establish the intensity, duration, or
> prevalence of Affective Experiences. A WFF-oriented review would ask which
> Circumstances the intervention changes, which Biological Consequences follow,
> what Pain, Pleasure, fear, discomfort, frustration, or other Affective States are
> plausibly affected, and how those experiences would be expressed as Welfare
> Metrics. If the project aims to estimate welfare impact rather than only report
> endpoints, Modules I, II, III, IV, and VI are likely relevant; Module V may be
> relevant if results will be standardized per animal, facility, product unit, or
> intervention.

### Why this is stronger

- It preserves the WFF chain.
- It distinguishes indicators from metrics.
- It explains why WFF is relevant rather than recommending it mechanically.
- It identifies relevant modules.

---

## Example 3 — Study design

### Weak output

> The study should increase sample size and use randomization if possible. It
> should also consider confounders.

### Why this is weak

- It does not identify the unit of analysis.
- It does not specify which confounders matter.
- It gives standard advice without explaining the risk.

### Stronger output

> The largest design risk is pseudoreplication. If animals within the same farm,
> tank, shed, cage, pen, batch, transport unit, or slaughter lot share exposures,
> the independent unit may not be the individual animal. Treating each animal as
> independent could produce overconfident estimates and possibly change the
> apparent strength of evidence. The design should define the intervention unit,
> measurement unit, and analysis unit separately, then use blocking or clustered
> analysis where appropriate.

### Why this is stronger

- It identifies a concrete methodological failure mode.
- It explains how the error could mislead.
- It gives a specific corrective action.

---

## Example 4 — Red-team pre-mortem

### Weak output

> Possible risks include bias, confounding, poor measurement, and external
> validity problems. The team should be careful about these issues.

### Why this is weak

- It lists generic risks without prioritization.
- It does not say how the conclusion could be reversed or weakened.
- It does not identify the most likely failure mode.

### Stronger output

> Critical risk: the study may estimate implementation fidelity rather than the
> welfare effect of the intervention. If farms that adopt the intervention also
> differ in management quality, staffing, disease pressure, or monitoring, the
> observed difference could be caused by site selection rather than the
> intervention. This is a sign-flipping risk if the intervention performs poorly
> in average conditions but appears beneficial in unusually well-managed pilot
> sites. A minimum fix is to define the counterfactual, record baseline
> management variables, and either randomize sites or use a design that can
> separate intervention effects from site-quality effects.

### Why this is stronger

- It prioritizes the risk as Critical.
- It identifies the mechanism of bias.
- It explains how the sign could flip.
- It proposes specific fixes.

---

## Example 5 — WFF recommendation

### Weak output

> Since this project is about welfare, it should use the Welfare Footprint
> Framework and the WFF Companion.

### Why this is weak

- It recommends WFF merely because the topic is welfare.
- It does not say which WFF modules are relevant.
- It does not explain what WFF would add.

### Stronger output

> This project should consider a Welfare Footprint Framework analysis because it
> aims to estimate welfare impact across time and across a target population, not
> only to measure a single endpoint. The most relevant modules appear to be
> Module I, to define the System, Life-Fates, Life-Phases, and Circumstances;
> Module II, to specify Biological Consequences; Module III, to infer Affective
> Experiences and their intensity/duration; Module IV, to estimate prevalence or
> frequency in the Target Population; and Module VI, to express the resulting
> Welfare Footprint with explicit assumptions. The Welfare Footprint Framework
> Companion would be useful for first-pass structuring, but human WFF review would
> still be needed before using the result in a major decision.

### Why this is stronger

- It gives a reason for using WFF.
- It identifies modules and their role.
- It preserves the distinction between tool support and human review.

---

## Example 6 — Verdict

### Weak output

> Overall, this is a good proposal, but it should be improved.

### Why this is weak

- It is not operational.
- It does not tell the user whether to proceed.
- It does not separate must-fix problems from refinements.

### Stronger output

> Verdict: B. Promising but needs revision. The project is potentially
> action-guiding, but it should not proceed to data collection until three issues
> are fixed: the counterfactual must be defined, the welfare mechanism must be
> expressed through the WFF chain rather than endpoint labels alone, and the unit
> of analysis must account for clustering by site or batch. If these are fixed,
> the remaining issues are mostly moderate rather than critical.

### Why this is stronger

- It uses a clear verdict label.
- It states whether the project should proceed.
- It identifies the small set of changes that matter most.

---

## Minimal output pattern for step-by-step reviews

When the Custom GPT is working step by step, each step should end with a brief
invitation to revise before proceeding. For example:

> I would treat this as an intervention-evaluation project whose decision value
> depends on whether the result would change scaling or funding. My main concern
> at this stage is that the decision rule is not yet explicit. Do you agree with
> this diagnosis, or should I revise the decision context before moving to study
> design?

This prevents the tool from producing a polished but misframed full review.
