# Kanban Board / Item / Relation Format

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published format spec · **Version:** 1.0 · **As of:** 2026-07-28
**Implementation-free.** This document describes a data format. It does not include the engine that reads or writes it. Independent reimplementation is invited.

---

## 0. What this is

A graph-native work-tracking format: **items** are typed nodes, **relations** are
typed directed edges, and every state change is an appended **status-history**
record. It is the format behind an Arrow-backed, git-versioned kanban for
agent+human fleets. This spec publishes the *shape* — the item field set, the
board/type taxonomy, the typed-relation vocabulary, and the lifecycle
state-machine — so a third party can produce a conformant board without the
reference engine.

The format names **no** domain concept and **no** internal reasoning concept: an
item is an `id`, a `title`, a `type`, a `status`, and a body; a relation is a
`(source, predicate, target)` triple. That domain-neutrality is a deliberate
property (see §6 Conformance).

---

## 1. The item

An item is a row with the following fields. Types are given as logical types
(the reference backend stores them as Apache Arrow columns; any equivalent
tabular or document store conforms).

| Field | Logical type | Req? | Meaning |
|---|---|:--:|---|
| `id` | string | yes | Stable identifier, `PREFIX-NNNN` (e.g. `EX-1234`). Prefix encodes type; number is globally monotonic. <!-- export-gate-allow: EX-1234 is a fabricated illustration of the PREFIX-NNNN shape, not a reference to any real item; an all-zeros form would obscure that the number is monotonic --> |
| `title` | string | yes | One-line human title. |
| `item_type` | string | yes | One of the type vocabulary (§2). |
| `status` | string | yes | A state from this type's lifecycle (§4). |
| `priority` | string | no | `low` \| `medium` \| `high` \| `critical`. |
| `created` | timestamp | yes | Creation time. |
| `assignee` | string | no | Responsible agent/person, or unset. |
| `board` | string | yes | `development` \| `research` (§3). |
| `tags` | `list<string>` | no | Free-form filter tags. |
| `related` | `list<string>` | no | Flat projection of `related` edges (§5) — a convenience column. |
| `depends_on` | `list<string>` | no | Flat projection of `dependsOn` edges (§5). |
| `body` | string | no | Markdown body (phases, acceptance criteria, notes). |
| `body_hash` | string | no | Content hash of `body` for change detection. |
| `deleted` | bool | yes | Soft-delete tombstone (rows are never hard-deleted). |
| `resolution` | string | no | Terminal-state reason (§4.3). |
| `closed_by` | string | no | Provenance of closure (e.g. a merged proposal id). |
| `updated_at` | timestamp | yes | Last-modified time. |
| `priority_rank` | int | no | Derived ordering key for ranked views. |

**Rules.**

- `id` is immutable once allocated; the number is monotonic across all types and
  both boards (one global counter), so ids never collide across boards.
- `deleted = true` is a tombstone, not a row removal — history is append-only.
- `related` / `depends_on` are **projections** of the typed relation graph (§5),
  written in the same operation that writes the edge; they are never a second
  source of truth.

---

## 2. Item-type vocabulary

Two boards partition the type vocabulary. Every type is generic
project/research vocabulary — none names a proprietary concept.

**Development board (7):**

| Type | Prefix | Meaning |
|---|---|---|
| Campaign | `CA` | Program grouping 2+ voyages under one arc. |
| Voyage | `VY` | Epic grouping 3–6 expeditions toward one goal. |
| Expedition | `EX` | A feature/multi-step unit of work with phases + DoD. |
| Chore | `CH` | Routine maintenance / tooling / cleanup. |
| Hazard | `HZ` | A risk or blocker with a mitigation plan. |
| Signal | `SG` | An observation/anomaly captured immediately. |
| Feature | `FT` | A user-facing capability with acceptance criteria. |

**Research board (6):**

| Type | Prefix | Meaning |
|---|---|---|
| Paper | `PAPER` | A research paper in progress or tracked. |
| Hypothesis | `H` | A testable claim; validated per experiment/version. |
| Experiment | `EXPR` | A concrete one-shot, version-bound test run. |
| Measure | `M` | A metric tracked across experiments/versions. |
| Idea | `IDEA` | A capture that may be promoted to a hypothesis. |
| Literature | `LIT` | A survey of external work. |

Proposals (code-review objects) use a separate `PROP-` namespace and are not
board items.

---

## 3. Boards

A **board** is a named partition with its own state list and WIP policy:

- `development` — states `backlog → planning → ready → in_progress → review → done`.
- `research` — default states `draft → active → complete → abandoned`, with
  per-type overrides (§4).

Both boards live in one store and share the one id counter; `board` on the item
selects the partition.

---

## 4. Lifecycle state-machine

### 4.1 Transitions are forward-only

States for a (board, type) form an **ordered list**. A transition `from → to` is
valid iff `index(to) > index(from)` — forward moves (including skips) are
allowed; backward moves are rejected. This is the single transition rule; there
is no per-pair transition table to maintain.

### 4.2 State lists

**Development (all dev types):** `backlog`, `planning`, `ready`, `in_progress`,
`review`, `done`.

**Research (per type):**

| Type | Ordered states |
|---|---|
| Hypothesis | `draft` → `active` → `retired` |
| Measure | `draft` → `active` → `retired` |
| Experiment | `planned` → `running` → `complete` → `abandoned` |
| Paper | `draft` → `outline` → `writing` → `review` → `complete` → `abandoned` |
| Idea | `captured` → `formalized` → `abandoned` |
| Literature | `draft` → `active` → `complete` |

(A type with no override uses the board default.)

### 4.3 Terminal states + resolution

Terminal states: `done`, `complete`, `abandoned`, `retired`. A move **into** a
terminal state MAY carry a `resolution` from a closed set:

`completed` · `superseded` · `wont_do` · `duplicate` · `obsolete` · `merged` · `refuted`

`resolution` is valid **only** on a terminal transition; a non-terminal target
with a resolution is rejected.

### 4.4 WIP limits

A board maps statuses to WIP categories and caps the count per category:

| Board | Category | Statuses | Default limit |
|---|---|---|---|
| development | `provisioning` | `backlog`, `planning`, `ready` | 50 |
| development | `underway` | `in_progress` | 4 |
| development | `approaching` | `review` | 3 |
| research | `active` | `active` | 5 |

A type may be **WIP-exempt** (the reference config exempts `voyage`), bypassing
the cap. Limits and exemptions are configuration, not hard-coded.

### 4.5 Status history

Every transition appends a record: `(run_id, item_id, from_status, to_status,
timestamp, by_agent, forced, reason)`. `forced = true` records a deliberate
WIP-limit override with a `reason`. History is append-only and is the audit
trail.

---

## 5. Typed-relation vocabulary

A relation is a directed edge stored as `(relation_id, source_id, target_id,
predicate, created_at, deleted)`. The `predicate` is drawn from a closed
vocabulary with enforced domain/range and declared inverses. **Only one
direction of an inverse pair is ever stored**; the other is derived.

| Predicate | Domain → Range | Inverse | Meaning |
|---|---|---|---|
| `related` | Item → Item | — | Informational link (any→any). |
| `dependsOn` | Item → Item | `blocks` | Source is blocked by target. |
| `blocks` | Item → Item | `dependsOn` | Source blocks target. |
| `parent` | Item → Item | — | Hierarchical containment. |
| `partOf` | Item → Item | `hasMember` | Source is a member of target grouping. |
| `hasMember` | Item → Item | `partOf` | Target is a member of source grouping. |
| `implements` | Expedition → Voyage | `spawns` | Expedition delivers toward a voyage. |
| `spawns` | Voyage → Expedition | `implements` | Voyage coordinates an expedition. |
| `tests` | Hypothesis → Paper | — | Hypothesis tested in a paper's context. |
| `validates` | Experiment → Hypothesis | — | Experiment produces evidence for/against. |
| `measures` | Measure → Experiment \| Hypothesis | — | Measure tracks an outcome. |

**Rules.**

- Domain/range are **enforced**: an edge whose endpoints violate the declared
  domain/range is rejected, and a rejected edge rejects the whole write (no
  half-related item).
- `related` and `dependsOn` also populate the flat item columns (§1) as a
  same-operation projection.
- The vocabulary is **data-driven**: it is loaded from an ontology document (an
  OWL/Turtle file declaring each predicate as an `owl:ObjectProperty` with
  `rdfs:domain` / `rdfs:range` / `owl:inverseOf`). Adding a predicate is a
  data edit, not a code change. A conformant loader is **fail-closed**: a
  malformed vocabulary document falls back to a compiled strict set rather than
  silently opening the vocabulary.

**The normative vocabulary is the table in this section.** A conformant
implementation is built from §5 as written here — the predicate list, with each
predicate's domain, range and inverse, is complete and reimplementable from this
document alone.

An implementation will typically *hold* that vocabulary as an OWL/Turtle document
so it can be data-driven (above), but **no such document is published here.**
Earlier revisions of this spec said one was "published alongside this spec"; that
was never true — no `.ttl`/`.owl`/`.rdf` file has existed in this repository at
any commit. The promise is withdrawn rather than left standing: §5's table is the
authority, and it needs no companion file to be complete.

---

## 6. Conformance

An implementation is **conformant** with this format iff a third party can
falsify each of the following by construction:

1. **Item shape.** Every item carries the required fields of §1 with the given
   logical types; `id` is immutable and its number is globally monotonic across
   both boards. *Falsify:* create two items and observe a shared or
   board-scoped-only id counter.
2. **Type/board partition.** Every `item_type` is in the §2 vocabulary and its
   `board` matches §3. *Falsify:* place a research type on the development board.
3. **Forward-only FSM.** A backward transition (per §4.1/§4.2 ordering) is
   rejected; a forward transition (incl. skip) is accepted. *Falsify:* move
   `review → in_progress` and observe acceptance.
4. **Resolution gate.** A `resolution` outside the §4.3 set, or on a
   non-terminal target, is rejected. *Falsify:* set `resolution=completed` on a
   move to `in_progress`.
5. **Typed edges.** An edge violating a predicate's declared domain/range (§5)
   is rejected and no partial write occurs; an inverse pair stores exactly one
   direction. *Falsify:* store both `dependsOn` and its `blocks` inverse for one
   pair and observe two rows.
6. **Append-only history.** Every accepted transition appends one status-history
   record (§4.5); no record is mutated or removed. *Falsify:* mutate a prior
   record in place.
7. **Domain-neutrality.** The format, its type vocabulary, and its relation
   vocabulary name no concept outside generic project/research tracking.
   *Falsify:* find a required field or predicate that encodes a domain-specific
   or reasoning-internal concept.

**Conformance to §5 is checked against §5's table**, which is normative and
self-contained. No reference ontology document accompanies this spec — see the
note at the end of §5. An implementation is free to encode that table as
OWL/Turtle and check against its own copy; nothing here depends on ours.

---

## 7. Ownership note (single source)

This is the canonical board/item/relation format spec for the NuSy commons. The
kanban-extraction voyage's cutover step (its "companion spec publication") does
**not** re-publish this format — it **references this document** as the single
owner, so there is exactly one spec, not two.

---

*Published under CC-BY-4.0. Reimplementation invited. The reference engine
(store, NATS collaboration protocol, governed backend) is a separate,
non-included work.*
