# Designing an Input That Can Fail

When ground truth costs money, a test is one-shot. A happy-path input spends the money and
buys an ambiguous answer.

The mistake is subtle: the call succeeds, the response is well-formed, the schema matches —
and the result still cannot distinguish a working service from a mock. You have paid for a
200, not for evidence.

**Rule:** at least one input must land where a mock, a hard-coded constant, an echo, or a
fallback would **visibly break**.

---

## Four techniques

Each was derived from a real batch and each is recorded on the record as
`evidence_grade_basis`, so a reader can see *how strongly* a verdict was established, not
just what it was.

### ① Control group — known positive vs. known negative

Send an input that should trigger the behaviour and one that shouldn't. A service returning
a constant cannot produce the contrast.

*Worked example, with a twist worth keeping:* a sanctions-screening service was tested with
a historically-sanctioned address against a clean one. It returned **PASS** for the
historically-sanctioned address — which looks like a failure until you check the ground
truth: that address had been **removed from the sanctions list** by the regulator months
earlier. Returning PASS was correct, and it proved the service reads a **live** list rather
than a snapshot baked in at build time.

**Lesson: verify your own ground truth before scoring the service.** The most incriminating
result in the batch was the correct one.

### ② Known-answer reproduction

Take the input from the service's *own* documented example and check that the output
matches the output it claims. A service that can't reproduce its own advertised example
has either drifted or was never real.

### ③ Puncture the hard-coding — vary the input, demand the output vary

Change something that must change the answer. If the response is stable, it is baked in.

*Examples:* two different geographic coordinates against a weather service; a
known-ineligible address against an airdrop-eligibility service (must return *not
eligible*, not a generic success).

### ④ External ground-truth check

Verify a specific returned value against an independent source. This is the strongest grade
because it doesn't rely on the service's self-consistency at all.

*Examples:* a well-known user ID must resolve to that platform's known handle; a famous
wallet address must show its known creation year; a returned file's byte length must match
its `content-length`.

---

## Grading, not just verdicts

The four techniques map onto a published `evidence_grade`:

| Grade | Basis | Count |
|---|---|---|
| **A** | Checked against external ground truth — independently re-checkable | 101 |
| **B** | Control group or hard-coding puncture | 58 |
| **C** | Transport / happy-path only — **flagged for re-test** | 2 |

Two properties of this design are deliberate:

- **Grade never overrides verdict.** A grade-C verified service is still verified. A grade-A
  failed service is still an avoid. Strength of evidence and direction of finding are
  orthogonal, and collapsing them is the same mistake documented in
  [quality-verification-axes.md](../rubrics/quality-verification-axes.md).
- **Grade C is published, not hidden.** Two records openly say "we only checked transport."
  Suppressing them would make the dataset look stronger and be less useful.

---

## Claim-envelope: decide what you're testing before you pay

Before spending, extract the **claim envelope** — the boundary of what the service says it
does, from its own description, examples, and docs. Design the input to land *inside* that
envelope, at a point where a fake would break.

This exists because a re-labelling pass found that every `evidence-insufficient` record
failed for the same reason — **the input was never designed**:

- A slug-generation service tested with the input `"test"` → output `"test"`. Real
  slugifier or echo? Indistinguishable. The money is spent and the question is open.
- A lookup service sent the literal placeholder `:address` from the docs instead of a real
  address → error.
- An empty request body → the service's usage stub, not its product.

**None of these are the service's fault.** They are inputs that never reached a position
where truth and falsehood look different.

So the pipeline separates two outcomes that get conflated constantly:

- **`failed`** — we tested it properly and the service returned mock, fallback, empty, or
  off-claim content. *The service is the problem.*
- **`evidence-insufficient`** — our input was too weak to decide. *We are the problem.*
  Queued for re-test with a designed input. **Never published as an adverse finding.**

A pipeline without this distinction silently converts its own sloppiness into accusations.

### One boundary worth stating explicitly

The claim envelope decides **whether the service does what it says**. It does *not* decide
whether what it says is *impressive*, *hard*, or *hard to replace*. Those are moat
questions, and they are judged separately and never mixed into the verification verdict
(→ [quality-verification-axes.md](../rubrics/quality-verification-axes.md)).

The case that forced the rule: a language-detection service was tested with a Latin-script
input, returned a correct detection consistent with its own claim — and was initially
**held back** from verified on the grounds that the test hadn't exercised low-resource
languages, i.e. hadn't proven the service was *good*.

That reasoning is an asymmetry error. "It did what it claims" is an existential statement —
one clean observation settles it. "It is capable and hard to replace" is a universal
statement — no finite number of purchases can establish it. Verification asks only the
first question: **did we pay, and did the response match the claim?**

---

## Transferable version

- Write down the expected output **before** the run, and which technique makes the expected
  output falsifiable. Store it next to the result.
- Grade evidence strength as a **separate axis** from the finding, and publish the weak
  grades.
- Keep a distinct bucket for *our test was inadequate* and never let it drain into
  *the subject failed*.
- Check your own ground truth first — an anomalous result is at least as likely to be your
  reference data being stale as the subject being broken.
