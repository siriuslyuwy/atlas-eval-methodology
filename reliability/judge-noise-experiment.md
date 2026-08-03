# Judge Noise Experiment

**Question:** the moat criterion was one sentence — *"could a coding-capable AI agent
rebuild an equivalent service in five minutes?"* It read as crisp. Was it reproducible?

**Answer:** no. And the failure mode was the one that voting cannot repair.

---

## Phase 1 — measure the drift

12 services × 5 independent judges, each judging cold against the one-sentence criterion.
No decision procedure, no worked examples — exactly how the criterion was actually being
applied at the time.

**Result: 10/12 unanimous, and ~33% systematic drift on the criterion's hard cases.**

The disagreement was not random. It was **bimodal**, and it pulled in two specific
directions:

- Services that **index public data behind heavy infrastructure** got pulled toward
  🟢 *can't-rebuild* — because judges were scoring the *effort to replicate* rather than
  the *exclusivity of the data*.
- Services requiring **multi-source ETL over public data** got pulled toward 🔴
  *trivially-rebuildable* — because "the data is public" swamped everything else.

## The finding that mattered

One service — a well-known market-data provider's paid tier — was scored 🟡 by **all five
judges**. The correct band is 🔴: the data it sells is available from free tiers and from
the exchanges directly, so the paid packaging was doing the work the data should have done.

That is the important result, and it is easy to miss. A unanimous wrong answer means:

> **Majority voting suppresses random noise. It does nothing about systematic bias when
> the judges share a model.** Adding judges to a systematically-biased panel buys
> confidence, not accuracy.

Any eval design that treats "5 judges agreed" as sufficient evidence is measuring
precision and reporting it as correctness.

## Phase 2 — replace the criterion, re-measure

The fix was not a better prompt or more judges. It was **collapsing the judgment space**:
the one-sentence criterion became a three-question decision tree with forced branches
(→ [moat-decision-tree.md](../rubrics/moat-decision-tree.md)), plus three explicit rules
targeting the exact drift directions Phase 1 exposed:

1. **Judge the data, not the packaging.** Free data wrapped in a "Pro" tier is still 🔴.
2. **Replication cost is not a moat.** Indexing public data can be arbitrarily expensive
   and the data is still public — caps at 🟡, never promotes to 🟢 on effort alone.
3. **🟢 is reserved for three things only:** real-world action, cryptographic attestation,
   or genuinely proprietary data outsiders cannot obtain. Everything else is 🟡 or 🔴.

Same 12 services, 3 judges, tree-guided.

| | Phase 1 (bare criterion, 5 judges) | Phase 2 (decision tree, 3 judges) |
|---|---|---|
| Unanimous agreement | 10 / 12 | **11 / 12** |
| Systematically drifted cases | 4 | **0** |

All four Phase-1 drift cases — including the unanimously-wrong one — landed in the
correct band under the tree. Agreement went up while the number of judges went *down*,
which is the signature of a criterion problem rather than a judge problem.

Generalization was then checked on a separate 22-service × 3-judge run: **80–86%**,
enough to apply at scale.

---

## What this changed downstream

- Every moat judgment records the **branch it took**. A verdict you can't trace to a
  branch can't be reviewed, only re-litigated.
- Any judgment feeding the published dataset uses **3–5 independent judges through the
  tree**, majority rules — voting is still worth having, it just isn't load-bearing.
- Because voting provably can't catch shared-model bias, a second mechanism was needed:
  human-labeled anchors, blind-mixed into every large re-judge run
  (→ [gold-standard-calibration.md](gold-standard-calibration.md)).

## Transferable version

1. **Measure inter-rater agreement before trusting any LLM-as-judge rubric.** A criterion
   that reads unambiguous to its author is not evidence of anything.
2. **Look at the shape of the disagreement, not just the rate.** Bimodal disagreement
   points at a criterion that is silently asking two questions.
3. **Unanimity is not correctness.** Design a check that can catch the whole panel being
   wrong together, or accept that you have no such check.
4. **Constrain the judgment space before adding judges.** A decision tree with forced
   branches was worth more than two extra judges, and cost less to run.
