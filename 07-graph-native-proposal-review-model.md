# Graph-Native Proposal / Review Model

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published format spec · **Version:** 1.0.1 · **As of:** 2026-08-07
**Implementation-free.** Describes the *model* of a graph-native code-review workflow — the proposal lifecycle, the review verbs, and the invariants they enforce. The store implementation, the safety-gate classifier, and the diff engine are **not** included.

---

## 0. What this is and why

Most code review lives in a forge (GitHub/GitLab): a pull request is a mutable
web object, and the review record — who approved, what was unresolved, why it
merged — is scattered across an API you do not own. This spec describes the
**graph-native** alternative used by the arrow-kanban fleet: a **proposal** is a
first-class node in the same typed graph as the work items, its review history is
**append-only structured data** (not prose in a comment box), and the merge
gate is a **checkable invariant**, not a human habit.

The point is auditability without trusting the forge: *"who approved this, what
blocked it, and did it actually land"* are all answerable by querying the graph,
and the load-bearing rules (a different reviewer than the author; no merge over
an unresolved objection) are enforced by the model rather than by convention.

This publishes the **model** — the lifecycle, verbs, and invariants. The engine
that computes a diff, the safety-gate classifier, and the storage backend stay
private.

## 1. The proposal node

A **proposal** (`PROP-<n>`, its own id namespace) is a node carrying: a source
branch, a base, a title/description, a status (§2), an ordered list of **review
comments** (each with an author, a body, and a `resolved`/`open` flag), and an
optional set of **safety-gate check** results (§4). It links to the work item it
delivers. Comments and status transitions are **append-only** — the history is
never rewritten, so the record of *how a change was reviewed* is permanent and
queryable alongside the item it changed.

## 2. Lifecycle

A proposal moves through a fixed set of states:

| State | Meaning |
|-------|---------|
| **Draft** | Created, not yet offered for review. |
| **Open** | Offered; awaiting a reviewer. |
| **Reviewing** | A reviewer has engaged (re-entered on a revise cycle). |
| **Approved** | A non-author reviewer approved; eligible to merge. |
| **Rejected** | Changes requested; the author fixes and re-enters via *revise*. |
| **Revised** | Re-offered after a rejection; returns to review. |
| **Merged** | Landed. (The state records the merge; transporting the commits is a separate act — see §5.) |
| **Closed** | Withdrawn without merging, with a resolution. |

The only transitions to `Approved` and `Merged` are gated by §3.

## 3. Invariants (the model's guarantees)

1. **Reviewer ≠ author.** A proposal is never approved by its own author. This
   is the single load-bearing rule: a second party vouches for every change.
2. **No merge over an open objection.** A proposal with any **unresolved** review
   comment cannot be approved. An objection is cleared only by an explicit
   *resolve* (§4), which is itself recorded — so "merged despite a concern" is
   structurally impossible, not merely discouraged.
3. **Approval precedes merge.** Merge is refused from any state but `Approved`.
4. **Append-only audit.** No verb rewrites history; a rejection, a revise, and a
   re-approval all remain in the record.

## 4. Verbs

The workflow is a small, closed verb set over the proposal node:

| Verb | Effect |
|------|--------|
| **create** | Mint a proposal from a source branch + base. |
| **view** / **list** | Read a proposal (with its comments + checks) / enumerate them. |
| **diff** | Render the change the proposal carries. |
| **comment** | Append a review comment (an objection defaults to `open`). |
| **review** `--approve` \| `--request-changes` | Record a verdict; `--approve` is refused by invariants 1–2. |
| **resolve** `--comment-id` | Mark one objection addressed (unblocks approval, invariant 2). |
| **revise** | Re-enter review after a rejection (anyone may). |
| **checks** | Show the safety-gate results (§5). Re-*running* gates is deliberately outside the verb set: it is client-side CI orchestration, not a graph mutation, so conformant implementations MAY offer it as tooling without it being part of the model. |
| **merge** | Land an `Approved` proposal (see §5 on transport). |
| **close** | Withdraw with a resolution. |

## 5. Two things this model deliberately separates

- **The merge *record* is not the commit *transport*.** Marking a proposal
  `Merged` updates the graph; it does **not** by itself move commits to the
  canonical branch. A conformant workflow verifies the commits actually landed
  (an ancestry check) before treating the item as done — otherwise "merged" in
  the graph can diverge from the code.
- **Safety gates are advisory inputs, not the approval.** A proposal may carry
  check results (a build/test/lint/domain classification); the model exposes them
  (**checks**) but the *human* invariants (§3) are what gate the merge. The
  gate classifier itself is not part of this spec.

## 6. What this publishes and what it withholds

**Publishes:** the proposal node shape, the lifecycle, the invariants, and the
verb set — enough to reimplement a graph-native review workflow with the same
auditability guarantees over any typed-item store (see
[01 — kanban board/item/relation format](01-kanban-board-item-relation-format.md)
for that store's shape; a proposal is a node in it).

**Withholds:** the diff/semantic-diff engine, the safety-gate classifier, the
storage/RDF backend, and any domain-specific check logic.

---

## 7. Conformance

A workflow is **model-conformant** iff a third party can falsify each of:

1. **Reviewer ≠ author.** No proposal reaches `Approved` on a verdict by its own
   author. *Falsify:* find an author-approved proposal.
2. **No merge over an open objection.** A proposal carrying any `open` review
   comment cannot be approved. *Falsify:* approve a proposal that has an
   unresolved comment.
3. **Approval precedes merge.** `merge` is refused from any state but `Approved`.
   *Falsify:* merge an `Open` or `Rejected` proposal.
4. **Append-only history.** A rejection, a revise, and a re-approval all remain in
   the record. *Falsify:* find a proposal whose earlier rejection was erased.
5. **Merge-record ≠ commit-transport.** A `Merged` status does not by itself prove
   the commits landed. *Falsify:* a `Merged` proposal whose commits are not an
   ancestor of the canonical branch, treated as done without an ancestry check.
