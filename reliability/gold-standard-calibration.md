# Gold-Standard Calibration

**The gap this fills:** multi-judge voting suppresses **random** noise. It does nothing about
**systematic** bias, because the judges share a model — so they lean together, and the vote
returns a confident, unanimous, wrong answer.

This isn't hypothetical here. It was measured: one service was misjudged by **all five**
judges (→ [judge-noise-experiment.md](judge-noise-experiment.md)). No amount of additional
judges from the same model would have caught it.

Catching that class of error requires an anchor **outside** the judge distribution. Human
labels are the cheapest one available.

---

## Three layers of defence

Each layer catches what the layer above it structurally cannot:

| Layer | Mechanism | Catches | Blind to |
|---|---|---|---|
| 1 | Decision tree with forced branches | Ambiguity in the criterion | Bias inside a correctly-followed branch |
| 2 | 3–5 independent judges, majority rules | Random per-judge variance | Shared-model systematic bias |
| 3 | **Gold-standard blind set** | Systematic bias, drift after model or prompt changes | Errors in the human labels themselves |

## How the blind set runs

On every large re-judging run, the gold-standard services are **mixed into the queue without
being marked**. The judges cannot tell which items are being scored.

Afterwards, compute the hit rate against the human labels:

- **≥ 90%** → the judge is healthy; accept the run.
- **Below that, or a specific criterion failing systematically** → automatic human review of
  that criterion. Do not ship the run.

The blind mixing is what makes it a measurement rather than a formality. A visible eval set
gets special handling, whether or not anyone intends it.

## Building the anchor set

**Selection (~15–20 services).** Cover every band at least twice — moat 🟢/🟡/🔴 crossed with
quality T1/T2/T3. Then deliberately include:

- **the cases previously judged wrong**, especially the unanimous one, and
- **known boundary cases** — the ones sitting exactly on the Q3a/Q3b line.

An anchor set of easy cases measures nothing. The cases where the judge already failed are
the ones worth spending human attention on.

**Labelling.** A human walks each service through the same decision tree and quality bands
the judges use, and writes the verdict plus a one-line reason.

The standard for those labels is worth stating precisely, because it's usually
misunderstood: the human label does not need to be **objectively correct**. It needs to be a
**consistent human-calibrated reference frame**. What's being measured is machine *drift
relative to a fixed point* — so stability of the reference matters more than its
metaphysical accuracy.

**Sealing.** Store service + label + reason + date. Blind-mix from then on.

**Maintenance.** Replace anchors whose services die or change materially. On a criteria
version bump, re-label the whole set by hand — an anchor set calibrated against retired
criteria measures nothing.

---

## Status

Mechanism specified and adopted. **The anchor set itself is not yet built** — it is the first
action item after v1.0, requiring a human labelling pass of roughly one to two hours.

Recorded here as designed-not-done rather than described as if it were running, which is the
same discipline the SOP's
[known-limits table](../sop/service-diligence-sop.md#known-limits-stated-rather-than-smoothed-over)
applies to everything else.

---

## Transferable version

- If your only reliability control is agreement among judges, you have **no** control on
  systematic bias. Voting measures precision; you are probably reporting it as accuracy.
- Anchor to something outside the judge distribution. Human labels are the usual answer, and
  a small set is enough.
- **Blind-mix the anchors into real runs.** A held-out set that the pipeline can identify
  will be treated differently.
- Stock the anchor set with your **known failures and boundary cases**, not a
  representative sample.
- Re-label by hand whenever the criteria version changes.
