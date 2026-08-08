# EvidenceEnvelope — Type-Shape Specification

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published type-shape spec · **Version:** 1.0 · **As of:** 2026-07-28
**Implementation-free.** Describes the *shape* of a type. The kernel that produces, promotes, or verifies an envelope is **not** included.

---

## 0. What this is

`EvidenceEnvelope` is the **universal producer output**: the structure every
evidence-producing component emits about a claim, and the structure a merge step
must **preserve**. This spec publishes the envelope's *field/type shape* so a
third party can produce and consume conformant envelopes. It publishes only the
**shape** — not the rules for when an envelope may be promoted to a stronger
authority, and not the verifier. Those are separate, withheld works (§5).

---

## 1. The type

```text
EvidenceEnvelope {
    claim:            Triple,                 // the claim this evidence bears on
    producer:         String,                 // the producer artifact id (crate/model/version)
    authority:        EvidenceAuthority,      // Candidate | Evidence  (see §2)
    score:            Option<TypedScore>,     // a typed score, if the producer emits one
    cited:            List<String>,           // cited rows / chunks / sources
    assumptions:      List<String>,           // assumptions the evidence rests on
    missing_evidence: List<String>,           // what is MISSING for a stronger answer
    snapshot_id:      Option<String>,         // the data snapshot this was computed against
}
```

| Field | Type | Required | Meaning |
|---|---|:--:|---|
| `claim` | Triple `(subject, predicate, object)` | yes | The proposition this envelope is evidence about. |
| `producer` | string | yes | Identifies what produced the evidence (for provenance). |
| `authority` | enum (§2) | yes | The strength the envelope carries. |
| `score` | optional TypedScore (§3) | no | Present when the producer emits a score; a pure abstainer omits it. |
| `cited` | list of string | no (may be empty) | The sources the evidence draws on. |
| `assumptions` | list of string | no | Assumptions the evidence depends on. |
| `missing_evidence` | list of string | no | The abstention payload — what is absent (§4). |
| `snapshot_id` | optional string | no | The data snapshot the evidence was computed against. |

---

## 2. EvidenceAuthority

```text
EvidenceAuthority = Candidate | Evidence
```

| Value | Meaning |
|---|---|
| `Candidate` | An unverified proposal — goes to ingest as a candidate. |
| `Evidence` | Backed by provenance and (optionally) calibration — still not a proof. |

**Structural property (part of the shape):** the envelope's authority is capped
at `Evidence`. There is deliberately **no `Proven` value** in this enum and no
conversion to one. If a system carries proof authority at all, that authority
lives in a **separate type, outside the envelope** — an envelope cannot represent
it. A conformant reimplementation MUST NOT add a "proven"/"verified" authority
value to this enum; doing so changes the type into a different one.

*(Why the cap exists — the promotion and verification semantics — is a separate,
withheld specification; see §5. This document publishes only that the cap is part
of the shape.)*

---

## 3. TypedScore

When present, `score` is a **typed** score, not a bare float:

```text
TypedScore {
    kind:               ScoreKind,   // what the number MEANS (e.g. posterior, classifier-prob)
    calibration_domain: String,      // the domain the number is calibrated on
    value:              Float,        // the scalar
}
```

**Structural property:** two `TypedScore`s combine only when their `kind` **and**
`calibration_domain` match; a cross-kind or cross-domain combination is an error,
not a silent average. Scores carry their meaning so disagreement stays visible
rather than being blended away. (The enumeration of `ScoreKind` values and the
combination algebra are producer-declared; the shape requirement is that the
three fields travel together and that incomparable scores refuse to combine.)

---

## 4. The abstention payload

`missing_evidence` is load-bearing, not decorative. When a producer cannot
answer, it does not fabricate — it emits an envelope (typically `Candidate`, no
`score`) whose `missing_evidence` names **what is absent**. A merge/compose step
must **hoist** `missing_evidence` (carry it up), never drop it: the reason an
answer is weak has to survive composition, or a downstream consumer cannot tell a
confident answer from an unmet data need.

---

## 5. Reconciliation & exclusions (honesty note)

- **`certifiability_class` is not an envelope field.** Planning notes gloss this
  type as carrying "provenance, certifiability_class, eval-ref." To be precise:
  the envelope's provenance is `producer` + `cited` + `assumptions` +
  `snapshot_id`; there is **no** `certifiability_class` or `eval_ref` field on
  `EvidenceEnvelope`. `certifiability_class` is a stamp on stored graph *triples*
  in the governed store (marking, e.g., machine-derived content), a **separate**
  concern from the envelope's own shape. This spec publishes the envelope as it
  actually is, not as the gloss describes it.
- **Withheld (separate works, not included here):** the kernel that produces and
  merges envelopes; the promotion/verification semantics that justify the §2
  authority cap; the sealed proof type that carries proof authority; and any
  never-fabricate guarantee's *definition and gate*. This document is the
  **shape**; the enforcement is not published.

---

## 6. Conformance

An implementation is **type-conformant** iff a third party can falsify each of:

1. **Field set.** An envelope carries exactly the §1 fields with the given types;
   `claim` is a triple; `authority` is present. *Falsify:* an envelope missing
   `missing_evidence` where a producer abstained.
2. **Authority domain.** `authority ∈ {Candidate, Evidence}` and nothing else.
   *Falsify:* an envelope with a "proven"/"verified" authority value.
3. **Score typing.** A present `score` carries `kind`, `calibration_domain`, and
   `value`; two scores with differing `kind`/`calibration_domain` refuse to
   combine. *Falsify:* combine a posterior with a classifier-probability and get
   a value.
4. **Abstention hoisting.** A compose step over envelopes preserves the union of
   the inputs' `missing_evidence`. *Falsify:* compose two envelopes and observe a
   dropped `missing_evidence` entry.
5. **No proof in the envelope.** No field or authority value represents verified
   proof. *Falsify:* find envelope-carried proof authority.

---

*Published under CC-BY-4.0. Reimplementation invited. The producing/verifying
kernel and any proof type are separate, non-included works.*
