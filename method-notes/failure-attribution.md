# Failure Attribution — six ways to fail, six dispositions

**Rule:** never record a bare "failed." Parse the error semantics first and assign the
failure to whoever actually owns it.

The reason is asymmetric cost. In this system, a false negative — recording a working
service as dead — is worse than a miss, because it becomes a **published accusation** and
it removes the service from the retest queue, so the error never self-corrects.

Most of these classes look identical from the outside: no content came back. They require
completely different responses.

---

| Failure class | Detectable signal | Whose fault | Disposition |
|---|---|---|---|
| **Our tooling can't pay** | `No scheme registered for x402 version: N` | **Ours** — client doesn't implement that payment scheme | Register the scheme, re-test. **Never counted against the service.** |
| **Non-compliant settlement** | `Failed to settle payment: 200` — a settlement sub-step returns 200 but the body isn't a valid settlement receipt, so the whole settle fails and no transaction exists | Service's protocol implementation | Mark `settle-broken`. Retry, or try a different facilitator. A service defect — **not death**. |
| **Missing EIP-712 token domain** | `EIP-712 domain parameters (name, version) are required` — the challenge omits the token's `name`/`version` | Service's protocol implementation | Mark `missing-eip712-domain`. A standards-compliant client **cannot construct the payment authorization**, so no buyer can pay. Hard blocker on operability. |
| **Actually dead** | DNS failure · 404 · 5xx · no challenge at all | Service | Failed at gate 1. Write `status=stale` back to the candidate pool so it isn't re-selected next round. |
| **Testnet-only** | Challenge is well-formed but `network` is a test chain, with the test-network token contract | Service — demo deployment only | Neither our limitation nor death. Mark `testnet-only`. **No adverse verdict**, and not counted as a production service. Re-test if it reaches mainnet. |
| **Upstream dependency failed (resellers)** | The audited endpoint itself settles fine, but the third-party API it resells is dead or has been absorbed — payment succeeds and the content comes back empty or wrong | Upstream, not the audited service's own protocol layer | Mark `reseller + upstream-dependency-risk`. **Liveness must extend from depth-1 (the endpoint) to depth-2 (what it depends on).** Do not endorse as verified. |

A seventh entry is really ours: **multi-step asynchronous payment**. Some services don't use
single-shot challenge-response — they issue an intent ID, then require *transfer →
`POST /confirm` → retry with an intent header*. Skip a step and the retry still returns 402,
which looks exactly like a dead paywall. It isn't; **the transaction settles before the
content call**, so the receipt isn't in the final response at all. Detect the intent/confirm
pattern at probe time and orchestrate all three steps.

---

## The rule underneath all six

> **HTTP 200 ≠ payment succeeded. Require the on-chain transaction.**

This is where paid testing earns its cost. Three distinct fakes return a clean 200 and pass
any free-probe index:

- a **demo mode** that serves sample data to unpaid callers,
- a paywall that **doesn't actually enforce** and says so in the response,
- a request where the payment header **never went through** but content came back anyway.

All three look like healthy paid services to anyone checking status codes. None of them
produced a transaction. No transaction means whatever you're holding is not the paid
product — and the correct verdict is `fake-paywall`, not `verified`.

---

## Why the taxonomy pays for itself

Three of the six classes — our tooling, testnet-only, upstream dependency — are cases where
the naive pipeline records **"service dead"** and is **wrong**. Two of the remaining three
are service defects that are still not death, and are worth reporting differently because a
buyer can route around a settlement bug in a way they cannot route around an absence.

Collapsing the six into one boolean would have produced a dataset whose false-negative rate
was invisible, uncorrectable, and pointed at third parties.

## Transferable version

- Parse the error, don't count it. `retry_failed += 1` throws away the only information you
  have.
- Separate **subject failed** from **instrument failed** at the point of measurement. Once
  it's written to the record, the distinction is gone.
- When your false negatives become public claims about someone else, the taxonomy stops
  being hygiene and becomes the main control.
