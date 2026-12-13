# Term Change Log

A human-readable record of changes to WFF terminology, including deprecations,
renames, and definitional revisions.

---

## Format

Each entry records:
- **Term affected**
- **Change type** (deprecated / renamed / definition revised / new term added)
- **Date** (or placeholder if not yet confirmed)
- **Reason** (brief rationale)
- **Who approved**

---

## Log

### Processogram (Life-Phase wording)
- **Change type:** Definition revised (wording only; no change in meaning)
- **Date:** 2026-11-26
- **Reason:** Aligns Processogram with the defined term Life-Phase and the live Technical Definitions page: "the typical life stages, production phases, and welfare-relevant Circumstances" is now "the typical Life-Phases and welfare-relevant Circumstances". Decision source: Wladimir J. Alonso, 24 Nov 2026 and 26 Nov 2026.
- **Approved by:** Wladimir J. Alonso, 26 Nov 2026.

### Cumulative Pain and Cumulative Pleasure (time kept separate by intensity category)
- **Change type:** Definition revised (wording only; no new term)
- **Date:** 2026-11-24
- **Reason:** The Cumulative Pain and Cumulative Pleasure openings said "the total estimated time … in negative [or positive] Affective States of varying intensities", which can be read as one total, or as an area under an intensity curve. Wladimir J. Alonso ruled (24 Nov 2026) that Cumulative Pain is not the area under the intensity curve over time, because the relation between intensity categories is not known. Time is kept separate in each intensity category. The published technical-definitions page (`wfi-technical-definitions`) still uses the earlier wording; an update is logged as a follow-up. No new term is introduced.
- **Cleared for the public mirror by:** Wladimir J. Alonso, 13 Dec 2026 (ruling of 24 Nov 2026).

### Pain Intensity and Pleasure Intensity
- **Change type:** Definition revised
- **Date:** 2026-11-07 (decision); wording applied 2026-11-17 after scientific review; revised 2026-11-20 after Cynthia Schuck-Paim's review (19 Nov 2026)
- **Reason:** Intensity is now defined as the felt strength of the affective
  experience to the animal. Disruption, attention capture, engagement and
  other indicators were previously part of the definition, which made it
  circular; they are now evidence used to infer intensity, under the stated
  assumption that felt intensity rises with the priority a state takes over
  competing demands (and, on the Pleasure side, with engagement). Engagement
  and motivation to obtain or continue an experience are treated as evidence
  of wanting, which is typically but imperfectly evidence of how good it
  feels, so Pleasure estimates also need evidence of liking. Category names,
  order and descriptions are unchanged; the descriptions are typical
  descriptions and anchors, not defining criteria. Whether the Pain and Pleasure ranges are symmetrical is an open
  question (Wladimir J. Alonso, 17 Nov 2026).
- **Approved by:** Wladimir J. Alonso (decision, 2026-11-07, reconfirmed
  2026-11-17). This wording incorporates the scientific review of 17 Nov 2026.
  Cynthia Schuck-Paim reviewed it on 19 Nov 2026 (agreed with the direction;
  her three points applied 20 Nov 2026) and approved the revised wording on
  24 Nov 2026. Wladimir J. Alonso approved the merge on 24 Nov 2026.

### Cumulative Pain, Cumulative Pleasure, Econometric Calculation and the Pleasure critical rule (wording aligned on weighting)
- **Change type:** Definition revised (wording only; aligns with Principle 5, Module III and Module V)
- **Date:** 2026-11-24
- **Reason:** These entries said intensity categories are reported separately
  "unless an additional analytical layer" applies weighting, and the
  intensity-category files said weighting "belongs to optional analytical
  layers". That could be read as allowing a weighted score inside the WFF's
  own outputs, which contradicts `canon/principles.md` (Principle 5),
  `modules/iii_affective_quantification.md` and
  `modules/v_econometric_calculation.md`: any weighting, netting or collapse
  across intensity categories is an external downstream transformation, not a
  primary WFF output, and must be clearly labelled as such. The wording now
  uses that phrasing, including the labelling requirement. The critical rule
  under Pleasure said aggregation "should not be treated as part of the
  baseline metric", which could be confused with `Cumulative Affect
  [Baseline]`; it now uses the same phrasing. No WFF methodology is changed.
  Also aligned: `canon/intensity_categories_pain.md` and
  `canon/intensity_categories_pleasure.md` (principle 5), and the Cumulative
  Pain and Pleasure notes in `glossary/wff_terms.yaml`.
- **Cleared for the public mirror by:** Wladimir J. Alonso, 13 Dec 2026
  (drafting approved 23 Nov 2026).

---

### Pain-Track GPT → Hedonic-Track GPT
- **Change type:** Deprecated / renamed
- **Date:** [PLACEHOLDER — confirm with Wladimir/Cynthia]
- **Reason:** The original name implied exclusive focus on negative affect
  (pain). The renamed tool covers both negative and positive affective tracks,
  making the prior name misleading and incomplete.
- **Approved by:** [PLACEHOLDER]

---

### Aggregation and Standardization → Econometric Calculation (Module V)
- **Change type:** Deprecated / renamed
- **Date:** 2026-05-14
- **Reason:** "Aggregation and Standardization" was introduced in early
  repository scaffolding as a provisional descriptive name for Module V.
  On re-reading the updated primary WFF methodological source and the
  Technical Definitions source (both dated 2026-05-14), both use
  "Econometric Calculation" exclusively. The repository term has been
  realigned with the canonical source terminology.
- **Approved by:** Wladimir J. Alonso

---

*New entries should be added above this line, in reverse-chronological order.*
