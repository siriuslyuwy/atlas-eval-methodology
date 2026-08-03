# Counting Conventions

**Trigger:** the same question — *what fraction of this market can't even be paid?* —
produced **44.7%** and **62.4%** from the same data, because a host-matching rule had never
been written down.

This file exists because a coverage percentage without a stated unit is not a weak number.
It is not a number.

---

## The unit problem

One market, four defensible ways to count it:

| Unit | Count |
|---|---|
| unique root domains | 849 |
| **catalog entries** | **1,931** |
| unique hostnames | 1,924 |
| endpoints | 23,250 |

**27.4× between the extremes.** Any claim of the form "we cover X%" is meaningless until the
unit is fixed.

## Three things that must be declared together

| | Decision | Consequence of skipping it |
|---|---|---|
| **① Unit** | root / entry / host / endpoint | Up to 27.4× swing |
| **② Membership** | denominator = *currently listed*, or *everything we ever touched*? | Historical baggage leaks into the numerator |
| **③ Host matching** | strict equality, or roll subdomains up to the root? | 44.7% vs 62.4% on the same question |

### ① Unit — fixed at catalog entry

Chosen because it is **what a newcomer actually sees**: the catalog shows one row per
service. It also matches the source file's own granularity, so no conversion is needed.

Endpoint counts are permitted when discussing "how many payable entry points exist," but
must be **explicitly labelled** — endpoints run an order of magnitude above entries, and
mixing them inflates by ~12×.

Two internal files use other units — one is endpoint-granularity, another is
root-domain-granularity. **Numbers from those files may not be added to or divided by
entry-unit numbers.** Stated on the files themselves, not just here.

### ② Membership — currently-listed only

Across the whole project, 821 unique hosts were touched. Of those:

- still listed today: **549**
- **delisted since**: **272**

Rule: any ratio presented to a newcomer uses **currently-listed** as the denominator.
Reason: they cannot encounter a delisted service today, so counting it in "how many broken
services will you hit" is inflation.

> **This produced an independent finding.** 201 of the 272 delisted entries — **74%** — had
> failed a probe. The market is cleaning up its own dead services. That is real evidence
> that the ecosystem stabilizes over time. Flagged as **single-timepoint**: it needs
> replication across several snapshots before it can be asserted.

### ③ Host matching — unresolved, and stated as such

| Rule | In catalog | Adjudicated | **Fails free probe** |
|---|---|---|---|
| strict (exact host match) | 364 | 304 | **44.7%** |
| loose (host or root matches) | 549 | 463 | **62.4%** |

**Both are wrong**, in opposite directions:

- **Strict under-matches** — the ledger contains malformed hosts missing their TLD, and
  treats `api.example.com` and `example.com` as unrelated.
- **Loose over-matches** — rolling up to the root merges `a.example.com` and
  `b.example.com` into one provider when they may not be.

**The only honest statement available: "between 44.7% and 62.4%." There is no point
value.**

Getting one requires work not yet done: clean the host field, then decide whether "one
service" means a host or a root — does a provider running five subdomains count once or five
times? — then recompute.

---

## What can and cannot be said

**Sayable now (as intervals):**

- "Four to six in ten listed services can't even be paid — not *bad*, **unreachable**: dead
  DNS, 404, 5xx, no paywall at all." *(Must carry the interval.)*
- "Of the ones that do take payment, roughly 85% deliver. The rest return mocks, fallbacks,
  zeros, or empty shells."
- "Tested in descending order of market presence." *(Selection rule is documented in the
  source file, so the ordering claim is checkable.)*

**Not sayable:**

- Any coverage percentage **without a declared unit**.
- **"60% unreachable"** as a point value — the range isn't resolved.
- Using *everything ever touched* (821) as the denominator for a newcomer-facing ratio; it
  contains 272 delisted entries.
- Arithmetic mixing endpoint-unit, root-unit, and entry-unit numbers.
- **"Broader coverage than any discovery layer."** False — two discovery layers index two to
  three orders of magnitude more. The correct positioning is narrower and defensible:

> **Not the broadest list. The only one where every entry was paid for and checked.**

## A near-miss worth recording

One internal file reports *"730 probed, only 74 dead — 10%."* That looks flatly
contradictory to the 44–62% figure, and it is tempting to quote because it is a cleaner
number.

It measures something else. Its population is **candidates already pre-screened for having
payment terms** — not the full catalog. Different denominator, different question.

> Two rates over different populations aren't in conflict, and aren't comparable. The bug is
> putting them in the same sentence.

---

## Transferable version

- Fix the unit, the membership rule, and the join rule **before** computing anything
  outward-facing. Put them in a file, not in someone's head.
- When a join rule is unresolved, **publish the interval**. A point value you can't defend is
  worse than a range you can.
- The denominator is where reporting fraud usually lives, including the accidental kind.
- Say what you are **not** best at, explicitly. It makes the narrower claim credible.
- Keep this as a **living document**. When the join rule resolves, come back and collapse the
  interval.
