# Findings Register

Every review finding, its triage outcome, and its effect on the decision log.

**Nothing has been reviewed yet. This register is empty by design.**

---

## Severity

| Level | Meaning |
|---|---|
| `critical` | Would produce silently wrong data, or leak sensitive data. Blocks implementation. |
| `major` | Would require substantial rework if discovered after building. Blocks the affected decision. |
| `minor` | Worth fixing, does not block. |
| `question` | Not a defect. A clarification or an unexamined assumption. |

## Status

| Status | Meaning |
|---|---|
| `Open` | Received, not yet triaged. |
| `Accepted` | Valid. The affected decision will be revised or superseded. |
| `Rejected` | Considered and declined. **Reasoning is recorded — a rejected finding is not a deleted one.** |
| `Duplicate` | Same substance as an earlier finding. Cross-referenced, because independent rediscovery raises confidence. |
| `Contested` | Two reviewers disagree. **Kept open deliberately.** These mark the real trade-offs. |

---

## Register

| ID | Severity | Affects | Summary | Source | Status | Outcome |
|---|---|---|---|---|---|---|
| — | — | — | *No findings received yet* | — | — | — |

---

## Triage procedure

1. A finding arrives as a GitHub Issue.
2. It is assigned an ID (`F-001`, `F-002`, …) and recorded above with the
   decision ID it affects.
3. Triage sets a status. `Accepted` findings cause the affected entry in
   [`DECISIONS.md`](DECISIONS.md) to move to `Superseded`, with a new decision
   recorded and the finding ID cited.
4. `Rejected` findings stay in the register with the reasoning. Future reviewers
   can then challenge the rejection rather than re-raising the point.
5. `Contested` findings are surfaced in the next revision of the audit brief as
   explicit open questions.

## Note on reviewer disagreement

We expect independent reviewers to contradict each other, particularly on
D-002 (n8n versus a plain script), D-004 (PostgreSQL versus SQLite), and D-007
(how much confirmation is enough before it becomes theatre).

Convergence across reviewers is evidence of a real defect. Divergence is
evidence of a real trade-off, and those are ours to decide rather than to
resolve by counting votes.
