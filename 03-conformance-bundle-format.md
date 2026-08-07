# Conformance-Bundle Format

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE-CC-BY-4.0.txt)
**Status:** Published format spec · **Version:** 1.0 · **As of:** 2026-07-28
**Implementation-free.** Describes the shape of a conformance bundle. The verifier that *runs* a battery and the engine under test are **not** included.

---

## 0. What this is and why

A **conformance bundle** is a self-describing, falsifiable evidence package for a
claim of the form *"system X conforms to specification S."* It lets a third party
**check the claim without trusting the claimant**: the bundle names the test
battery, pins the exact code that produced the numbers, and carries the numbers
with enough provenance to be re-run or refuted.

This is the "black-box" pattern: you publish *how a conformance claim is tested*
and *the evidence for a specific claim*, while the verifier implementation and
the system under test stay private. A spec without runnable evidence is a
to-do list; a number without provenance is an assertion. A conformance bundle is
the format that makes a conformance claim **auditable**.

The bundle is built from two parts — a **battery-manifest** (§1) and one or more
**signed-eval-artifacts** (§2) — combined into a **bundle** (§3).

---

## 1. Battery-manifest

A *battery* is a named, runnable set of checks that decides whether a system
meets a specification. Its manifest is the black-box description — enough to
re-run it, nothing about how the verifier is built.

```json
{
  "battery_id": "example-format-conformance",
  "tests_spec": "specs/commons/01-kanban-board-item-relation-format.md#6",
  "description": "Checks item shape, forward-only FSM, and typed-edge domain/range.",
  "runner": "example-conformance-runner --spec 01 --report out.json",
  "metrics": [
    { "name": "cases_total",   "type": "int",   "goal": "report" },
    { "name": "cases_passed",  "type": "int",   "goal": "== cases_total" },
    { "name": "coverage",      "type": "float", "goal": ">= 1.0" }
  ],
  "pass_condition": "cases_passed == cases_total && coverage >= 1.0"
}
```

| Field | Type | Meaning |
|---|---|---|
| `battery_id` | string | Stable battery identifier. |
| `tests_spec` | string | The spec (and section) this battery decides conformance to. |
| `description` | string | One line: what the battery checks. |
| `runner` | string | The exact command a third party runs to reproduce the metrics. |
| `metrics[]` | list | Each declared metric: `name`, `type`, and a `goal` (a report-only marker or a threshold expression). |
| `pass_condition` | string | A boolean expression over the metric names that defines "passes". |

The manifest declares **what** is measured and **the bar**; it says nothing about
the verifier's internals.

---

## 2. Signed-eval-artifact

A *signed-eval-artifact* is a single run's result: the metric values plus a
**provenance block** that pins the run to specific code and time. ("Signed" here
means *provenance-bound and reproducibility-checkable* — see §4 — not
cryptographically countersigned; a bundle MAY additionally carry a detached
signature.)

```json
{
  "cases_total": 42,
  "cases_passed": 42,
  "coverage": 1.0,
  "provenance": {
    "expr_id": "EXPR-0000",
    "git_sha": "26a6f39abff7e4c798b8c6ee57910a65a7b657f3",
    "run_command": "example-conformance-runner --spec 01 --report out.json",
    "ran_at": "2026-07-28T06:04:27+00:00",
    "ran_by": "example_conformance_battery"
  }
}
```

**Required provenance fields** (all five, all non-placeholder):

| Field | Meaning |
|---|---|
| `expr_id` | The experiment/record id this run belongs to. |
| `git_sha` | The full commit hash of the code that produced the metrics. |
| `run_command` | The command that was run (matches the manifest `runner`). |
| `ran_at` | ISO-8601 timestamp of the run. |
| `ran_by` | The battery/producer name. |

Top-level keys other than `provenance` are the **metric values**, keyed by the
`metrics[].name` of the battery-manifest.

---

## 3. The bundle

A **conformance bundle** binds a claim to its battery and its evidence:

```json
{
  "bundle_version": "1.0",
  "claim": "nusy-kanban reference store conforms to Kanban Board/Item/Relation Format §6",
  "spec_ref": "specs/commons/01-kanban-board-item-relation-format.md",
  "battery": { "...": "the §1 battery-manifest" },
  "artifacts": [ { "...": "one or more §2 signed-eval-artifacts" } ],
  "result": "PASS"
}
```

| Field | Meaning |
|---|---|
| `bundle_version` | This format's version. |
| `claim` | The exact conformance claim in words. |
| `spec_ref` | The published spec the claim is against. |
| `battery` | The embedded (or referenced) battery-manifest (§1). |
| `artifacts[]` | The signed-eval-artifacts (§2) that evidence the claim. |
| `result` | `PASS` \| `FAIL`, derived by evaluating `battery.pass_condition` over the artifacts' metrics. |

A `PASS` bundle whose artifacts do **not** satisfy `pass_condition` is malformed —
the `result` is derived, never asserted.

---

## 4. Provenance discipline (what makes an artifact "signed")

An artifact is **valid** iff a checker can confirm, mechanically:

1. **Well-formed provenance** — all five §2 fields present and non-placeholder
   (no empty string, no `"uncommitted"` sentinel).
2. **Fresh sha** — `git_sha` differs from the previously published artifact for
   the same battery (a copied-forward number is not a new measurement).
3. **Sha-contains-code** — `git_sha` actually contains the code that produced the
   metrics (the producing source is an ancestor-or-present at that commit), so
   the number cannot be attributed to a commit that predates the code.

These three checks are the "signature": they bind the number to a specific,
inspectable state of the world. They are checkable by a third party with only
`git` and the bundle — no verifier internals.

---

## 5. Conformance (of a bundle)

A bundle is **format-conformant** iff a third party can falsify each of:

1. **Structure.** `battery`, `artifacts`, `claim`, `spec_ref`, `result` are
   present; the battery has `battery_id`, `runner`, `metrics[]`, `pass_condition`.
   *Falsify:* a bundle with a `result` but no `pass_condition`.
2. **Metric agreement.** Every metric named in `pass_condition` appears in each
   artifact. *Falsify:* a `pass_condition` over a metric no artifact reports.
3. **Derived result.** Evaluating `pass_condition` over the artifacts yields
   exactly `result`. *Falsify:* a `PASS` whose metrics fail the condition.
4. **Provenance validity.** Every artifact passes the §4 checks. *Falsify:* an
   artifact whose `git_sha` predates the producing code, or reuses the prior sha.
5. **Reproducibility.** Running `battery.runner` at `git_sha` reproduces the
   artifact's metrics (within any declared tolerance). *Falsify:* re-run and get
   different numbers with no tolerance declared.

A conformant bundle is thus **self-verifying against its own claim** — the whole
point of publishing the format rather than the verifier.

---

## 6. What this spec deliberately excludes

- **The verifier** that runs a battery and the **system under test** — separate,
  non-included works.
- **The content of any specific battery's pass condition** for a proprietary
  guarantee — a producer may publish a bundle that references a private spec; the
  *bundle format* is open, the *battery's subject* may be closed.

---

*Published under CC-BY-4.0. Reimplementation invited.*
