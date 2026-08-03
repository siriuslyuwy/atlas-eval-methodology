# Atlas — Evaluation Methodology

How I built an evaluation system for a market of AI agent services where the
ground truth had to be **purchased**, one micropayment at a time.

This repository is the **methodology** behind [Atlas](https://402atlas.com): the
rubrics, the reliability experiments, the provenance gates, and the failure
taxonomy. It is not the product and it is not the harness source — see
[What is not here](#what-is-not-here).

---

## The problem

The x402 protocol (Coinbase's HTTP 402 payment standard) created a marketplace of
API services that AI agents pay for programmatically. Thousands of listings appeared.
Almost none of them were checked.

Every other index in this market ranks by **free probe** — can we get an HTTP 402
challenge back? That answers "is there a paywall," not "does the thing behind the
paywall deliver what it claims."

Atlas answers the second question the only way it can be answered: **buy the output
and check it.** 166 services paid-tested with real on-chain micropayments. Every
verdict carries a Base-chain transaction hash that anyone can independently verify.

The evaluation problem this creates is the interesting part:

- Ground truth costs money, so every test has to be **designed** before it is spent.
- The judge is an LLM, so the judge itself has to be **calibrated**.
- A verdict is worthless if you can't prove **which call it came from**.
- "Failed" is four different things, and conflating them manufactures false negatives.

---

## Results

| | |
|---|---|
| Services paid-tested (on-chain receipt) | **166** |
| → verified (response matched the service's own claim) | **153** |
| → failed / avoid (paid, returned mock, empty, or off-claim) | **13** |
| Evidence grade A (checked against external ground truth) | 101 |
| Evidence grade B (control-group / hard-coding puncture test) | 58 |
| Evidence grade C (transport only — flagged for re-test, not hidden) | 2 |

Numbers as of 2026-07-31. `evidence_grade` records verification **strength** and never
overrides the verdict — a grade-C verified service is still verified; a grade-A failed
service is still an avoid.

---

## What's actually in here

Read in this order if you only have ten minutes:

1. **[Judge noise experiment](reliability/judge-noise-experiment.md)** — 12 services ×
   5 independent judges. Measured ~33% systematic drift under a subjective criterion,
   and showed that **majority voting does not fix it** when the judges share a model.
   Replacing the criterion with a decision tree moved agreement from 10/12 to 11/12 and
   corrected all four systematically-misjudged cases.

2. **[Evidence binding](provenance/evidence-binding.md)** — six machine-checked
   invariants (V1–V6) that force every verdict to point at the specific captured call it
   came from. Written after the gate caught two records **in the shipping product** where
   the receipt and the payload came from two different calls.

3. **[Content-truth input design](method-notes/content-truth-input-design.md)** — four
   techniques for designing an input that a mock, a hard-coded constant, or an echo
   cannot survive. Paid tests are one-shot; a happy-path input wastes the money.

4. **[Failure attribution](method-notes/failure-attribution.md)** — the taxonomy that
   keeps "we couldn't pay" from being recorded as "the service is dead." Six failure
   classes, each with a detectable signal and a different disposition.

Then the rest:

- **[Service diligence SOP](sop/service-diligence-sop.md)** — the five-gate state
  machine and the two-phase (free / paid) structure the whole thing hangs on.
- **[Moat decision tree](rubrics/moat-decision-tree.md)** — replaced "could an AI rebuild
  this in five minutes?" after that criterion proved unreproducible.
- **[Quality × verification axes](rubrics/quality-verification-axes.md)** — why a single
  `tier` field scored 50% inter-rater agreement, and why splitting it into two orthogonal
  fields made most of the disagreement disappear.
- **[Gold-standard calibration](reliability/gold-standard-calibration.md)** — blind-mixed
  human-labeled anchors, because voting kills random noise and leaves systematic bias.
- **[Counting conventions](method-notes/counting-conventions.md)** — the same question
  answered 44.7% and 62.4% depending on a host-matching rule nobody had written down.
- **[Dataset sample + schema](dataset/)** — three redacted records and the field-by-field
  mapping from each field to the buyer decision it serves.

---

## Three ideas that generalize past this domain

**Convergence is a stopping rule, not a feeling.** The SOP was stress-tested against
deliberately unfamiliar service shapes until it stopped breaking. Structural defects per
round went 5 → 3 → 3 → 2, then two batches of real paid tests produced **zero** new
structural defects — which is what froze the version. Defect count per round is a cheap
proxy for "have I actually covered the space."

**Split the axes before you tune the rubric.** Low inter-rater agreement is usually read
as "the judges are bad" or "the criterion is too hard." Twice here it was neither: two
orthogonal things had been compressed into one field, and the judges were disagreeing
about *which question they were answering*. Splitting the field fixed the agreement
without touching a single judgment criterion.

**Absence of evidence goes in the third bucket.** Classify into known-present /
known-absent / **undetermined**, and defend the third bucket, because it is the one that
collapses under pressure. Concretely: 9 records had no retrievable evidence file. Treating
that as "unproven, therefore false" would have been wrong — checked on-chain, **9 of 9**
were real, successful, and matched their recorded recipient. The capture script of that
era simply hadn't recorded transaction hashes yet.

---

## What is not here

Deliberately excluded, not accidentally missing:

- **No harness source.** The payment client, the on-chain scanners, and the capture
  scripts stay private.
- **No keys, no wallet material, no environment files.** The audit wallet address is
  public by design — that is what makes the claims checkable — but nothing else is.
- **No client, buyer, or collaborator data.**
- **Adverse verdicts are anonymized.** Where a technique is illustrated by a service that
  failed, the service is `Service A`, `Service B`, and so on. The pattern is the
  transferable part; the defendant is not. Named findings live on 402atlas.com, attached
  to their on-chain evidence, where they belong.

Neutral and positive examples keep their real names, as do cases where the error being
illustrated was **mine**.

---

## Author

Wenyi Lyu — Los Angeles, CA
[402atlas.com](https://402atlas.com) · [wenyilab.com](https://wenyilab.com) ·
[linkedin.com/in/wenyilyu](https://linkedin.com/in/wenyilyu)
