# Solana Foundation Grant — aplikasi final (SIAP TEMPEL)

Formulir: `https://airtable.com/app683f1deSq018D4/pagPjvaFp8VZsSD3A/form`
Formulir minta login. Nama field persisnya belum bisa saya baca, jadi dokumen ini disusun per bagian
dengan judul yang jelas — cocokkan ke field yang paling mirip. Versi pendek disediakan untuk field sempit.

---

## 1. PROJECT NAME (field pendek)

```
Solana Validator Health Monitor — open-source validator delinquency, commission and stake-concentration reporting
```

Versi super pendek kalau field dibatasi ~60 karakter:
```
Solana Validator Health Monitor
```

## 2. PROJECT OVERVIEW (ringkasan 2–3 kalimat)

```
An open-source Python tool that reports Solana validator health directly from public JSON-RPC: which
validators are delinquent, how much stake they control, how concentrated the network is, and — the gap no
UI surfaces — which validators charge 100% commission, leaving delegators with zero reward and no warning.

It is a public good: MIT-licensed, zero dependencies, zero hosting cost, and readable by anyone. Milestones
1 and 2 are already finished and running against mainnet today; the grant completes cross-epoch time series,
Indonesian-language documentation, and public release.
```

## 3. PUBLIC GOOD — how does this benefit the Solana network?

```
Every delegator on Solana needs to answer three questions before staking: is this validator reliable, how
much do they charge, and is the network's stake dangerously concentrated? Today those answers require paid
analytics, English-only dashboards, or manual RPC calls.

This tool answers all three for free, in one command, with no dependency on any paid API — so it keeps
working for anyone who forks it, indefinitely. It also exposes a specific blind spot: 63 validators
currently charge 100% commission. Delegators staking there earn nothing, and no mainstream interface warns
them. Surfacing that list is a direct consumer-protection benefit for the network's stake base.

Secondary benefit: Indonesian-language documentation for these metrics. Indonesia has an active Solana
community but almost no localized technical material on validator economics. That is a public good Solana
gains and other chains do not.
```

## 4. WHY SOLANA (jawab jujur, jangan mengarang)

```
Because the data this tool needs only exists on Solana in this form. getVoteAccounts returns per-validator
activated stake and commission in one call; getEpochInfo gives epoch progress. Delinquency, commission
distribution, and stake concentration are native Solana concepts with native RPC support.

On other chains the equivalent metrics are scattered across explorers and third-party indexers, usually
paid. On Solana they are one public RPC call away — which is exactly why a free tool can exist at zero
operating cost.

Honest limitation: the analysis is portable in principle. The reason it is built for Solana first is that
this is where the need is concrete and unmet right now — and where the RPC surface makes a zero-cost public
good viable.
```

## 5. PROOF OF WORK — what already exists

```
The prototype runs today. It was written and executed against api.mainnet-beta.solana.com before this
application was submitted. Source: https://github.com/agilsagita/solana-validator-health (public, MIT).

Real output, 5 December 2026, epoch 1105, slot 477.68x:

  Validators active    : 638
  Delinquent           : 35 (5.20%)
  Total stake          : 419,957,338.93 SOL
  Delinquent stake     : 423,878.08 SOL

  Stake concentration  : 33% held by 18 validators / 50% by 39 / 66% by 74
  Top-10 share         : 24.70%

  Commission 0%        : 209
  Commission >10%      : 67
  Commission 100%      : 63   <- delegators receive zero reward
  Commission median    : 5%

Note: these are live numbers and move between epochs. The reviewer can reproduce them in one command;
the point is that the tool runs, not that any single figure is fixed.

Engineering discipline already in place:
- 12 offline unit tests, all passing (concentration math, commission counts, epoch progress, empty input,
  text/HTML rendering). Run: PYTHONPATH=. python3 -m unittest discover -s tests -v
- Fails loudly, never silently wrong: RPC unreachable -> exit 1; HTTP 405 -> exit 1; HTTP 429 ->
  exponential backoff, then exit 1. A metric that cannot be fetched is never invented.
- Zero dependencies — Python standard library only, so it cannot rot from a broken dependency tree.

Related background, verifiable: Foundry fork-test PoCs against live mainnet Ethereum contracts (2/2 and
4/4 passing), on-chain bytecode hash verification against documented deployments, and a production
anomaly-detection daemon running in a real ISP network (30-second polling, zero false positives policy).
```

## 6. MILESTONES (harus terukur — ini yang dinilai)

```
Milestone 1 — Data collector                                    DONE before application
  getVoteAccounts / getEpochInfo / getHealth; JSON + CSV output; survives RPC errors and rate limits.
  Verifiable: run the repo, get the JSON.

Milestone 2 — Metrics and analysis                              DONE before application
  24 metrics: stake totals, delinquent stake, 33/50/66% concentration, top-10 share, commission
  distribution, 100%-commission list, largest delinquent.
  Verifiable: 12 offline unit tests pass; compare against any block explorer.

Milestone 3 — Cross-epoch time series and reporting             $1,500 · 10 days
  Append run results to a rolling CSV, compute epoch-over-epoch deltas, and emit a copy-paste text report
  suitable for Telegram/Discord. Deliverable: a CSV with N consecutive epochs and a documented schema.
  Already 60% built: the static HTML dashboard exists.

Milestone 4 — Release and adoption                              $1,500 · 6 days
  Public MIT release (already public), bilingual README, one Indonesian-language Medium/Substack article
  explaining validator commission and stake concentration, and a 3-minute demo video.
  Deliverable: article URL + demo URL.

Total: $3,000 · 16 days of remaining paid work
```

## 7. BUDGET (jelas dan sepadan)

```
$3,000 total

  $0      software licenses    — Python stdlib, MIT, no paid libraries
  $0      infrastructure       — public RPC, static dashboard, GitHub Pages capable
  $0      third-party APIs     — none by design
  $3,000  engineering time + bilingual documentation + educational article

Split: $1,500 milestone 3, $1,500 milestone 4.
Milestones 1 and 2 were completed at my own cost before applying — that work is already delivered and
public regardless of this decision.
```

## 8. TEAM / ABOUT ME (field pendek)

```
Agil Bayu Sagita — infrastructure and network engineer, PT Semesta Multitekno Indonesia (ISP serving
Banyuwangi, Bali and Palembang). I operate production monitoring for real network infrastructure:
MikroTik RouterOS, ZTE GPON OLT, WireGuard, and an anomaly-detection daemon reporting to four operations
groups. I also audit smart contracts with Foundry, including fork tests against live mainnet deployments.

GitHub: https://github.com/agilsagita
```

## 9. LINKS / ADDITIONAL INFO

```
Repository : https://github.com/agilsagita/solana-validator-health
Profile    : https://github.com/agilsagita
Company    : https://semesta.co.id
```

---

## Catatan untuk Anda (jangan ditempel)

**Yang wajib Anda isi sendiri:** email, nama legal, dan **alamat wallet Solana** untuk pencairan. Saya tidak
mengisi data pembayaran atas nama Anda.

**Kalau ada field yang saya tidak antisipasi** (misalnya "How did you hear about this grant?", "Are you
applying for standard or convertible grant?"), jawab:
- How did you hear: `Solana Foundation grants page`
- Standard vs convertible: **standard** — ini public good, bukan proyek komersial.

**Ekspektasi realistis, sekali saya sampaikan:** tinjauan awal ~1 minggu, keputusan ~3 minggu, jadi
sekitar **4 minggu** sampai ada kabar. Kalau mereka minta panggilan dengan subject-matter expert, itu
tanda minat — bukan tanda masalah. Kalau ditolak, tidak ada biaya yang keluar dan repo tetap publik.
