# Moat Decision Tree

Replaces the criterion *"could a coding-capable AI rebuild this in five minutes?"*, which
measured as unreproducible — ~33% systematic drift, and one case all five judges got wrong
together (→ [judge-noise-experiment.md](../reliability/judge-noise-experiment.md)).

**What is being judged:** whether a buyer could obtain an **equivalent result** on their own
using AI and code. Judge the data and the capability. Not the vendor's brand, not its tier
naming.

---

```
Q1  Does it deliver a real-world action?
    (phone call, SMS, physical execution, an actual order placed)
      yes → 🟢  [Q1-action]

Q2  Is the core value an independently verifiable cryptographic attestation?
      (Ed25519-signed receipt, notarization, verifiable randomness)
      yes → 🟢  [Q2-attestation]

Q3  If the buyer got an equivalent result themselves, where would the data come from?

    (a) directly from a free public source (public API, web page, chain RPC),
        with a stateless thin call                          → 🔴  [Q3a-free]

    (b) only via continuously-running infrastructure
        (self-built index, full-chain scanning, anti-bot handling,
         multi-source ETL and normalization, paid data source,
         resold frontier LLM, account requirement)          → 🟡  [Q3b-infra]

    (c) from a proprietary aggregate the service exclusively holds
        and outsiders simply cannot obtain
        (exclusive reputation / risk / compliance graph)     → 🟢  [Q3c-proprietary]
```

Every judgment records **which branch it took**. A verdict without a branch can't be
reviewed, only argued about again.

---

## Three rules that kill the drift

These target the exact failure directions the noise experiment exposed. They are not
general advice — each one was written against a measured error.

**1. Judge the data, not the packaging.** Free data sold as a "Pro" tier is 🔴. The
canonical case: a market-data service's paid tier scored 🟡 by all five judges, when the
same data is available from exchanges and free tiers. The brand did the work the data
should have done.

**2. Replication cost is not a moat.** Indexing public data can be arbitrarily expensive —
full-chain scans, multi-source ETL — and the data is **still public**, so anyone with
infrastructure can replicate it. **Caps at 🟡. Never promoted to 🟢 for effort alone.**
Two full-chain indexers were being scored 🟢 purely for how hard they were to build.

**3. 🟢 is reserved for exactly three things:** real-world action, cryptographic
attestation, or genuinely proprietary data outsiders cannot get. Everything else is 🟡 or
🔴. No fourth category, no exceptions on impressiveness.

## Q3a / Q3b boundary

Real-time streams and anything requiring continuous polling or indexing of public data —
live transit feeds, leaderboard polling, time-series capture — go to **Q3b (🟡)**.

The data is public, but *continuous ingestion + parsing + geospatial or aggregate
computation* is standing infrastructure, not a stateless thin call. This was the single
fuzziest boundary in practice and is now pinned by explicit examples.

## Proprietary at the source ≠ proprietary at the endpoint

The subtlest failure mode, and the reason brand recognition can't be trusted as a signal.

A DePIN weather service is backed by thousands of physical stations with proof-of-location —
the underlying infrastructure is unambiguously 🟢, un-rebuildable. But the endpoint exposes
*current conditions by latitude and longitude*, and that output is **field-for-field
indistinguishable** from free weather APIs. A buyer receiving that JSON cannot tell whether
it came from the nearest proprietary station or from a free fallback.

So the moat question has to be asked about **the specific output**, not the company behind
it: does this response carry fields only the proprietary source could produce — station ID,
distance, quality-of-data, location proof? If not, a 🟢 brand may be shipping a 🔴
substitutable payload.

## Consensus requirements

Single moat judgments carry roughly a 1-in-5 outlier rate, concentrated on boundary cases.
Any judgment that enters the published dataset uses **3–5 independent judges through the
tree**, majority rules.

Voting is necessary and **not sufficient** — it suppresses random noise and leaves shared-model
bias intact, which is why the gold-standard anchors exist
(→ [gold-standard-calibration.md](../reliability/gold-standard-calibration.md)).

---

## One deliberate omission

**Moat never enters the verification verdict.** Whether a service is hard to replace has
nothing to do with whether it did what it claimed. Moat is used for internal ranking only,
is not published as a rating, and is not part of any grading decision.

The rule exists because it was broken once: a service was held back from `verified` on the
grounds that the test hadn't exercised its hardest capability — importing a moat question
into a verification decision. See
[content-truth-input-design.md](../method-notes/content-truth-input-design.md) for why that
asymmetry is unwinnable.
