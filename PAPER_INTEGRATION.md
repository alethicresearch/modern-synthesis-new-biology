# Paper integration plan

## Role of the research resource

*From Commitment to Adoption: A Roadmap for Human-Based Biomedicine* is the living research companion to *Accelerating the transition to human-based biomedicine*. The manuscript examines how biomedical research can move from reliance on animal models toward evidence grounded in human biology. It presents a framework of commitment, qualification and adoption, with two testable propositions: reusable qualification evidence can reduce later evaluation costs while preserving decision quality; accumulating scientific and institutional capabilities may accelerate development and adoption.

The paper remains the stable scholarly argument. The resource maintains source-linked historical and emerging developments, context-specific regulatory evidence, exploratory comparative records, displacement metrics and prospective milestones.

- [Live research resource](https://alethicresearch.github.io/modern-synthesis-new-biology/)
- [4 December 2026 evidence snapshot](https://github.com/alethicresearch/modern-synthesis-new-biology/tree/1ea5c8bfeb2e604a66bfa3da10fcdeff531d713d)

## Manuscript integration

| Manuscript location | Function of the resource |
| --- | --- |
| Introduction | Introduces the resource as a companion that documents institutional developments, decisions and changes in testing practice. |
| Figure 1A | Selected milestones illustrate the changing institutional conditions for human-based research. |
| Figure 1B–C | Conceptual relationships among commitment, qualification, adoption and the mechanisms that may accelerate the transition. These panels are hypotheses, not a quantitative analysis of the chronology. |
| II.C and Supplementary Figure S2 | Distinguish species-matched validation against archived outcomes from regulatory assessment of model relevance. The comparator and surrogate-toxicology ledgers provide complementary exploratory evidence about the latter. |
| III.B–D | Regulatory contexts, cross-laboratory evaluations and institutional precedents inform the argument about reusable evidence and learning. |
| IV | Illustrative research and implementation programs connect the framework to concrete biomedical applications; Table 1 remains the manuscript's research-program table. |
| V. Outlook | Named adoption and displacement records illustrate measurable reliance and study avoidance. Prospective milestones specify observable targets for evaluating progress and motivate empirical testing of the two hypotheses. |
| Supplementary Figure S1 | The 26 curated major milestones from the cited evidence snapshot, with the larger record available online. |
| Supplementary methods and data availability | Explains inclusion criteria, evidence provenance, temporal and editorial distinctions, dataset coverage and reproducibility. |

The online prospective roadmap retains the detailed 2027–2030 milestones, actors and success criteria. A separate prospective figure or dated targets table is unnecessary for the present manuscript. Author-proposed milestones, recommendations and forecasts must be distinguished from documented agency commitments and achieved outcomes.

## Evidence snapshot and coverage

The cited December 4 snapshot contains the following separate evidence layers:

| Dataset | Records | Last updated |
| --- | ---: | --- |
| `events.json` | 67 (62 observed, five emerging; 26 major) | 2026-12-04 |
| `prospective.json` | 9 | 2026-10-01 |
| `named_regulatory_adoption.json` | 12 | 2026-08-31 |
| `regulatory_contexts.json` | 16 | 2026-08-31 |
| `species_relevance_comparators.json` | 14 | 2026-08-31 |
| `surrogate_toxicology_cases.json` | 4 | 2026-08-31 |
| `displacement_metrics.json` | 5 | 2026-08-31 |

These are curated and potentially overlapping records. The December review was focused, not an exhaustive search, and the dataset dates should remain visible. The event count or distribution of stage tags is not an estimate of the rate of adoption, displacement or acceleration. Some records carry more than one stage tag. Product-specific precedents do not establish general qualification; study omissions and reported animal reductions do not establish causal displacement attributable to a particular human-based method. Prospective estimates, observed validation-corpus sizes, and actual agency reporting are distinct.

The EPA FY2023 branch-level acute-toxicity metrics (1,122 studies saved and an estimated reduction of 9,415–18,026 animals) illustrate reporting of changes in testing practice across several evidentiary strategies; they should not be attributed exclusively to human-based methods.

## Empirical research agenda

The data can inform descriptive analyses and help develop prespecified studies of:

- reuse of qualification resources, findings and decisions across laboratories and contexts;
- changes in review burden, decision quality and specialist-review capacity;
- differences in the attainable rate of adoption across decision contexts;
- international coordination and reuse of evidence;
- regulatory reliance and documented changes in animal-study use.

Testing these propositions requires stable inclusion criteria, prespecified sampling frames, relevant denominators, outcome definitions and suitable comparators. The purposively assembled model-relevance cases can generate hypotheses, not population-level estimates or causal conclusions.

## Ongoing alignment and verification

- Keep manuscript-impact annotations synchronized with the current five-section manuscript; historical labels in existing data records should be reviewed deliberately rather than silently recoded.
- Reconcile the earlier reviewer-recruitment record with its later source-linked NIH announcement; check for duplicated institutional actions.
- Reassess adoption tags where a record describes policy, reporting or review infrastructure rather than demonstrated decision-level reliance.
- Refresh analytical datasets and prospective statuses when their source thresholds are met. Do not infer adoption or qualification from deadlines, submissions, funding or policy announcements.
- Preserve the archival evidence state; maintain the public roadmap independently of the manuscript's fixed citation.

## Freeze protocol for publication

At submission, verify the claims and data references, tag the evidence release used in the manuscript (for example, `paper-submission-v1`), record per-dataset dates and counts, retain the exact source registry and protocol, and deposit the versioned dataset in a persistent repository with a DOI where available. Preserve the cited version while the live site continues to update. The pinned December 4 Git commit is a reproducible working snapshot, not a completed DOI deposit.
