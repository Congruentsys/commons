# Specifications & Methods Commons

**NuSy / Congruent Systems** · **License:** CC-BY-4.0 · **As of:** 2026-08-07

Between open code and closed code sits a third category: **openly published,
implementation-free specifications**, licensed CC-BY-4.0, that explicitly *invite*
reimplementation. The engine stays closed; the *formats* — where ecosystem
gravity and standards-power live — are shared. This directory is that commons.

> **Published.** These specs are live under CC-BY-4.0. They passed the FOSS-export
> gate described below — no closed vocabulary, every spec licensed, every spec
> carrying a falsifiable Conformance section — and were signed off for publication
> on 2026-08-06.
>
> **Reimplementation is the point.** These are implementation-free by construction:
> the formats are shared so that anyone can build against them, including people who
> never pay us. If you implement one, the Conformance section in each spec is the
> list you can falsify by construction — use it, and tell us where we were unclear.
>
> The reviewed source of record lives in our private source repository; this repository is
> the published copy. Corrections and questions are welcome as issues or PRs.

---

## The formats tranche

| # | Spec | What it publishes | What it withholds |
|---|---|---|---|
| 01 | [Kanban Board / Item / Relation Format](01-kanban-board-item-relation-format.md) | Item field set, board/type taxonomy, typed-relation vocabulary (domain/range + inverses), forward-only lifecycle FSM | The store engine, the NATS collaboration protocol, the governed backend |
| 02 | [Yurtle Format — Status & Spec](02-yurtle-format-status.md) | The markdown-carrying-RDF document format (v1.3) + its honest lifecycle status | The runtime graph engine; any layered knowledge taxonomy |
| 03 | [Conformance-Bundle Format](03-conformance-bundle-format.md) | The battery-manifest + signed-eval-artifact + bundle shape that makes a conformance claim auditable | The verifier and the system under test |
| 04 | [EvidenceEnvelope — Type Shape](04-evidence-envelope-type-shape.md) | The universal producer-output type shape (fields, authority domain, typed score, abstention payload) | The kernel that produces/promotes/verifies; the sealed proof type; the never-fabricate gate definition |

## The methods tranche

The methods **withhold nothing** — they are pure discipline, no engine to protect.
A method adopted by teams who never pay us is the mission succeeding.

| # | Method | What it publishes |
|---|---|---|
| 05 | [Hypothesis-Driven Development (HDD)](05-hdd-methodology.md) | The classifier ("could a measurement change the answer?"), the H→M→EXPR pattern, the Phase 0–4 lifecycle, pre-registration, and two-axis closure — as a runnable discipline |
| 06 | [Honesty Dashboard / Claims-Ledger](06-honesty-dashboard-claims-ledger-method.md) | The claims-ledger discipline: claim→evidence rows, as-of dates, proven/nascent/demo labels, the open-gap register, reviewer≠author — a method anyone can run to hold *us* accountable too |

## The kanban-core protocol tranche

Companion specs published alongside the **[arrow-kanban](https://github.com/hankh95/arrow-kanban)**
FOSS core — the graph-native kanban this project runs on. These open the review
model and collaboration protocol that spec 01 named as *withheld*: now that the
open core ships them, they are published here (implementation-free — the engines
stay private).

| # | Spec | What it publishes | What it withholds |
|---|---|---|---|
| 07 | [Graph-Native Proposal / Review Model](07-graph-native-proposal-review-model.md) | The proposal node, lifecycle, the invariants (reviewer≠author; no-merge-over-open-objection; merge-record ≠ commit-transport), and the verb set | The diff/semantic-diff engine, the safety-gate classifier, the storage/RDF backend |
| 08 | [`kanban.cmd.*` Wire Protocol](08-kanban-cmd-wire-protocol.md) | The `kanban.cmd.*` request/reply + error contract, the verb set, the single-writer concurrency guarantee, and the `kanban.event.*` durable stream | The server, the store/persistence, the message-bus library binding |

Each spec/method is **implementation-free** and carries a **Conformance** section:
a list a third party can falsify by construction. That is what distinguishes a
published spec from a marketing claim.

---

## What is deliberately NOT in this tranche

This is the **formats** tranche — the safe subset. It **excludes**, by design:

- **Concept-bearing specifications** — the never-fabricate semantics, the
  epistemic-mode contract, the refusal spec. Those carry the reasoning
  guarantees and are gated to a later tranche, not published here.
- **The COG manifest format** — held pending a marketplace ruling (the
  crown-jewel format).

The four specs here name **no** internal reasoning concept, **no** layered
knowledge taxonomy, and **no** plane/kernel/proof-internal vocabulary. That is
enforced mechanically — see the export gate.

---

## FOSS-export-gate compliance

Every artifact in this commons is prepared against the six-item FOSS-export gate.
For these documentation artifacts:

| # | Gate item | How it is satisfied here |
|---|---|---|
| 1 | **Builds from a clean clone; zero path deps** | Each spec is self-contained Markdown; the only cross-links are between the specs in this repository. No link reaches into closed source. |
| 2 | **No core-IP subtree, no closed vocabulary** | Enforced by the export gate in our private source repository — a lexical scan for the closed-concept token set (layered-knowledge tags, plane tags, kernel/proof-internal type names). RED blocks. Reviewer ≠ author confirms. |
| 3 | **No research/eval data; no board content** | The specs contain *format shapes* and neutral examples only — no eval numbers, no real board items (ids like `EXPR-0000` are illustrative). |
| 4 | **License scan** | CC-BY-4.0 header on every spec ([LICENSE](LICENSE), [NOTICE](NOTICE.md)); the gate script asserts the header is present. |
| 5 | **Manifest records the export** | This repository IS the export record: its git history is the manifest, and every change to a published spec is a reviewed commit here. |
| 6 | **Sign-off per export** | Publication is a deliberate, signed act rather than an automatic consequence of a merge. This tranche was signed off on 2026-08-06. |

**The gate itself runs in our private source repo, not here** — it scans the
pre-export tree, so it has nothing to run against in this repository. Earlier
revisions of this README printed `scripts/foss-commons-export-gate.sh` as though
you could run it from a clone; there is no `scripts/` directory here and never
was. That command is withdrawn.

Two of the three properties it asserts are checkable **right here, against this
clone**, and you should not take our word for them:

```sh
# every published spec carries the CC-BY-4.0 grant
for f in 0*.md; do printf '%s %s\n' "$(grep -c 'SPDX-License-Identifier: CC-BY-4.0' "$f")" "$f"; done

# every published spec has a Conformance section
for f in 0*.md; do printf '%s %s\n' "$(grep -cE '^#+ .*[Cc]onformance' "$f")" "$f"; done
```

Both print a non-zero count for all 8 specs. The third property — **no closed
vocabulary** — is a lexical scan against a token set we do not publish, so it
cannot be reproduced from this repository; it is asserted, not falsifiable here,
and is marked as such in row 2 of the table above.

---

## Ownership

The [board/item/relation format](01-kanban-board-item-relation-format.md) is the
**single owner** of that format for the commons. The kanban-extraction voyage's
cutover step references this document rather than re-publishing it — one spec,
one owner (see spec 01 §7).

---

*Published under CC-BY-4.0. Reimplementation of any format here is invited — it
is what a commons is for. The enforcing implementations are separate,
non-included works.*
