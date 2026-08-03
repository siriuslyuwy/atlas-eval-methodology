# Record Schema

Every field exists because it answers a question the buyer would otherwise have to spend
money to answer. Fields that don't map to a decision were cut.

See [sample.json](sample.json) for three worked records.

---

## Field → decision

| Field | The buyer's question | Notes |
|---|---|---|
| `endpoint` | *Can I call it, and where?* | Verification binds **per endpoint**, never per service. Verifying `/price` says nothing about `/history` — price and recipient address are themselves per-endpoint properties. |
| `request` | *How exactly do I call it?* | The literal request that produced the captured response. Not documentation — the working recipe, so the buyer doesn't burn a payment discovering the shape. |
| `response` | *What do I actually get?* | Captured verbatim from a paid call. |
| `priceUsd` | *What does it cost?* | The advertised price. |
| `amountOnChain` | *Is the advertised price honest?* | On-chain amount actually paid, cross-checked against `priceUsd`. This field exists because a service advertised $0.10 and charged $0.11 — a discrepancy nothing else would have caught. |
| `payTo` | *Who receives the money?* | Cross-checked three ways: recorded recipient == on-chain recipient == the recipient in the payment challenge, character for character. |
| `tx` / `txUrl` | *Why should I believe any of this?* | The on-chain receipt. Don't trust it — check it. |
| `verdict` | *Usable, or avoid?* | See below. |
| `confidence` | *How solid is the transaction attribution?* | See below. |
| `evidence_grade` | *How hard was this pushed?* | A / B / C. **Strength, not direction.** Never overrides `verdict`. |
| `evidence_grade_basis` | *Which technique established it?* | Names the specific method, so the grade is auditable rather than asserted. |
| `tested` | *How current is this?* | Verification is a **snapshot with a date**, not a permanent property. |
| `recent30` / `buyers` | *Is anyone else actually using it?* | On-chain payment and buyer counts over 30 days. Demand signal only — deliberately **not** an input to any verdict. |
| `note` | *Anything I should know?* | Caveats: shared recipient address, price drift, re-test failure. |

## `verdict`

| Value | Meaning |
|---|---|
| `verified` | Paid, on-chain receipt exists, response matched the service's own claim. |
| `failed` | Paid, on-chain receipt exists, returned mock / empty / fabricated / off-claim content. **Published as an avoid finding.** |
| `evidence-insufficient` | **Our** input was too weak to decide. Not an adverse finding. Withheld from the product, queued for re-test. |

The third value is the one that keeps the dataset honest — without it, weak testing on our
side turns into published accusations about third parties.
(→ [content-truth-input-design.md](../method-notes/content-truth-input-design.md))

## `confidence` — transaction attribution strength

| Band | Basis | How to read it |
|---|---|---|
| `exact` | Response captured **and** a single transaction attributes cleanly — exclusive recipient address, or captured live at test time | Trust it |
| `shared` | Response and transaction exist, but the recipient address serves several services; the individual transaction is attributed **by amount** | Trust it; single-transaction attribution is approximate, and `note` says so |
| `partial` | Response exists, but no clean transaction, or the service failed on re-test | Treat as a lead, not a conclusion |
| `indexed` | Catalog metadata only, never tested | Reference only |

**Hard rule: `partial` and `indexed` records never carry a transaction hash** and never mix
into the verifiable set. Summary wording must match the actual distribution — no rounding a
`shared` up to an `exact`.

Attribution across a shared recipient address is done **by amount, never by call order**.
Call order looked reliable and produced mis-attributions.

---

## Two design decisions worth stating

**Adverse findings ship inside the same product, not in a separate list.** A verdict of
`failed` sits in the same catalog as `verified` — which is why the payload leads with a
`reading_guide` that tells any consumer, human or agent, to read `verdict` **before** acting.
A dataset that silently mixes "use this" and "avoid this" is actively dangerous to an
automated consumer.

**Weak evidence is published, not suppressed.** Two records openly carry grade C — "we only
checked transport." Dropping them would make the dataset look stronger and be less useful,
and it would break the property the whole thing rests on: every claim states how strongly it
is held.

## Access property

Everything in the verified set is **pure protocol** — pay and call, no registration, no
external API key. This isn't a policy choice; it falls out of the method. A service needing
an external key never returns a paid 200 in the first place, so it can't reach `verified`.
