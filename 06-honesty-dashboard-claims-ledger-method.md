# Honesty Dashboard / Claims-Ledger — Method

**Specifications & Methods Commons — NuSy / Congruent Systems**
**License:** CC-BY-4.0 (`SPDX-License-Identifier: CC-BY-4.0`) · see [LICENSE](LICENSE) and [NOTICE](NOTICE.md)
**Status:** Published method · **Version:** 1.0 · **As of:** 2026-07-28
**Implementation-free — and withholds nothing.** This one is pure method: the discipline *is* the whole artifact.

---

## 0. What this is

A **claims ledger** (an "honesty dashboard") is a single public table where every
capability claim an organization makes is stated next to its **evidence**, its
**as-of date**, and an honest **maturity label**. It is the strongest form of a
credibility promise: a method anyone can run — including to hold *you*
accountable. The brand is honesty, so the dashboard *is* the product.

The rule that makes it work: **you publish your gaps.** If a cell says "nascent,"
it means *we measured it and it is not there yet* — not that we hid it.

---

## 1. The ledger row

Every public claim is one row:

| Column | What it holds |
|---|---|
| **Claim** | The capability, stated plainly. |
| **Number / status** | The measured value (or the qualitative status). |
| **Evidence** | A link to the on-disk result artifact that is the source of truth (not a citation to prose). |
| **As-of date** | When this number was last measured. |
| **Label** | `PROVEN` · `NASCENT` · `DEMO` (§2). |

No row exists without an evidence link and an as-of date. A claim with neither is
not ledger-ready — it is marketing.

---

## 2. The three maturity labels

| Label | Means | Rule |
|---|---|---|
| **PROVEN** | On disk, verifiable, gate-clean (the failure count for its safety/quality gate is 0). | Cite freely — the artifact backs it. |
| **NASCENT** | Measured and published honestly, **not** launch-ready. | Say so plainly; "nascent" = *we measured it and it is not there yet*. |
| **DEMO** | A showcase, **not** a deployed capability. | Label every showcase as a demo; never present a demo as production. |

The labels are load-bearing: mislabeling a DEMO as PROVEN, or hiding a NASCENT,
is the exact dishonesty the method exists to prevent.

---

## 3. As-of dates and re-sync

- **Every number carries an as-of date.** A number with no date is stale by
  default.
- **Re-sync every release.** The ledger is regenerated from the current evidence
  artifacts on each release; the as-of date moves forward only when the number is
  re-measured.
- **Supersede, don't overwrite silently.** When a number changes, record what
  superseded it and why (a circular or mis-gated earlier number is retired with a
  note, not quietly replaced).

---

## 4. The open-gap register

The dashboard has a dedicated section for **what is not there yet** — the gaps,
stated as plainly as the wins. Publishing the gaps is not a weakness in the
method; it is the method. An organization that lists its NASCENT items and its
open gaps is *more* credible than one that lists only PROVEN wins, because the
list is now falsifiable.

---

## 5. Reviewer ≠ author

The ledger is verified by someone other than the person who produced the numbers.
An author signing off on their own claims is exactly the failure mode the method
removes. The as-of date, the evidence link, and the label are all checkable by the
reviewer against the on-disk artifact.

---

## 6. Conformance — how a third party audits a claims ledger

A published claims ledger is **method-conformant** iff an auditor can confirm, by
construction:

1. **Every row has evidence + an as-of date.** *Falsify:* a claim with a number
   but no linked artifact, or no date.
2. **The evidence link resolves to an on-disk artifact** that actually reports the
   stated number. *Falsify:* a link to prose or to an artifact whose number
   differs from the row.
3. **The label matches the evidence.** A `PROVEN` row's artifact shows its gate
   clean; a `DEMO` is not presented as deployed. *Falsify:* a `PROVEN` row whose
   artifact shows a non-zero failure on its own gate.
4. **Gaps are published.** An open-gap / NASCENT section exists and is not empty
   when the organization has known gaps. *Falsify:* a dashboard of only wins from
   an organization with obvious unmet claims.
5. **As-of dates are current-per-release and superseded numbers are noted.**
   *Falsify:* a number whose as-of date predates a release that re-measured it, or
   a silently overwritten value.
6. **Reviewer ≠ author.** The sign-off is by a non-author. *Falsify:* a ledger
   whose only reviewer is its producer.

Passing this audit is the pitch: the claims are honest *because they are
falsifiable by anyone*.

---

*Published under CC-BY-4.0. Run it on us; run it on yourselves. That is the point.*
