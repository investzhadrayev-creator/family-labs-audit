# Architecture Decision Log

Every load-bearing choice in this project, numbered so that reviewers can
challenge a specific decision rather than the architecture in general.

**Status values**

| Status | Meaning |
|---|---|
| `Proposed` | Our current thinking. Not settled. Default state. |
| `Accepted` | Survived review. Changing it now requires a new finding. |
| `Superseded` | Replaced. The replacement decision ID is recorded. |
| `Rejected` | Considered and dropped. Kept so the reasoning is not lost. |

As of this revision **all decisions are `Proposed`**. None has been reviewed.

---

## D-001 — Telegram as the ingest channel

**Status:** Proposed
**Related weaknesses:** W10

**Context.** Documents arrive as paper. The capture step must be near-zero
friction or it will not happen.

**Decision.** Telegram Bot API as the sole ingest path.

**Rationale.** Already installed on every family phone. No app to build, no
app to maintain, no app store. Free. Well-supported by the orchestration layer.

**Known cost.** Ties the system's security to Telegram account security. A
stolen phone with an active session is an unaddressed threat (W10).

---

## D-002 — n8n as the orchestrator

**Status:** Proposed
**Related weaknesses:** W6

**Context.** Something must connect Telegram, the extraction model, the
normalization layer, and the database.

**Decision.** Self-hosted n8n Community Edition.

**Rationale.** Visual workflow suits a part-time operator. Existing nodes for
Telegram, PostgreSQL, and LLM calls. No code to maintain between components.

**Known cost.** Workflow JSON versions and diffs badly. Silent breakage is easy.
A 200-line Python script may be more maintainable across a six-month absence
(N3). **We consider this decision genuinely uncertain and want it challenged.**

---

## D-003 — Vision LLM instead of classical OCR

**Status:** Proposed
**Related weaknesses:** W2

**Context.** Source documents are Russian-language tabular lab forms from
Kazakhstani laboratories, photographed with a phone.

**Decision.** Vision-capable LLM with a strict JSON output schema. No Tesseract.

**Rationale.** Classical OCR loses table structure and mangles Cyrillic on
photographed forms. Structure is exactly what we need — the association between
analyte name, value, unit, and reference range is the payload.

**Known cost.** Non-deterministic. Hallucinates plausible numbers. Mitigated by
D-007, not eliminated.

---

## D-004 — PostgreSQL as the store

**Status:** Proposed
**Related questions:** Q7

**Context.** Requirement R4 is longitudinal queries per analyte per person
across years and laboratories.

**Decision.** PostgreSQL.

**Rationale.** Relational queries over time series; JSONB where structure is
genuinely variable; direct connection from Metabase/Grafana with no API layer.

**Known cost.** Operational surface for a four-person system. SQLite plus a
script might meet every requirement with less to maintain (Q7).

---

## D-005 — One row per analyte, not one row per document

**Status:** Proposed
**Related questions:** Q4

**Context.** This is the decision that comparable projects get wrong.
`KinAI-CareVault` stores results as `test_results TEXT` — a free-text summary
per document. Longitudinal tracking is then impossible.

**Decision.** `observations` table, one row per (document, analyte) pair, with
`value_num`, `unit`, and reference bounds as separate columns.

**Rationale.** Requirement R4 is unsatisfiable otherwise. Hemoglobin in March
2025 and March 2026 must be two comparable rows, not two paragraphs.

**Confidence.** High. This is the one decision we would defend hardest.

---

## D-006 — Reference ranges stored per observation, verbatim from the document

**Status:** Proposed
**Related weaknesses:** W4

**Context.** Reference ranges vary by laboratory, sex, and age. A child
evaluated against adult ranges shows false abnormalities.

**Decision.** Copy `ref_low`, `ref_high`, `ref_text` onto each observation
exactly as printed on that document.

**Rationale.** The lab's own range is the only range known to apply to that
specimen, that patient, that day.

**Unresolved.** `health-assistant` models ranges in a separate table keyed by
sex and age bounds. Our current position is that a global table is a *fallback*
for documents that print no range — but that risks two sources of truth (W4).
**This decision is not internally settled.**

---

## D-007 — Mandatory human confirmation before any database write

**Status:** Proposed
**Related weaknesses:** W3

**Context.** D-003 produces non-deterministic output. `KinAI-CareVault` writes
LLM output straight to PostgreSQL; its Telegram message is a notification, not
a gate.

**Decision.** No row reaches `observations` until a human confirms the parsed
values. `documents.confirmed_at` gates every read path.

**Rationale.** Wrong numbers that look right are worse than missing numbers.
The operator is the only available verification oracle.

**Known cost, and it is severe.** Confirming 15–20 values per document via chat
buttons is tedious. After ten documents the operator will plausibly start
tapping *confirm* without reading, at which point this decision is theatre
(W3). **We do not have a good answer and want one.**

---

## D-008 — Unrecognized analytes go to quarantine, never to observations

**Status:** Proposed
**Related weaknesses:** W1

**Context.** Analyte names vary across laboratories: `Гемоглобин`, `HGB`, `Hb`,
`Гемоглобин (HGB)`. Units vary too — cholesterol in mg/dL versus mmol/L differs
by a factor of 38.67.

**Decision.** An extracted analyte not present in the dictionary is written to
a `quarantine` table for manual mapping. It is never guessed into
`observations`.

**Rationale.** Silent best-guess mapping is how longitudinal data quietly rots.
The damage is invisible until a chart is already wrong.

---

## D-009 — Original images are the source of truth; the database is derived

**Status:** Proposed
**Related weaknesses:** W7

**Decision.** Every ingested image is retained permanently alongside the raw
LLM JSON response.

**Rationale.** Any extraction must be re-runnable. If a unit conversion factor
is found wrong in month eight, the correction path exists.

**Gap.** Retention makes re-extraction *possible*; we have designed no actual
migration or re-extraction procedure (W7).

---

## D-010 — Self-hosted on home hardware behind Tailscale, not on a public PaaS

**Status:** Proposed
**Related weaknesses:** W10

**Context.** The data concerns minors and is medically sensitive (N1). A public
PaaS was the initial hosting candidate.

**Decision.** Home server, Docker, Tailscale. No public endpoint.

**Rationale.** A public URL serving a family's medical records earns nothing
when the same stack runs at home on hardware already owned.

**Known cost.** Backup, uptime, and recovery become the operator's problem.
Also unresolved: this protects the storage layer, but D-003 may still send
images to a third-party API (W2).

---

## D-011 — Metabase or Grafana first; custom frontend deferred

**Status:** Proposed

**Decision.** Requirement R6 is met initially by pointing an off-the-shelf BI
tool at PostgreSQL. No Next.js, no mobile app, until data has accumulated.

**Rationale.** Which views matter is unknowable on an empty database. Frontend
work done now is likely to be discarded.

---

## D-012 — The system does not interpret results

**Status:** Proposed

**Decision.** Output is limited to values, trends, and an out-of-range flag
derived from the reference range printed on the document. No diagnostic
language, no suggested causes, no recommendations.

**Rationale.** A model that writes *"probable iron deficiency"* will eventually
be wrong, and will be believed because it sounds certain. This is a design
constraint (N4), not a legal disclaimer.

**Status note.** This is the one decision **not** open for revision. Reviewers
proposing interpretive features will be declined.

---

## D-013 — Analyte dictionary seeded from OpenHealth, extended manually

**Status:** Proposed
**Related weaknesses:** W1 | **Related questions:** Q2, Q5

**Context.** The dictionary is the highest-risk component (W1) and no
maintained open-source Russian-language analyte synonym dictionary was found.

**Decision.** Seed from the 312 analytes in
`OpenHealthForAll/open-health` → `src/lib/health-data/parser/schema.ts`
(canonical snake_case keys with synonyms in Zod `.describe()` strings),
translate to Russian, then extend against real Kazakhstani lab forms.

**Rationale.** 312 curated analytes with synonym hints is the best starting
point located. Building from zero wastes weeks.

**Open.** Whether to map to LOINC codes now, later, or never (Q5). Whether a
better seed source exists (Q2) — **this is the highest-value contribution a
reviewer could make.**

---

## Revision history

| Date | Change |
|---|---|
| 2026-08-09 | Log created. D-001 … D-013 recorded as `Proposed`. |
