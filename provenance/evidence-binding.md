# Evidence Binding — six invariants

**Rule:** a verdict must be bound, at judgment time, to the specific call it was derived
from. Not reconstructed afterward by matching on domain and endpoint.

This was written after the gate caught two records **in the shipping paid product** where
the receipt and the goods came from two different calls.

---

## How the defect happened

The master record stored the verdict, the domain, and the endpoint — but never *which
captured call the verdict was based on*. The publishing pipeline therefore had to guess
which capture file belonged to which record, by matching endpoint strings.

Guessing works until it doesn't. Both ways of failing actually shipped:

**Case 1 — endpoint drift.** A record was filed under `GET /v1/web-extract`. The service's
own OpenAPI spec said that path was **POST**, so the probe returned `404 Cannot GET`. A
note on the record read *"path/method check pending"* — the doubt was recorded at the time
and never resolved. A later round tested a **different** endpoint on the same service,
got a clean 200 with 70 rows of real data, and marked it verified — without updating the
`endpoint` field. Publishing then matched on the stale endpoint and pulled the **404**.
Shipped record: transaction hash from the successful call, response body from the failed
one.

**Case 2 — inherited verdict.** A service was genuinely paid for and the payment is on
chain, but that capture was never archived. A re-test ten days later returned 404 with no
settlement, and *that* capture was archived. The verdict was never downgraded; the
justification simply read *"mirror of &lt;other domain&gt;"* — importing a conclusion from a
different service. The only evidence the record actually possessed was a 404.

Neither defect is visible by inspecting the published record. Both responses look fine.
The corruption is in the **selection step**, so any sanity check applied to the
already-selected payload passes.

---

## The six invariants

A record may carry `verdict: verified` only if all six hold. Enforced by a machine gate in
the build pipeline, not by review.

| | Invariant | What it stops |
|---|---|---|
| **V1** | The record carries an `evidence_ref` pointing at one specific raw capture file | Verdict with no provenance; publishing by guesswork |
| **V2** | That capture is HTTP 2xx | A failed call being used as proof of success |
| **V3** | The record's `tx` is confirmed on chain **and** moves USDC to the record's `payTo` | Never actually settled; recipient recorded wrong |
| **V4** | The capture's endpoint == the record's endpoint (`:param` templates match their substituted values) | Judging endpoint A, publishing endpoint B |
| **V5** | The record's `tx` == the capture's `tx` | Receipt and goods from two different calls |
| **V6** | With no successful capture of its own, a verdict may not cite another service | Borrowing someone else's success as your evidence |

### V6 is narrower than it looks

The word "mirror" in a justification is **not** the violation — several legitimate records
say it, and they each hold their own 2xx capture with a matching transaction. The
violation is the conjunction: **no evidence of its own** *and* **justification points at
another service**. Both conditions, or it isn't inherited.

The operational consequence: when one service is reachable at several domains, either pay
to test each domain separately, or publish only the one you tested. One test does not
underwrite two records — the same principle as *one transaction may not underwrite two
verdicts*.

---

## Three buckets, not two

Records that cannot be bound to a capture go to **`UNKNOWN`** — not to "false."

This distinction is the whole reason the bucket exists. When the invariants were first
applied retroactively, 9 records had no transaction recoverable from their evidence files
(the capture scripts of that era didn't record transaction hashes — the filenames still
carry a `notx` marker). Checked directly on chain: **9 of 9** were real, successful, and
matched their recorded recipient exactly. Not one was a defect.

> Using a missing evidence file to conclude the finding is false moves a record that
> belongs in *undetermined* into *known-false*. That is a fabricated negative, and it is
> the same class of error as a fabricated positive.

---

## Binding is automatic, not clerical

`evidence_ref` is written **by the paid-test script, at the moment it writes the capture**.
Not backfilled by a human afterward.

Existing records were backfilled once, automatically, and only where a transaction hit
**exactly one** 2xx capture with a matching endpoint. Everything ambiguous went to human
review. New judgments have no manual path — the binding happens or the record doesn't
qualify.

## This is a judgment gate, not a publishing gate

The distinction matters because it determines *where* the check goes.

The pipeline already had three sanity gates on the outbound payload — reject JSON error
bodies, reject HTML documents, reject responses whose text reads like an error. All three
passed both defective records, because both payloads were **well-formed and plausible**.
The error was upstream, in which capture got picked.

**A check on the selected artifact cannot catch a bad selection.** V5 caught these; no
amount of output validation would have.

## Transferable version

- Store the pointer to the evidence **with the judgment**, at judgment time. Reconstruction
  by join key is guessing with extra steps.
- Put the gate at the point of judgment, not the point of publication.
- Assert the receipt and the artifact came from the **same event** — this is the invariant
  people skip, and it fails silently.
- Keep a defensible *undetermined* bucket, and check it against an external source before
  ever collapsing it into "false."
