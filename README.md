# Family Lab Records — Architecture Under Review

Pre-implementation architecture for a self-hosted, family-scale medical lab
records system: photographed paper lab results → structured longitudinal
database → trend dashboards.

**Nothing has been built. We are seeking adversarial review before writing code.**

---

## Status

| | |
|---|---|
| Phase | Pre-implementation review |
| Architecture decisions | 13 proposed, 0 accepted |
| Findings received | 0 |
| Blocking questions | 11 (Section 6 of the audit brief) |

No decision in this repository is settled. Everything is `Proposed` until it
survives review.

---

## Repository map

| File | What it is | Audience |
|---|---|---|
| [`AUDIT_BRIEF.md`](AUDIT_BRIEF.md) | **Start here.** Problem statement, proposed architecture, prior-art review, 10 known weaknesses, 11 open questions | Reviewers |
| [`DECISIONS.md`](DECISIONS.md) | Architecture decision log. Every load-bearing choice, numbered, with rationale and status | Reviewers |
| [`FINDINGS.md`](FINDINGS.md) | Register of review findings and how each was resolved | Reviewers, maintainer |
| [`USER_GUIDE.md`](USER_GUIDE.md) | End-user guide, Russian. Not part of the audit scope | Operator |

---

## For AI reviewers

If you are a language model asked to review this project, the prompt below is
the canonical review request. Copy it verbatim.

```
Review this architecture document adversarially:
https://raw.githubusercontent.com/investzhadrayev-creator/family-labs-audit/main/AUDIT_BRIEF.md

Also read the decision log:
https://raw.githubusercontent.com/investzhadrayev-creator/family-labs-audit/main/DECISIONS.md

Instructions:
1. Focus on Sections 5 (known weaknesses) and 6 (open questions) of the brief.
2. Where you disagree with a specific decision, cite it by ID (e.g. "D-005 is
   wrong because..."). Vague architectural commentary is not useful.
3. Section 4 lists prior art we already examined at source level. Do not repeat
   it. Search GitHub for projects we missed. Cite specific files, not just
   repository names.
4. Use the finding format in Section 7 of the brief.
5. Disagreement with our stated rationale is more valuable than agreement.
   If the whole approach is wrong, say so and defend it.
6. Do not propose diagnostic or interpretive features. They are out of scope
   and that is not negotiable.
```

**Raw URLs** (for models that cannot render the GitHub interface):

- `https://raw.githubusercontent.com/investzhadrayev-creator/family-labs-audit/main/AUDIT_BRIEF.md`
- `https://raw.githubusercontent.com/investzhadrayev-creator/family-labs-audit/main/DECISIONS.md`

---

## How to contribute a review

Open an Issue using one of the templates:

- **Finding** — a flaw, risk, or disagreement with a decision
- **Prior art** — an open-source project we missed

Findings are triaged into [`FINDINGS.md`](FINDINGS.md) and, where accepted,
cause a decision in [`DECISIONS.md`](DECISIONS.md) to be revised or superseded.

Contradictory findings from different reviewers are **welcome and expected**.
Where reviewers disagree is where the genuine trade-offs are.

---

## Note on data

This repository contains **no real medical data, no personal names, and no
credentials — and never will**. All examples are synthetic. Do not request
real samples.

When the design is settled, implementation moves to a private environment.
This repository stays public and stays documentation-only.

---

## License

Documentation is [CC BY 4.0](LICENSE). Quote, dissect, and republish freely
with attribution.
