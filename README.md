# Modern Synthesis — New Biology

A living, source-linked roadmap for the transition away from reliance on animal methods and toward evidence grounded in human biology. The resource, *From Commitment to Adoption: A Roadmap for Human-Based Biomedicine*, is a research companion to the manuscript *Accelerating the transition to human-based biomedicine*.

## What this repository does

The project now has two connected layers:

- a **historical and emerging evidence corpus** documenting what has actually happened;
- a **prospective roadmap** specifying observable milestones that could mark, accelerate, or test the next stages of the transition.

The public site defaults to a **curated major-milestone timeline and chronology**. Use the roadmap's **Show** selector to expand to major plus supporting events, or the full source-linked record including pending-process watchlist entries. The three tiers affect editorial visibility, not factual status or evidentiary reliability. Forecasts and recommendations remain distinct in `prospective.json`.

Observed developments are interpreted through three analytically different forms of progress:

- **Commitment** — law, policy, funding, organizational direction, or review structures change what can be proposed and supported.
- **Qualification** — evidence, standards, reproducibility, and regulatory reasoning make scientific confidence explicit and reusable for a defined context of use.
- **Adoption** — human-relevant methods enter real regulatory, research, funding, manufacturing, or industrial decisions and begin to displace legacy practice.

The roadmap also distinguishes **foundations**, **observed events**, **emerging processes**, and **prospective milestones**. Prospective records are visibly separate and must never be treated as completed facts.

## Data

`data/events.json` is the source of truth for historical, observed, and emerging evidence. It includes temporal status, analytical significance, editorial tier (`major`, `supporting`, `watchlist`), backward-compatible `major_milestone` flag, source status and manuscript impact. A coordinated initiative is normally one event with multiple primary-source records.

`data/prospective.json` stores forward-looking targets. Each prospective milestone can specify a target date, type (`forecast`, `recommendation`, or `catalytic_proposal`), actors, observable success criteria, dependencies, current status, and links to related observed events.

The source registry overlays the provenance of individual records. Separate datasets provide named regulatory adoption cases (`named_regulatory_adoption.json`), regulatory contexts (`regulatory_contexts.json`), displacement metrics (`displacement_metrics.json`), species-relevance comparators (`species_relevance_comparators.json`), and surrogate-toxicology cases (`surrogate_toxicology_cases.json`). Candidate records remain separately identified until their verification criteria are satisfied. See `EVENT_SCHEMA.md` for the core field definitions.

## Research rules

`RESEARCH_PROTOCOL.md` defines the inclusion rule, source hierarchy, stage discipline, major-milestone judgment, and research rounds. The central rule is to preserve distinctions such as accepted vs qualified, draft vs final, funded vs implemented, validation vs qualification, and collaboration vs regulatory acceptance.

The corpus is intended to become substantially larger than the paper chronology. A record belongs when it materially improves explanation of the transition or provides evidence relevant to the paper's claims; it does not need to fit in a static manuscript figure.

## Research program

The expansion is organized in rounds:

1. **2022-present transition** — regulators, funders, qualification programs, standards, and substantive industry adoption.
2. **2010-2021 enabling infrastructure** — legal changes, validation systems, accepted alternatives, MPS and computational precedents.
3. **Earlier foundations** — selected older landmarks needed to understand the trajectory.
4. **Industry and displacement audit** — reproducibility, regulatory submissions, platform adoption, investments, and documented animal-study displacement.

`RESEARCH_HANDOFF.md` records the current coordination state, completed verification, unresolved source gaps, and next searches so another researcher or agent can continue without reconstructing prior work.

## Paper integration

`PAPER_INTEGRATION.md` describes the relationship between the manuscript and this companion resource. The manuscript presents the commitment–qualification–adoption framework and testable hypotheses, using selected milestones in Figure 1A, the major-event chronology in Supplementary Figure S1, and a supplementary methods and data-availability note. The online resource retains the fuller event record, the prospective roadmap and the regulatory-adoption, displacement and model-relevance datasets. The paper cites a fixed evidence snapshot while the public resource continues to evolve.

- [Live interactive resource](https://alethicresearch.github.io/modern-synthesis-new-biology/)
- [Evidence snapshot, 4 December 2026](https://github.com/alethicresearch/modern-synthesis-new-biology/tree/1ea5c8bfeb2e604a66bfa3da10fcdeff531d713d) — 67 observed/emerging event records, including 26 major milestones, and nine prospective milestones. The event ledger was updated December 4; the prospective ledger was updated October 1, and the separate analytical datasets were updated August 31. These are curated, potentially overlapping records, not a systematic census or rates of adoption.

The roadmap can eventually support empirical questions the static chronology cannot answer, including whether commitment is accumulating faster than qualification/adoption, whether qualification infrastructure precedes adoption, how international convergence develops, and whether formal commitments translate into measurable displacement of animal studies.

## Source status

`source_status` is deliberately explicit:

- `primary_source_verified` — direct primary source checked;
- `manuscript_seed` — supported by the manuscript/reference layer but direct source normalization remains;
- `needs_public_source` — working evidence exists but a stable public source still needs confirmation;
- `secondary_source_only` — temporary state requiring upgrade or removal.

## Updating the roadmap

Verify against a primary source where possible, apply the inclusion rule, classify the event without inflating its regulatory stage, update the appropriate data file, and record manuscript implications when relevant. GitHub Pages redeploys automatically after changes to `main`.

The site is deliberately data-first so public views, manuscript figures, supplementary tables, and future analyses can all be generated from the same evidence base rather than maintained independently.

## Local preview

Because the page loads JSON, serve the repository with a static web server rather than opening `index.html` directly:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
