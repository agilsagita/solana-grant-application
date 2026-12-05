# Developer Tooling Grant Proposal

**Solana Foundation — Application**

Project / Tool Name: **Solana Validator Health Monitor**
Date: 5 December 2026

---

## 1. Applicant Information

**Project / Tool Name**
Solana Validator Health Monitor

**Applicant / Organization**
Agil Bayu Sagita — PT Semesta Multitekno Indonesia

**Primary Contact**
Agil Bayu Sagita — agilbayusagita@gmail.com — GitHub: agilsagita

**Total Amount Requested (USD)**
$3,000

**Relevant Experience & Track Record**

I operate production network monitoring for a living. As founder of PT Semesta Multitekno Indonesia I run
an internet service provider across Banyuwangi, Bali and Palembang: MikroTik RouterOS, ZTE GPON OLT,
WireGuard tunnels, and a home-grown anomaly-detection daemon that polls every 30 seconds and reports to
four operations groups four times a day. That system has one non-negotiable rule: zero false positives. An
alarm that cries wolf gets ignored, and then the real alarm gets ignored too.

That is the discipline I brought to this project, and I proved it before applying rather than describing
it. I wrote the tool, ran it against mainnet, wrote its tests, and published it — all before submitting
this proposal:

- **Working tool, public, MIT:** github.com/agilsagita/solana-validator-health — 230 lines, Python
  standard library only, zero dependencies. Produces 24 metrics from public JSON-RPC.
- **Test suite:** 12 offline unit tests, all passing. Covers concentration math (even distribution, single
  dominant validator, monotonicity across thresholds, zero total), commission counting, epoch progress,
  empty input, and text/HTML rendering.
- **Failure behaviour, tested and documented:** RPC unreachable exits 1; HTTP 405 exits 1; HTTP 429 backs
  off exponentially then exits 1. A metric that cannot be fetched is never fabricated.
- **Auditable output:** every figure in this proposal reproduces with one command on any machine running
  Python 3.

Adjacent experience that transfers directly: I audit smart contracts with Foundry, including fork tests
against live mainnet deployments. I have written and executed proof-of-concept tests against deployed
contracts and published the results — including the negative ones where my hypothesis was wrong. I verify
deployed bytecode against documented hashes rather than trusting documentation. Reading on-chain state
correctly is the same skill in both places.

**Honest note on Solana ecosystem experience:** I am new to building *on* Solana. I am not new to
operating infrastructure at production scale, and I am not going to overstate this. What I offer is a
domain fit most applicants do not have — I spend my working life on delinquent nodes, stake distribution,
and alert fatigue, which is exactly the problem this tool addresses on a different network.

---

## 2. Overview of Ecosystem Impact

**How is this project a public good for the Solana community?**

It is completely public, MIT licensed, with no paid tier, no premium features held back, and no operating
cost. There is no hosted service to shut down and no dependency tree to rot — it runs on a laptop, a cron
job or CI, and it keeps running for anyone who forks it, permanently, including after this grant ends.

The specific public good is programmatic access to stake-health data. A large share of Solana's security
and yield depends on where stake is delegated, and that decision is made through interfaces that mostly
show one validator at a time. The aggregate picture — how many validators are delinquent, how much stake
sits in them, how concentrated the network is, how many validators charge commission that leaves
delegators with nothing — is computable, but there is no open, scriptable, dependency-free way to obtain
it.

Concretely, the network today: 18 validators control 33% of the 420 million SOL staked, and 63 validators
declare 100% commission, meaning delegators there earn nothing. Those are single numbers that no
per-validator dashboard publishes as a figure, because dashboards are built for humans reading a page, not
for automation.

The secondary public good is educational and linguistic. The code is a readable reference implementation
of these metrics in 230 lines of standard-library Python that other developers can learn from, and the
Indonesian-language documentation serves a community that is otherwise unserved in its own language on
this topic.

**Specific benefits to Solana developers**

1. **Build a staking interface without writing RPC plumbing.** `from validator_health import analyze`
   returns a plain dict of 24 metrics from a single call. A wallet, a delegation dashboard, or a Telegram
   bot can render stake health without reimplementing `getVoteAccounts` parsing and concentration math.
2. **Alert on stake health instead of eyeballing it.** JSON and CSV output means an operations team can
   diff epoch over epoch and alert on change — a delinquent validator acquiring 50,000 SOL, or the
   concentration threshold moving. That is a monitoring primitive, not a report.
3. **A worked reference for correct RPC handling.** Retry with backoff, distinguishing 429 from 405 from
   DNS failure, failing loudly instead of emitting a plausible-looking wrong number. Developers integrating
   Solana RPC copy these patterns; getting them wrong is how silent data corruption starts.
4. **Fork it and extend it.** The metric layer is separated from the rendering layer, so adding a new
   metric or a new output format is a small, obvious change. Several output formats already share one
   `analyze()` core.
5. **Reproducible figures for research and writing.** Anyone analysing stake centralisation can cite
   numbers a reader can regenerate in one command, rather than a screenshot.

---

## 3. Product Design

**Architecture & how it works**

```
                public JSON-RPC (no key, no cost, no intermediary)
                                |
      getHealth · getSlot · getEpochInfo · getVoteAccounts
                                |
                 +--------------v---------------+
                 |      validator_health.py     |   230 lines, stdlib only
                 |  rpc()          retry/backoff|
                 |  concentration() Nakamoto-style|
                 |  analyze()      -> 24 metrics|
                 +--------------+---------------+
                                |
          +---------------------+---------------------+
          |                     |                     |
     text report           JSON / CSV           HTML dashboard
   paste into TG/DC     feed monitoring/CI     static, no server
```

Every number derives from the node's own RPC response. There is no third-party indexer in the path, so
nothing is trusted from an intermediary, and `rpc_health` is reported alongside the data so a degraded
node is visible rather than silently producing a stale report.

Concentration is computed by sorting activated stake descending and accumulating until the threshold is
crossed — the standard Nakamoto-coefficient style measure. Commission counts come directly from
`getVoteAccounts.current[].commission`, the on-chain declared value, not a scrape. Delinquency comes from
the `delinquent` set returned by the same call.

Design constraints, deliberately chosen:

- **No dependencies.** Standard library only. A dependency tree is the most common reason a small tool
  stops working two years later.
- **No state required.** Each run is independent. Nothing to migrate, nothing to corrupt.
- **No infrastructure.** No backend, no database, no hosting bill.
- **Fail loud.** Missing data produces a non-zero exit, never a guessed number.

**Key features**

- 24 metrics: status (8), validator counts (3), stake and concentration (7), commission distribution (4),
  ranked lists (2).
- Three output formats from one analysis core: human text, machine JSON, static HTML.
- Retry with exponential backoff; distinguishes rate limiting from a dead endpoint.
- Configurable RPC via flag or `SOLANA_RPC` environment variable, so it works against a private node.
- 12 unit tests that run offline, with no network access.

**Integration into existing developer workflows**

- **As a library:** import `analyze()` and render your own UI. No subprocess, no parsing text.
- **In CI or cron:** run on a schedule, append to CSV, diff against the previous epoch, alert on threshold
  breaches. Exit codes are meaningful, so a scheduler can react.
- **In an operations bot:** the text reporter emits formatting that survives Telegram and Discord without
  escape mangling.
- **In research:** a single command produces citable figures anyone can regenerate.

**Technology stack**

Python 3 (standard library only — `urllib`, `json`, `argparse`, `statistics`, `datetime`). No frameworks,
no third-party packages, no build step, no container required. The HTML dashboard is a single static file
generated by the tool. Tests use `unittest` from the standard library. Distributed via GitHub, MIT
licensed.

**Proof-of-Concept**

Live and public: **https://github.com/agilsagita/solana-validator-health**

Real output, 5 December 2026, epoch 1105:

```
Validators active    : 638
Delinquent           : 35 (5.20%)
Total stake          : 419,957,338.93 SOL
Delinquent stake     : 423,878.08 SOL

Stake concentration  : 33% held by 18 validators / 50% by 39 / 66% by 74
Top-10 share         : 24.70%

Commission 0%        : 209
Commission >10%      : 67
Commission 100%      : 63
Commission median    : 5%
```

---

## 4. Budget Breakdown (Milestones)

### 4a. Completed First Version (Beta) — per component

Two remaining components. The data collector and the metric core are already complete and public; these
two turn the tool from a script into a reusable library and a monitoring primitive.

**Component 1 — Cross-epoch time series and diff mode — $800**

*Beta scope.* Every run appends to a rolling CSV with a documented schema. A `--diff` mode compares the
current epoch against the previous recorded one and reports change in delinquent count, total stake,
concentration thresholds, and commission distribution.

*How the beta is tested.* Five new unit tests against fixture CSVs covering: normal delta, first run with
no prior epoch (must exit non-zero, not compare against nothing), corrupted CSV (must fail and say which
line), schema version mismatch (must refuse to silently misread old files), and a same-epoch rerun (must
be idempotent, not double-count). Plus a 30-epoch backfill run against mainnet to confirm the schema holds
across real data.

*Deliverable.* CSV with ≥30 consecutive epochs committed, `SCHEMA.md` documenting every column with its
unit and source RPC field, and `--diff` implemented with the exit-code behaviour above.

**Component 2 — Importable library API and machine-readable contract — $700**

*Beta scope.* Expose `analyze()` and `fetch_vote_accounts()` as a documented importable API so a wallet,
dashboard or bot can call it directly instead of shelling out. Publish a JSON Schema for the output, so
consumers can validate what they receive.

*How the beta is tested.* Import tests that exercise the public API from a clean interpreter with no
side effects; a JSON Schema validation test asserting a real run validates against the published schema; a
test that a changed output shape fails the schema check rather than passing silently; and a test that the
module performs no network call at import time.

*Deliverable.* Documented public API, published JSON Schema, a 20-line usage example in the README, and
`INTEGRATIONS.md` listing known consumers.

**Subtotal 4a: $1,500**

### 4b. Maintenance — minimum 6 months

**Total maintenance budget: $600 · monthly: $100 · 6 months**

Each month is one milestone, paid as a one-month portion on completion. Maintenance includes: issues
triaged and answered within 7 days; security-relevant issues answered within 48 hours; RPC behaviour
changes tracked and fixed; dependency-free guarantee preserved (no third-party packages admitted); and a
monthly health run against mainnet to confirm the tool still works, reported as a one-line status in the
repository. If a Solana RPC change breaks the tool, restoring it counts as maintenance rather than new
work.

### 4c. User Adoption

**Total adoption budget: $900.** Each metric is its own milestone; every 25% of a target reached pays 25%
of that milestone's amount.

**Adoption Metric 1 — 100 unique repository clones in 30 days — $300**

*Target:* 100 unique clones within 30 days of the v1.0 release.
*Tracking:* GitHub repository traffic API (`/repos/{owner}/{repo}/traffic/clones`), which reports unique
cloners per day. Auditable by the Foundation independently; I will attach the raw JSON response.

**Adoption Metric 2 — 3 documented third-party integrations or embeds — $400**

*Target:* three distinct projects consuming the tool — importing the library, embedding the JSON output in
a dashboard, or running it in an operations bot. Each must be publicly verifiable (a repository, a live
page, or a public post) and listed in `INTEGRATIONS.md` with the integration date.
*Tracking:* `INTEGRATIONS.md` in the repository, each entry with a link and a one-line description. I will
not count private or unverifiable uses, and I will not count my own projects.

**Adoption Metric 3 — Indonesian-language article and community reach — $200**

*Target:* one article published on Medium or Substack in Indonesian explaining validator commission and
stake concentration using real mainnet figures, plus five documented community mentions (forum post,
Telegram group share, or newsletter inclusion).
*Tracking:* article URL live and public; five mention links listed in the repository. Readership numbers
reported as observed, not estimated.

### Milestone Summary Table

| # | Milestone / Deliverable | Success Criteria | Amount (USD) |
|---|---|---|---|
| 0 | Data collector + 24 metric core | Already delivered and public before application — not billed | $0 |
| 1 | Cross-epoch time series + diff mode (Beta C1) | ≥30-epoch CSV committed, SCHEMA.md published, 5 new tests passing, `--diff` exits non-zero with no prior epoch | $800 |
| 2 | Importable library API + JSON Schema (Beta C2) | Documented API, published schema, real run validates against it, 20-line example in README | $700 |
| 3 | Maintenance, month 1 | Issues answered ≤7 days, mainnet health run reported | $100 |
| 4 | Maintenance, month 2 | Same | $100 |
| 5 | Maintenance, month 3 | Same | $100 |
| 6 | Maintenance, month 4 | Same | $100 |
| 7 | Maintenance, month 5 | Same | $100 |
| 8 | Maintenance, month 6 | Same | $100 |
| 9 | Adoption A1 — 100 unique clones / 30 days | GitHub traffic API shows ≥100 unique cloners | $300 |
| 10 | Adoption A2 — 3 third-party integrations | Three public, verifiable consumers in INTEGRATIONS.md | $400 |
| 11 | Adoption A3 — Article + community reach | Indonesian article live + 5 documented mentions | $200 |

**Total: $3,000** — matches Total Amount Requested.

---

## 5. Acknowledgements

- **Yes** — The project will release a published production version (tagged v1.0) by the end of the grant
  agreement.
- **Yes** — The project will be completely public and open-source (MIT, no paid tier, no withheld
  features).
- **Yes** — The team agrees to at least 6 months of maintenance, as described in 4b.
- **Yes** — The team agrees to meet quantifiable user-adoption metrics, as described in 4c.

---

## Appendix — Limitations, stated plainly

Included because a reviewer will look for these, and because a tool that touches stake data can mislead
if its limits are not stated.

- Metrics are only as fresh as the RPC endpoint's view. The tool reports the slot it read, so a stale
  report is visible as stale rather than silent.
- Concentration measures stake distribution, not control. It does not model client diversity, data-centre
  concentration, or operator overlap between validators.
- Commission is the on-chain declared value. It does not capture side arrangements between operators and
  delegators.
- The analysis is portable to other chains in principle. It is built for Solana first because the RPC
  surface makes a zero-cost public good viable here, and because the need is concrete here now.
- I am new to building on Solana specifically. The adjacent experience is real and the prototype is
  running; I state this rather than let a reviewer discover it.

## Appendix — Links

- Repository: https://github.com/agilsagita/solana-validator-health
- Profile: https://github.com/agilsagita
- Company: https://semesta.co.id
