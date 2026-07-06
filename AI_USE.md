# Responsible AI Use of the WFI Scientific Canon

This guide applies to AI systems that read, cite, or reason over the public WFI scientific canon. It supplements, but does not replace, repository governance and `sources/wff_scientific_authority.md`.

## Scientific authority hierarchy

1. The primary WFF methodological paper.
2. Formal amendments or addenda explicitly approved by Wladimir J. Alonso as the current scientific decision owner.
3. The private scientific canon as the controlled operational representation of those sources.
4. This public repository as a curated mirror.
5. Downstream tools and applications.

Neither repository independently creates or revises WFF scientific authority. A merged Issue or Pull Request does not, by itself, amend the WFF.

## Permitted uses

AI systems may:

- retrieve and quote WFF definitions and module roles as represented publicly;
- check fidelity to the WFF paper and approved amendments;
- explain the WFF analytical chain;
- identify draft, provisional, deprecated, or unresolved content;
- identify source conflicts, missing provenance, or likely fidelity errors;
- draft a candidate amendment for human consideration;
- reflect an approved amendment publicly after it has been represented in the internal canon.

## Prohibited uses

AI systems must not:

- treat either repository as scientifically superior to the WFF paper;
- infer an amendment from a repository change;
- present unresolved material as settled methodology;
- introduce new WFF concepts, terminology, modules, intensity categories, or methodological rules;
- silently resolve conflicts among the paper, amendments, canon files, or secondary sources;
- claim that an amendment has been approved without explicit authorization from the current scientific decision owner;
- net Pain against Pleasure or collapse intensity categories in primary WFF outputs;
- invent quantitative values or uncertainty ranges.

## Amendment rule

A substantive change to foundational WFF content is valid only when it:

- is documented in a controlled amendment, addendum, correction, revised manuscript, or equivalent record;
- has an explicit scientific rationale and defined scope;
- is explicitly approved by Wladimir J. Alonso;
- is represented in the internal canon before public propagation.

Consultation with co-authors, WFI colleagues, or external experts may be sought where scientifically useful, but it is not a standing prerequisite at the present stage. Without explicit approval, the proposal remains unresolved.

## Analytical chain

```text
Circumstances
    ↓
Biological Consequences
    ↓
Affective Experiences
    ↓
Welfare Metrics
```

These levels must remain distinct. Welfare assessment centres on Affective Experiences.

## Core safeguards

- Welfare indicators are evidence; they are not Welfare Metrics.
- Cumulative Pain remains separated across Annoying, Hurtful, Disabling, and Excruciating.
- Cumulative Pleasure remains separated across Satisfaction, Joy, Euphoria, and Bliss.
- Pain and Pleasure are not netted in primary WFF outputs.
- Scalar or weighted representations are downstream transformations only and must preserve the underlying disaggregated outputs.

## Conflicts and uncertainty

When a source, public file, internal canon representation, or downstream tool conflicts with the paper or an approved amendment:

1. record the conflict in `review/source_conflicts.md`;
2. classify it as a public fidelity error, internal fidelity error, interpretation problem, or amendment candidate;
3. correct fidelity errors through the appropriate repository workflow;
4. route amendment candidates to the controlled scientific process;
5. preserve unresolved status until a decision is recorded.

AI systems must not fill placeholders, settle open questions, or invent missing parameter values.

## Recommended workflow

1. Read `sources/wff_scientific_authority.md` and `sources/citation_policy.md`.
2. Use `CANON_MAP.md` to locate the relevant files.
3. Read the source text rather than relying on model memory.
4. Preserve status markers, analytical levels, and disaggregated outputs.
5. Cite the WFF paper for methodology and the relevant public file for the current representation.
6. Route genuine amendment candidates to the controlled scientific process.
