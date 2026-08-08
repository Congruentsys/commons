# Hypothesis-Driven Development (HDD) — Methodology

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published method · **Version:** 1.0 · **As of:** 2026-07-28
**Implementation-free.** This is a *how-to* for a working discipline. It names no engine internals — the method is the whole of it.

---

## 0. What this is

**Hypothesis-Driven Development** is the outer loop that TDD/BDD leave out: TDD
proves *the code does what you wrote*; HDD proves *what you wrote is true*. When a
change makes an **empirical claim** — a coverage number, an accuracy, a latency, a
"reproduces X", a "scales to N" — HDD is the discipline that settles it with a
measurement instead of an assertion.

This method is released openly because the value is the discipline itself: a team
that adopts it — and never pays us — is the point. Nothing is withheld.

---

## 1. The classifier (apply at the start of every work item)

> **"Could a measurement change the answer?"**

- **No** → it is *plain engineering* (a refactor, a bug-fix, a metadata cleanup)
  or a *values/policy call* (naming, licensing, posture). Ship it through normal
  TDD/BDD. **No hypothesis required** — forcing one is the over-formalization
  failure mode.
- **Yes** → it is an *empirical question*. It needs a **Hypothesis**, a
  **Measure**, and an **Experiment** with results. The number does not live in a
  commit message or a report; it lives in the experiment record.

Most work is not an experiment, and that is expected. Rigor where it pays, speed
where it doesn't.

---

## 2. HDD vs TDD vs BDD

| Aspect | TDD | BDD | HDD |
|---|---|---|---|
| Unit of work | Function | Behavior | **Hypothesis** |
| Test | Unit test | Scenario | **Experiment** |
| Pass criteria | Assertion | Given/When/Then | **Quantitative target** |
| Output | Working code | Working feature | **Validated claim** |
| A negative result is… | a bug | a regression | **valid science** |

HDD is *research TDD*: it starts earlier (idea + literature) and ends later (a
validated claim, optionally a paper).

---

## 3. The critical feedback loop — only validated changes ship

```text
IDEA → HYPOTHESIS → EXPERIMENT (on a branch) → RESULTS
                                                 │
              VALIDATED → merge the branch → the improvement ships
              REFUTED   → do not merge; record the learning → new idea
              NEEDS-MORE-DATA → keep the experiment open
```

| Outcome | Action | Ships? |
|---|---|---|
| **VALIDATED** | Merge the branch | Yes — with evidence behind it |
| **REFUTED** | Don't merge; document the learning | No — but you learned |
| **NEEDS-MORE-DATA** | Extend the experiment | Not yet |

The discipline: **you do not merge a change you cannot show works.** A refuted
hypothesis is not a failure — it is a result.

---

## 4. The H → M → EXPR pattern

Three linked artifacts turn a claim into settled evidence:

1. **Hypothesis (H)** — the falsifiable claim, its quantitative target, and how it
   would be refuted. Format: `H{n}: <specific mechanism claim> — <target>`.
   Quality bar: **falsifiable · quantitative · specific (names the mechanism) ·
   scoped (one claim, not a compound)**.
2. **Measure (M)** — the metric(s) that settle it. A measure outlives any single
   experiment; it is tracked across versions.
3. **Experiment (EXPR)** — the runnable arm that produces the number: a
   pre-registered protocol (below), a run command, and a result that lands in a
   durable, cited location.

The three are *linked*, so anyone can traverse claim → metric → run → number.

---

## 5. The lifecycle

```text
Phase 0 DISCOVERY   idea → literature review → formalized hypothesis
Phase 1 DESIGN      experiment protocol + measures (pre-registered)
Phase 2 EXECUTION   run the experiment on the branch → collect data
Phase 3 ANALYSIS    compare the result to the pre-registered target
Phase 4 ITERATE/PUBLISH   refuted → refine → back to Phase 1 · validated → record/publish
```

**Phase 0 — Discovery.** Capture the raw question immediately (don't filter).
Survey prior work before formalizing (LLM-assisted review is a first-class tool,
captured with provenance). Then formalize a falsifiable, quantitative hypothesis.

**Phase 1 — Design (pre-register to prevent HARKing).** An experiment is a
*reproducible protocol* with these sections:

```markdown
# EXPR-{n}: Short title
## Purpose            one paragraph: what question does this answer?
## Pre-Registration   hypothesis · primary measure · target · analysis plan · LOCKED at <commit> on <date>
## Method             participants/materials · procedure · configuration
## Run Command        the exact command to reproduce
## Results            primary + secondary outcomes
## Data Location      where the result artifact lives
## Analysis           what the numbers mean
```

Pre-registration — locking the hypothesis, primary measure, target, and analysis
plan *before* collecting data — is what keeps the result honest (no hypothesizing
after results are known).

**Phase 2 — Execution.** Run on the feature branch that carries the change under
test, so the result is attributable to that change.

**Phase 3 — Analysis.** Compare to the *pre-registered* target. Report the status
as a finding: **VALIDATED / NOT-YET / REFUTED**.

**Phase 4 — Iterate or publish.** Refuted → refine and re-enter Phase 1.
Validated → the change merges and the result is recorded (optionally a paper).

---

## 6. Two-axis closure discipline

A validated (or refuted) hypothesis is *adjudicated on two orthogonal axes*:

- **Validation status** — VALIDATED / NOT-YET / REFUTED — decides **who** adjudicates.
- **Scope / durability** — narrow-implementation vs broad/standing — decides
  **what closure means**.

The test for who decides: *"could a measurement settle it?"* A cleanly
measurement-settled, narrow claim is closed on the evidence (an on-disk result +
an independent check, reviewer ≠ author). A **standing** claim — one the
architecture rests on — is never closed-and-forgotten: when validated it is
**promoted to a permanent regression gate**, not marked done. A values-laden or
strategic-pivot call stays with human authority. Mark keep-forever claims as
`standing` at filing time, so the routing is decided once, up front.

---

## 7. Evidence discipline (what makes a number real)

- **On-disk, not asserted.** Every empirical number traces to a committed result
  artifact — never a figure typed into a report. A number that exists only in a
  PR body is an *unfiled experiment*.
- **Provenance-bound.** The artifact pins the code that produced it (commit hash),
  when, and the run command — so it is reproducible and cannot be attributed to
  code that predates it.
- **Reviewer ≠ author.** The result is checked by someone other than its producer.
- **Traceable.** Claim → measure → experiment → artifact is a walkable chain.

---

## 8. Conformance — how a third party audits that you follow HDD

An organization is **following HDD** iff an auditor can confirm, by construction:

1. **Classifier applied.** Each work item is on record as empirical or not; no
   empirical claim shipped without an H/M/EXPR. *Falsify:* find a shipped
   coverage/accuracy/"reproduces" claim with no experiment behind it.
2. **Pre-registration precedes data.** Each experiment's hypothesis + target +
   analysis plan were locked at a commit that **precedes** its result artifact.
   *Falsify:* a result whose pre-registration commit post-dates the data.
3. **Only validated changes shipped on their evidence.** Each merged
   empirical change links a VALIDATED result; refuted ones did not ship as
   validated. *Falsify:* a merged "it improves X" with a refuted or absent result.
4. **Evidence is on-disk + provenance-bound + independently checked.** Every
   published number resolves to a committed, provenance-stamped artifact reviewed
   by a non-author. *Falsify:* a headline number with no artifact, or one checked
   only by its author.
5. **Standing claims are gates, not closed items.** Each architecture-critical
   validated claim is a live regression gate. *Falsify:* a load-bearing validated
   claim marked "done" with no standing check.

Passing this audit is the whole promise: the claims are *measured, reproducible,
and linked* — not asserted.

---

*Published under CC-BY-4.0. Adoption — by anyone, for any purpose — is the intent.*
