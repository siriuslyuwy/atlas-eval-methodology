# Quality × Verification — splitting one field into two

**Symptom:** inter-rater agreement on the `tier` field was **50%** across 22 services × 3
judges. Coin-flip.

**Wrong diagnosis:** the judges are unreliable, or the tier definitions need tightening.

**Actual cause:** `tier` had two *orthogonal* dimensions compressed into one field, and the
judges were disagreeing about **which question they were answering**.

---

## The collapse

The old `tier` field could take values like `T1` / `T2` / `T3` — a **quality** band — but
also `pending` / `verified-fail` — a **verification status**. Those aren't points on one
scale. They're coordinates on two.

Any service that was high-quality but not yet paid-tested broke the field. A judge looking at
a service with excellent documentation, a real use case, and no purchase yet had to choose
between marking its quality (T1) or its status (pending), and different judges made
different reasonable choices.

**About half the measured disagreement was two judges answering different questions and
being scored as if they disagreed.** Not noise — an artifact of the schema.

## The split

**Axis 1 — `quality` (judgeable for free)**

| Band | Definition |
|---|---|
| **T1 buyer-ready** | Strong operability — self-description complete and internally consistent, a buyer can call it from the docs — *and* real value (not purely trivially-rebuildable, not a toy) |
| **T2 usable** | Works but unremarkable: real output, replaceable, or mediocre documentation |
| **T3 toy** | Purely deterministic transforms (hashing, UUIDs, slugs, format parsing), entertainment, or output with no objective truth value |

*T2/T3 boundary, pinned because it was the fuzziest:* does the output contain **external
real-world information**? Pure mechanical transformation of the input with no external data
is T3. Returns genuine external information, even if easily replaced, is T2.

**Axis 2 — `verification` (largely objective)**

| Value | Definition |
|---|---|
| **verified** | A real paid content-truth transaction exists **and** the content matched the claim. Determined from transaction data — not a judgment call. |
| **qualified-pending-paid** | Looks fine on free inspection; content never paid-verified. The large majority of the catalog. |
| **failed** | Bad signals visible for free (fallback, placeholder, shell, demo mode, dead), or paid and found empty. |

## Orthogonality, demonstrated

The two examples that make the point:

- A signed-attestation oracle: `quality: T1` + `verification: qualified-pending-paid` —
  top-tier quality, content never purchased.
- A financial time-series service returning `"API unavailable"`: `quality: T2` +
  `verification: failed` — free inspection settles it; no purchase needed.

Neither is expressible in one field without losing information.

**Result of the split: the false disagreement disappeared, without changing a single
judgment criterion.** Agreement moved from 50% to ~70%. The remaining 30% is real
disagreement about genuinely fuzzy boundaries — which is worth having, because it's now
*measurable* and points at the T1/T2 and T2/T3 edges specifically.

---

## Keeping the axes clean

The rule that keeps this from silently re-collapsing:

> **Verification never absorbs moat.** Verified means *paid transaction + response consistent
> with its own claim*. It does not ask whether the test exercised the hard cases, whether a
> bare model could substitute, or whether the capability is deep. Those are moat questions
> (→ [moat-decision-tree.md](moat-decision-tree.md)) — used for internal ranking, never
> published as a rating, never part of grading.

A third status exists specifically to protect the boundary:

- **`evidence-insufficient`** — **we** didn't test it properly (placeholder input, missing
  parameter, response not archived verbatim). Queued for re-test.
  **Strictly separate from `failed`**, which means the service returned something false.

Without that separation, a pipeline converts its own testing errors into published
accusations against third parties.

## A third axis, added later

Evidence **strength** turned out to be a fourth independent thing, and got its own field
rather than being folded into either axis — same lesson, applied preemptively:

`evidence_grade` A / B / C records *how hard the verification was pushed*
(→ [content-truth-input-design.md](../method-notes/content-truth-input-design.md)), and
**never overrides the verdict**. A grade-C verified service is still verified. A grade-A
failed service is still an avoid.

---

## Transferable version

- When inter-rater agreement is bad, check whether the **field** is well-formed before
  blaming the judges or the rubric. Ask whether two annotators could both be right.
- The tell: a field whose value set mixes *what kind of thing it is* with *how far along the
  process it is*.
- Splitting a field can raise agreement without changing any criterion — that's the signature
  of a schema problem rather than a judgment problem.
- Keep "how strongly do we know this" on its own axis, and never let it silently flip the
  finding.
