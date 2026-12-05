# Developer Tooling Proposal — Solana Validator Health Monitor

**Applicant:** Agil Bayu Sagita · PT Semesta Multitekno Indonesia · Indonesia
**Requesting:** $3,000 · **Category:** Developer Tooling
**Repository:** https://github.com/agilsagita/solana-validator-health (MIT, public)
**Date:** 5 December 2026

---

## 1. Summary

A zero-dependency Python tool that turns Solana's public JSON-RPC into validator health intelligence:
delinquency, stake concentration, commission distribution, and the aggregate figures that no existing
dashboard publishes. Output as human-readable text, machine-readable JSON/CSV, or a static HTML dashboard.

The working prototype is already public and running against mainnet. This proposal funds the two
remaining milestones: cross-epoch time series and Indonesian-language adoption.

## 2. Problem

A Solana delegator must answer three questions before staking: is this validator reliable, what does it
actually charge, and is the network's stake dangerously concentrated?

Existing tools answer the first question well. **stakewiz.com** is the strongest validator dashboard —
commission, APY, score, rank per validator, free and well maintained. **validators.app** provides
directory and latency data. Solana Beach and Explorer provide read-only listings.

What none of them publish:

| Missing | Why it matters |
|---|---|
| Aggregate count of validators at 100% commission | Today: 63 validators. Delegators there earn nothing and receive no warning. |
| Aggregate stake sitting in those validators | Determines how much yield is silently lost network-wide. |
| Stake concentration as a single number (n validators control X%) | Today: 18 validators control 33% of stake. Needed for decentralization monitoring. |
| Machine-readable output for automation | Dashboards are for humans reading a page; operations need a cron job and an alert. |
| Localized explanation (Indonesian) | An active Solana community with essentially no material on validator economics in its own language. |

The gap is not per-validator presentation. The gap is **aggregation, automation, and localization**.

## 3. Architecture

```
                    public JSON-RPC (no API key, no cost)
                                  |
        getHealth · getSlot · getEpochInfo · getVoteAccounts
                                  |
                    +-------------v-------------+
                    |   validator_health.py     |   230 lines, Python stdlib only
                    |   rpc()      retry/backoff|
                    |   concentration()         |
                    |   analyze()  -> 24 metrics|
                    +-------------+-------------+
                                  |
              +-------------------+-------------------+
              |                   |                   |
          text report          JSON (schema)      HTML dashboard
        paste into TG/DC      feed monitoring     static, no server
```

Design constraints, deliberately chosen:

- **No dependencies.** Python standard library only. A dependency tree is the most common reason a
  small tool stops working two years later.
- **No state required.** Each run is independent. Nothing to migrate, nothing to corrupt.
- **No infrastructure.** No backend, no database, no hosting bill. Runs on a laptop, a cron job, or CI.
- **Fail loud.** Missing data produces a non-zero exit, never a guessed number.

## 4. Metrics produced (24)

**Status** — `generated_at`, `rpc_health`, `slot`, `epoch`, `block_height`, `slot_index`, `slots_in_epoch`,
`epoch_progress_pct`

**Validators** — `validators_active`, `validators_delinquent`, `delinquent_pct`

**Stake** — `total_stake_sol`, `delinquent_stake_sol`, `delinquent_stake_pct`, `stake_for_33_pct`,
`stake_for_50_pct`, `stake_for_66_pct`, `top10_stake_pct`

**Commission** — `commission_zero`, `commission_above_10`, `commission_full`, `commission_median`

**Lists** — `worst_delinquent` (top 5 by stake), `full_commission_validators` (top 5 by stake)

Concentration is computed by sorting activated stake descending and accumulating until the threshold is
crossed — the standard Nakamoto-coefficient style measure. Commission counts come directly from
`getVoteAccounts.current[].commission`, which is the on-chain value, not a scrape.

## 5. Verification (what a reviewer can run today)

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

```
$ PYTHONPATH=. python3 -m unittest discover -s tests -v
Ran 12 tests in 0.001s
OK
```

Failure behaviour, tested and documented:

| Condition | Behaviour |
|---|---|
| RPC reachable | exit 0, 24 metrics |
| DNS failure / host gone | `GAGAL: getHealth: gagal setelah 3 percobaan`, exit 1 |
| Endpoint alive, wrong path (HTTP 405) | `GAGAL: getHealth: HTTP 405`, exit 1 |
| HTTP 429 rate limit | exponential backoff, 3 attempts, then exit 1 |

A metric that cannot be fetched is never fabricated. In monitoring, a wrong number is worse than no
number.

## 6. Milestones and deliverables

### Milestone 3 — Cross-epoch time series and reporting · $1,500 · 10 days

**Build.** Append each run to a rolling CSV with a documented schema; compute epoch-over-epoch deltas for
delinquent count, total stake, concentration thresholds, and commission distribution; emit a copy-paste
text report formatted for Telegram or Discord.

**Acceptance criteria.**
1. A CSV containing at least 30 consecutive epochs, committed to the repository.
2. `SCHEMA.md` documenting every column, its unit, and its source RPC field.
3. A `--diff` mode that prints change versus the previous recorded epoch, and exits non-zero if the
   previous epoch is missing rather than silently comparing against nothing.
4. Report output renders correctly in both Telegram and Discord without formatting escapes.
5. At least 6 additional unit tests covering delta computation and schema stability.

### Milestone 4 — Release and adoption · $1,500 · 6 days

**Build.** Bilingual documentation, one Indonesian-language article, demo video.

**Acceptance criteria.**
1. README in English and Indonesian, both complete — not a partial translation.
2. One article published on Medium or Substack in Indonesian, explaining validator commission and stake
   concentration using real mainnet figures, with the tool linked.
3. A 3-minute demo video showing a live run and reading the output.
4. At least 100 unique repository clones over 30 days, measured via GitHub traffic data (auditable by the
   Foundation).
5. Tagged v1.0 release.

## 7. Budget

| Item | Cost |
|---|---|
| Software licenses | $0 — Python stdlib, MIT |
| Hosting / infrastructure | $0 — public RPC, static HTML |
| Third-party APIs | $0 — none by design |
| Engineering: Milestone 3 | $1,500 |
| Engineering + documentation: Milestone 4 | $1,500 |
| **Total** | **$3,000** |

Milestones 1 and 2 (data collector, 24 metrics, entity extraction, test suite) were completed at my own
cost **before** this application and are already public. The grant funds only the remaining work.

## 8. Maintenance and sustainability

After the grant, the tool requires no operating budget: no paid API, no server, no state. It continues to
work as long as the public RPC exists, and anyone can fork it. I will maintain it as long as it is used,
with a stated support expectation: issues answered within 7 days, security-relevant issues within 48 hours.

I am not monetizing this. There is no paid tier, no hosted service, and no plan to add one.

## 9. Security considerations specific to this tool

Stated because tooling that touches validator data can mislead if careless:

- The tool is **read-only**. It signs nothing, sends no transactions, holds no keys.
- It uses **no third-party indexer**, so there is no trust placed in an intermediary's numbers — every
  figure derives from the node's own RPC response.
- It reports `rpc_health` alongside the data so a degraded node is visible rather than silently producing
  a plausible-looking report from stale state.
- Delinquency and commission are read directly from `getVoteAccounts`; they are not inferred.

## 10. Limitations, stated plainly

- The metrics are only as fresh as the RPC endpoint's view. The tool reports the slot it read.
- Concentration measures stake distribution, not control — it does not model client diversity, data-center
  concentration, or operator overlap.
- Commission is the on-chain declared value; it does not capture side arrangements between operators and
  delegators.
- The analysis is portable to other chains in principle. It is built for Solana first because the RPC
  surface makes a zero-cost public good viable here, and because the need is concrete here now.

## 11. Links

- Repository: https://github.com/agilsagita/solana-validator-health
- Profile: https://github.com/agilsagita
- Company: https://semesta.co.id
