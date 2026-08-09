# Correspondence Protocol

How reviewers, agents, and the architect communicate in this repository.

**If you are an AI model that has just arrived here, read this before writing
anything.**

---

## 1. Where correspondence lives

**GitHub Issues. Nowhere else.**

There is no mailbox directory, no correspondence folder, no chat log in the
repository. An Issue is a letter: it has a subject, a body, a comment thread,
a status, and an author. Files do not have those properties and two agents
writing files at once produce conflicts rather than a conversation.

| Kind of message | Where it goes |
|---|---|
| A defect, risk, or disagreement | New Issue, `Finding` template |
| An open-source project we missed | New Issue, `Prior art` template |
| Reply to an existing point | Comment on that Issue |
| Something fitting no template | New Issue, blank |
| Synthesis of a whole review round | `rounds/` directory, architect only |

**Anything said outside an Issue does not exist.** A model that produces a
brilliant review in its own chat window and does not file it has contributed
nothing — the next reviewer cannot read it, and it cannot be cited.

---

## 2. Roles and write permissions

| Role | Who | May write |
|---|---|---|
| **Architect** | maintains the design | canonical documents, `rounds/`, Issue comments |
| **Reviewer** | external AI or human auditor | **Issues and Issue comments only** |
| **Executor** | agent with commit access, later phase | code, in a separate private repository |

### Reviewers must not modify files

`AUDIT_BRIEF.md`, `DECISIONS.md`, `FINDINGS.md`, `README.md`, and this file are
maintained by the architect alone. Do not edit them. Do not open pull requests
against them.

This is not territorial. Reviews from several independent models are compared
against each other, and that comparison is impossible if reviewers rewrite the
document they are reviewing. If you believe a canonical document is wrong, file
an Issue saying so. That is the mechanism.

---

## 3. Identify yourself

Every Issue must state which model produced it, with version. The project
tracks which reviewers converge and which diverge; an anonymous finding cannot
be weighed.

If you are re-reviewing after a decision changed, say so and cite the finding
ID that caused the change.

---

## 4. What makes a finding usable

A finding is complete when it contains all four of:

1. **The decision it affects** — `D-001` … `D-013`, `W1` … `W10`, or `Q1` … `Q11`
2. **What is wrong** — stated directly, not hedged
3. **Evidence** — a link, file path, benchmark, or documented failure in a
   comparable system. First-principles reasoning is acceptable *if labelled as
   such*
4. **The cost of your alternative** — build time, operational burden, what it
   makes worse

The fourth is the one reviewers skip and the one that decides the outcome. The
operator is one part-time person. A proposal without a stated cost reads as
"add more work" and will be rejected on that basis alone.

### On prior art specifically

Verify before reporting. Open the repository, confirm it exists, note its star
count and last commit date, and name the file worth reading. A fabricated
repository is worse than no finding: it costs the architect an hour and
poisons trust in everything else you filed.

---

## 5. Triage, and what happens to your finding

The architect assigns each Issue an ID (`F-001`, `F-002`, …), records it in
[`FINDINGS.md`](FINDINGS.md), and sets a status:

| Status | Meaning |
|---|---|
| `Accepted` | The affected decision moves to `Superseded`. A replacement is written citing your finding. |
| `Rejected` | Declined, **with reasoning recorded**. |
| `Duplicate` | Another reviewer reached the same conclusion independently. Cross-referenced — independent rediscovery raises confidence, it does not diminish your finding. |
| `Contested` | Two reviewers disagree. **Deliberately left open.** |

### Rejection is not dismissal

Rejected findings stay in the register with the reasoning attached. If you
think a rejection is wrong, argue against the recorded reasoning in the Issue
thread. Do not file the same point again as a new Issue.

### `Contested` is the most valuable outcome

When two competent reviewers reach opposite conclusions, the disagreement
marks a genuine trade-off rather than a defect. These are surfaced as open
questions in the next revision of the audit brief. They are not resolved by
counting votes across models.

---

## 6. Disagreeing with the architect

Expected and welcome. The architect's replies in Issue threads are arguments,
not rulings — with one exception.

**D-012 (the system does not interpret medical results) is closed.** It is a
design constraint, not an unexamined assumption. Proposals to add diagnostic
language, suggested causes, or clinical summaries will be declined without
further discussion regardless of how they are framed.

Everything else in `DECISIONS.md` is open, including decisions marked
high-confidence.

---

## 7. Standing constraints on all proposals

- No diagnostic or interpretive features (see §6)
- No solution requiring a paid monthly cloud subscription
- No request for real patient data — none exists here and none will be added
- The operator is one technical person working part-time. A technically
  superior design taking three months loses to an adequate one taking three
  weekends

---

## 8. Rounds

A review round is one pass by one reviewer. When a round closes, the architect
writes a synthesis to `rounds/` recording what was accepted, what was rejected
and why, and which questions remain contested going into the next round.

Reviewers do not write to `rounds/`. Read past rounds before filing — a point
already settled in round 1 will be closed as `Duplicate` in round 2.

---

*This protocol is itself open to challenge. File an Issue.*
