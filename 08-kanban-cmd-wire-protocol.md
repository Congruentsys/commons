# `kanban.cmd.*` Wire Protocol

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published format spec · **Version:** 1.0 · **As of:** 2026-07-30
**Implementation-free.** Describes the *wire protocol* by which clients talk to a shared kanban server over a message bus — the subject scheme, the request/reply shape, the event stream, and the concurrency contract. The server, the store, and the transport library are **not** included.

---

## 0. What this is and why

A multi-agent fleet needs a **single source of truth** for its work board that
many clients mutate concurrently — without ID collisions, lost updates, or store
drift. This spec describes the wire protocol the arrow-kanban server exposes over
a NATS-style message bus: **request/reply commands** on `kanban.cmd.*` subjects
and a **durable event stream** on `kanban.event.*`, with a **single-writer**
concurrency contract that makes concurrent mutation safe by construction.

It is published so a third party can build an interoperable client (or an
alternative server) against the same contract. The wire is the interface; the
server internals are not.

## 1. Subjects

Two subject families, both under a configurable prefix (default `kanban`):

- **`kanban.cmd.<verb>`** — a **request/reply** command. A client publishes a
  request with a reply subject; the server executes the verb and replies once.
- **`kanban.event.<name>`** — a **durable, ordered event** published by the
  server after a state-changing command, captured by a work-queue/durable stream
  (subject filter `kanban.event.>`) so late or restarting subscribers can catch
  up. Events are the audit/replication feed, never the command channel.

The server subscribes `kanban.cmd.>` and captures `kanban.event.>`.

## 2. Request / reply

- **Encoding:** the request payload and the reply are **JSON** (UTF-8).
- **One reply per request.** The reply is either a success object (verb-specific
  shape) or a structured **error** object carrying a machine-readable code (e.g.
  `NOT_FOUND`, `CLAIM_CONFLICT`, `UPDATE_FAILED`) and a message. A client MUST
  distinguish the two by shape, not by transport success.
- **Idempotent reads, effecting writes.** Read verbs (§3) never mutate; write
  verbs mutate exactly once per accepted request.

## 3. The verb set

The command suffix (`<verb>`) selects the handler. The core set:

| Kind | Verbs |
|------|-------|
| **Read** | `list`, `show`, `board`, `query`, `roadmap`, `worklist`, `blocked`, `history`, `stats`, `export`, `validate`, `templates` |
| **Write** | `create`, `move`, `update`, `comment`, `rank`, `delete`, `ratify` |
| **Proposals** | the `pr.*` family (see [07 — graph-native proposal/review model](07-graph-native-proposal-review-model.md)) |

A conformant server MAY offer a subset; each verb it offers MUST honor §2 and
§4. Verb payload shapes reference the item/relation model in
[01 — kanban board/item/relation format](01-kanban-board-item-relation-format.md).

## 4. Concurrency contract — single-writer

The load-bearing guarantee: **the server applies commands one at a time against
its authoritative state** (a single-writer dispatch). This is what makes
concurrent multi-client mutation safe without client-side locking:

1. **Serialized effects.** Two writes never interleave; each observes the full
   effect of every write ordered before it.
2. **Deterministic arbitration.** Contended operations (e.g. two clients claiming
   the same item, or racing to comment) are ordered by the single writer, so a
   *claim-then-verify* protocol (write, then re-read to see who won) resolves
   races deterministically — the first accepted write wins, and every client
   converges on that outcome.
3. **No split-brain.** Because there is exactly one authoritative writer, clients
   never diverge into inconsistent local stores; a client that mutates a local
   copy without going through the server is outside the contract.

Clients that mutate MUST go through `kanban.cmd.*` (never a side channel), so the
single-writer invariant holds for the whole fleet.

## 5. Events

After an accepted write, the server publishes a `kanban.event.<name>` event to
the durable stream. Events let independent consumers (dashboards, sinks,
replicas) follow board changes in order and recover missed events on restart.
Events are **derived from** committed state — a consumer treats them as an audit
feed, not as commands, and never as the source of truth (which is the server's
state, §4).

## 6. What this publishes and what it withholds

**Publishes:** the subject scheme, the request/reply envelope and error-reporting
contract, the verb set, the single-writer concurrency guarantee, and the
event-stream shape — **the transport contract an interoperable client must
honour.**

**Not yet published — and you need it to interoperate fully:** the **per-verb
request payload and reply object shapes**, and a **closed error-code set** (the
codes named above are introduced with "e.g." and are not exhaustive). §3 defers
payload shapes to the item/relation model in
[01](01-kanban-board-item-relation-format.md), but 01 defines an item *row*, not a
wire *message* — so two clients written independently from this document today
would agree on subjects and could still disagree on field names.

Earlier revisions of this section claimed this spec published "enough to build an
interoperable client or an alternative conformant server." Against the list above
that was an overstatement, and it is withdrawn. Build against the transport
contract with confidence; treat payload field names as unspecified until they are
published here.

**Withholds:** the server implementation, the store/persistence layer, the
message-bus library binding, and any domain-specific verb logic.

---

## 7. Conformance

A server/client pair is **protocol-conformant** iff a third party can falsify each of:

1. **Subject scheme.** Commands arrive on `kanban.cmd.<verb>`; events on
   `kanban.event.<name>`. *Falsify:* a mutation accepted on a subject outside
   `kanban.cmd.*`.
2. **One reply per request; typed errors.** Every request gets exactly one reply,
   success- or error-shaped with a machine-readable code. *Falsify:* a mutating
   request that returns no reply, or an error indistinguishable from success by
   shape.
3. **Reads don't mutate.** A read verb (§3) leaves state unchanged. *Falsify:* a
   `list`/`show`/`query` that alters an item.
4. **Single-writer serialization.** Two concurrent writes never interleave; a
   claim-then-verify race resolves to exactly one winner every client agrees on.
   *Falsify:* two clients each observe themselves as the winner of one contended
   claim.
5. **Events derive from committed state.** Every `kanban.event.*` corresponds to
   an already-applied write, and no event drives a mutation. *Falsify:* a state
   change caused by consuming an event, or an event with no committed write behind
   it.
