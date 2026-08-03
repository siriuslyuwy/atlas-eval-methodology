# Service Diligence SOP

The state machine everything else hangs on. Version 1.0, frozen 2026-06-09 after four
rounds of adversarial stress-testing and two batches of real paid tests.

---

## Scope declaration (read this first — it constrains everything below)

**① This is a product investigation, not a quality review.**
What gets verified: the service exists, the paywall is real, it can be called, and what
comes back is the kind of thing it says it sells. **Not** whether it is *good*. Quality is
the buyer's subjective call; this pipeline produces objective facts.

The analogy: we check whether the kitchen can produce a dish and whether the dish is
edible. We do not rate the cooking.

**② Facts, not recommendations.** Output is: does it connect, is there a moat, is it
verified, what does it cost, where is the transaction. *Which one to buy* is the reader's
decision.

**③ The hard definition of `verified`:**

> An **endpoint** is verified if and only if we actually paid for it (with an on-chain
> content-truth transaction) **and** the returned content matched the service's own claim.

Three constraints packed into that sentence, each learned the hard way:

- **Never tested ≠ verified.** Untested candidates max out at `qualified`.
- **Verified binds to an endpoint, not a service.** Verifying `/price` says nothing about
  `/history` — the recipient address and the price are themselves per-endpoint.
- **Verified carries a date.** It is a snapshot, not a permanent property. Detected drift
  demotes it back to pending re-verification.

---

## Five gates

```
Gate 1    Reachable          probe returns a 402 challenge              free
Gate 2    Settles            real payment + on-chain transaction        PAID
Gate 2.5  Paywall enforced?  does it serve content without payment?     ← fake-paywall
Gate 3    Content is real    paid response isn't empty / echo / mock    PAID — the core
Gate 4    Buyer-operable     can a buyer call it from available docs?   free + test
Gate 5    Moat               could a buyer route around it entirely?    judgment
```

Most indexes in this market stop after gate 1.

## Two phases — the paid/free split is the architecture

```
PHASE ONE · free screening  → produces a candidate profile
  gate 1 reachable → gate 4 operable → quality band → moat tree → identity check
  ↓ passing services are marked `qualified` (candidate, unpaid) — NOT verified

PHASE TWO · paid verification  → the only entrance to `verified`
  gate 2 settle (transaction required) → gate 2.5 enforcement → gate 3 content-truth
  ├─ matches its claim → VERIFIED (dated, endpoint-scoped)
  └─ empty / mock / off-claim → FAILED (published as an avoid finding)
```

Everything decidable for free is decided for free. Money is spent only where the free phase
genuinely cannot resolve the question — and gate 2's decision point is explicit about it:

- **Don't pay** when a free judgment is already available: obvious toys; a free equivalent
  exists on the same domain that can be cross-checked; the self-description and on-chain
  record already agree.
- **Do pay** when the truth of the response is genuinely undetermined: possible stub, possible
  mock, or "the parameters have to be right before you can tell."

**Payment discipline:** anything over $1 needs separate authorization. Anything with a real
side effect — placing an order, sending a message, making a call — needs separate
authorization. Nothing with a genuinely harmful side effect is ever paid-tested at all. The
signing key is never handed to an agent; agents run the free phases and the judgment phases
only.

---

## Gate 2.5 — the paywall might be theatre

Added after three of four stress-test services returned **HTTP 200 with no transaction**.
Three distinct mechanisms, all invisible to a status-code check:

- free tier serves **demo data** to unpaid callers,
- the payment header **never actually settled** and content came back anyway,
- the service **announces it isn't enforcing** and returns a placeholder.

> **HTTP 200 ≠ payment succeeded. No transaction means what you're holding is not the paid
> product.** Verdict: `fake-paywall`.

## Gate 4 — read the instructions before declaring it broken

Before judging a response empty or broken, call it the way the service says to: the
challenge `description` and output schema, the `/.well-known/x402` discovery document, the
catalog entry.

Four outcomes:

1. Instructions exist and following them works → genuinely operable.
2. Instructions exist and following them still fails → the service has a problem.
3. **No obtainable instructions** and it returns empty or unstable → `buyer-unoperable`.
   Excluded from verified — a buyer can't call it either, so it has no value to them.
4. No instructions but it works with no parameters → usable, flagged "undocumented."

> **Empty ≠ broken.** Rule out "we ordered wrong" first — wrong region, invalid ID, missing
> parameter, wrong deployment.

The case that produced this gate: a transit service queried for one city returned empty. Its
discovery document showed it covers a **different** city; queried correctly, it returned
real live data. It was one judgment away from being published as dead.

The attribution is what makes case 3 defensible: **the menu is the restaurant's job.** No
obtainable instructions is the service's defect — because the buyer hits the same wall. That
is a legitimate basis for an adverse finding. "We couldn't guess the right input" is not.

---

## Gates 3 and 5 are independent — and that's the point

A worked example that separates them: a trading-calendar service returned genuinely
generated content — real volatility figures blended with astrological fortune-telling.

- **Gate 3: pass.** It really is generating per-request, not serving a mock.
- **Gate 5: 🔴.** Zero objective value; an AI can produce equivalent output directly.

**Real output ≠ valuable output.** A pipeline that collapses these two questions will either
publish astrology as high-value or reject a functioning service for being unimpressive.

## Non-deterministic services

For LLM-backed and generative services, output differs every call and the content-truth
techniques cannot establish "matches its claim" in the usual sense. These are verified only
for **path authenticity** — it genuinely routes to a real model and genuinely generates —
and annotated `content: open (path genuine, quality not assessed)`. Which is scope
declaration ① applied consistently, rather than an exception to it.

---

## Convergence — how the SOP knew to stop

Stress-tested against deliberately unfamiliar service shapes, each round selecting forms no
previous round had touched: IPFS file delivery, in-game purchase, account top-up gateway,
agent-to-agent conversation, DePIN physical sensors, self-declared reseller, multi-step
asynchronous payment.

| Round | New structural defects | Previously-fixed criteria violated |
|---|---|---|
| 1 | 5 | — |
| 2 | 3 | 0 |
| 3 | 3 | 0 |
| 4 | 2 | 0 |
| Paid batch ×2 (10 calls, 8 transactions) | **0** | 0 |

Two things to read here. Defects per round decayed 5 → 3 → 3 → 2, and — more informative —
**no criterion, once fixed, was ever violated again.** That is what distinguishes converging
from merely running out of ideas.

**Stopping rule: two consecutive rounds with no new structural defect.** The paid batches
provided it under real money, which is when the version was frozen.

**Unfreezing:** only on a new *structural* defect. Isolated edge cases go to a backlog and do
not move the SOP. Criterion changes are a minor version; changing the phase structure or the
definition of `verified` is a major one.

## Known limits, stated rather than smoothed over

| Limit | Status |
|---|---|
| Quality-band agreement ~70% (moat ~80%); T1/T2 and T2/T3 boundaries still fuzzy | Usable with known edges; monitored against the gold-standard set |
| Systematic judge bias | Mechanism built (blind-mixed anchors); anchor set is the outstanding action |
| Reproducibility of the paid segment — only 10 sampled calls | Not yet established |
| Single-purchase representativeness — a service could be good once and poor usually | Not addressed. Would need multi-sample purchasing |
| Periodic re-checking | Direction only (drift triggers re-verification) |
| Identity verification reaches domain/official-endorsement depth only | Shallow by design |
