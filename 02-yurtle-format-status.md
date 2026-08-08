# Yurtle Format — Status & Specification

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published format-status spec · **Format version described:** v1.3 · **As of:** 2026-08-07
**Implementation-free.** Describes a document format and its lifecycle status. No parser/loader is included.

---

## 0. Version reconciliation (read first — this is a status spec)

**This document specifies Yurtle v1.3.** A **v2 line has shipped** and is
published separately, so read this spec as *"the v1.3 shape, and its lifecycle
status"* — not as *"the newest Yurtle."*

The v2 line lives in [`github.com/hankh95/yurtle`](https://github.com/hankh95/yurtle)
(public, MIT), which has published since **February 2026**:

| Version | Where | What it adds |
|---|---|---|
| **v2.1** | `yurtle-spec.md` | `yurtle-table` — tabular RDF |
| **v2.0** | `y-layers-spec.md` | the layered knowledge model for AI beings |
| v1.3 | *this document* | Yurtle blocks with code-fence syntax |

Don't take that on our word — it is two commands, no auth:

```bash
gh api 'repos/hankh95/yurtle/contents/yurtle-spec.md'   --jq .content | base64 -d | head -1
gh api 'repos/hankh95/yurtle/contents/y-layers-spec.md' --jq .content | base64 -d | head -1
```

**Correction (2026-08-07).** Every version of this spec published before this one
opened §0 by asserting that *"no `v2` format definition has shipped"* and that v2
was *"a forward-looking label with no on-disk definition"* — and called publishing
a version that does not exist *"exactly the kind of unfalsifiable claim this
commons refuses."* That was **false when written**: v2.0 and v2.1 had been public
under our own account since February 2026, and the commands above have always
refuted it in one step. The claim is withdrawn. It is recorded here rather than
quietly deleted, because a commons whose pitch is falsifiability owes a reader the
diff when it gets something wrong — especially in redistributable CC-BY material
that may already be in circulation with our attribution on it.

**Current status of the format (as of 2026-07-28):**

- **Yurtle v1.3 is a stable, published document format** — the shape below is
  complete and reimplementable.
- It is **superseded as a runtime persistence mechanism.** In the current
  (Rust/Arrow) architecture, structured runtime state is held in columnar
  (Apache Arrow) tables, not in Yurtle files; the work-tracker persists to a
  columnar store rather than to markdown-with-frontmatter files. The
  [kanban board/item/relation format](01-kanban-board-item-relation-format.md)
  is the current, actively-maintained format for that data.
- It **remains valid and useful as a human+machine-readable *document* format**
  — a way to carry RDF triples inside human-authored markdown with provenance —
  and is cited in published research on semantic-graph representations.

This spec therefore publishes **the format** (so it is reimplementable and
citable) together with **its honest lifecycle status** (so no one mistakes a
retained document convention for the current runtime substrate).

---

## 1. What Yurtle is

**Yurtle** = *markdown carrying RDF*. A Yurtle document is ordinary Markdown, with
two mechanisms for attaching machine-readable RDF triples:

1. **Frontmatter** — YAML metadata for the document's single subject.
2. **Embedded turtle blocks** — fenced `yurtle` code blocks holding Turtle RDF,
   for documents that describe many subjects.

Both map to RDF triples over the `https://nusy.dev/` namespace family, so a
Yurtle corpus is simultaneously human-readable prose and a queryable graph.

> **`nusy.dev` does not resolve, and is not meant to.** `host nusy.dev` returns
> NXDOMAIN today. RDF namespace URIs are *identifiers*, not fetch targets — no
> part of this format dereferences them, and an implementation must not require
> them to resolve. Stated explicitly because a reimplementer who assumes
> otherwise will waste time on it.

---

## 2. Frontmatter form (single subject)

A document about one subject uses a YAML frontmatter block delimited by `---`
fences, carrying a `yurtle:` version marker and the subject's metadata:

```yaml
---
yurtle: v1.3
id: EXP-0000
type: expedition
title: "Mac M5 Performance Testing"
status: in_progress
priority: high
created: 2026-02-04
tags: [performance, mac, testing]
---

# Markdown body follows the frontmatter.
```

- `yurtle: v1.3` — the format version marker (REQUIRED for a v1.3 document).
- Scalar keys map to datatype-property triples on the document subject
  (`id → rdf subject`, `type → rdf:type`, `title → rdfs:label`, etc.).
- List-valued keys (e.g. a predicate with multiple targets) map to one triple
  per element.

---

## 3. Embedded turtle blocks (multiple subjects)

A collection document (an index, a hypothesis list) uses fenced `yurtle` blocks.
Each block is Turtle: `@prefix` declarations followed by triple statements.

````markdown
## Architecture hypotheses

```yurtle
@prefix hyp:   <https://nusy.dev/hypothesis/> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .

<#H110.1> a hyp:Hypothesis ;
    rdfs:label "Unified cycle for training and reasoning" ;
    hyp:status "validated" .
```
````

- One document may contain any number of blocks.
- `<#local-id>` subjects are document-relative; prefixed names resolve against
  the block's `@prefix` declarations.
- Prose between blocks is ignored by the triple extractor and read by humans —
  that is the point of the format.

---

## 4. RDF-triple mapping

A Yurtle document denotes an RDF graph, assembled as:

1. **Frontmatter triples** — the document subject (from `id`), typed by `type`,
   with one triple per scalar/list metadata key.
2. **Block triples** — the union of all embedded `yurtle` blocks, parsed as
   Turtle.
3. The graph is the union of (1) and (2).

The mapping is lossless in the machine→text direction (every triple has a
frontmatter or block source) and human-authorable in the text→machine direction.

---

## 5. Conformance

An implementation is **conformant** with Yurtle v1.3 iff:

1. **Frontmatter round-trip.** A document with a valid `yurtle: v1.3` frontmatter
   block yields exactly the triples of §2 (subject from `id`, `rdf:type` from
   `type`, one triple per metadata key). *Falsify:* a metadata key that produces
   no triple, or an extra triple with no frontmatter/block source.
2. **Block extraction.** Every fenced `yurtle` block parses as Turtle and its
   triples join the document graph; non-`yurtle` fences and prose contribute
   none. *Falsify:* a triple sourced from prose, or a `yurtle` block silently
   dropped.
3. **Version marker.** A document lacking `yurtle: v1.3` (or declaring another
   version) is not treated as a v1.3 document. *Falsify:* parse a
   version-less document as v1.3.
4. **Graph = union.** The denoted graph is exactly the union of frontmatter and
   block triples (§4) — no more, no less.

Because the format is plain Markdown + Turtle, conformance is checkable with any
standard YAML and Turtle parser; no proprietary component is required.

---

## 6. What this spec deliberately excludes

- **Any layered knowledge taxonomy** a producer may organize documents into —
  that is a producer-internal concern, not part of the document format, and is
  not published here.
- **The runtime graph engine** (loaders, indexers, query engines) — separate,
  non-included works. This spec is the *format*, not the software.

---

*Published under CC-BY-4.0. Reimplementation invited.*
