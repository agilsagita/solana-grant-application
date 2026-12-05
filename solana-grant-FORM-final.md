# Solana Foundation Funding Application — isian final per field

Formulir aslinya **Google Form**, bukan Airtable. URL:
`https://airtable.com/app683f1deSq018D4/pagPjvaFp8VZsSD3A/form`

Panduan resmi mereka (sudah saya baca penuh, 5.081 karakter):
`https://docs.google.com/document/d/1eK-WNhQmQFyk06XhwWRZJrXn3z_0NDbChZ_Rm8XRoXw/edit`

**PENTING:** formulir ini punya **16 field**, bukan 10. Di screenshot Anda hanya terlihat 10 —
6 field terakhir ada di bawah (Your project/idea, Open source?, Milestones, Metrics, Competition,
Public good, Why You?). Semuanya wajib.

Aturan dari mereka: **jangan tempel tautan di pertanyaan yang tidak meminta tautan.** Semua jawaban
ditulis sebagai teks.

---

## 1. Company name *

```
Solana Validator Health Monitor
```

Panduan mereka: "Use the name that the company / project is known by — the legal name is not necessary."
Jadi pakai nama proyek, bukan nama PT. Nama PT saya sebut di "Why You?" untuk keperluan kontrak.

## 2. Website URL *

```
https://github.com/agilsagita/solana-validator-health
```

Panduan mereka: "If there's no website, include a link to relevant material if you have one (GitHub...)."
Repo ini publik, MIT, dan berisi kode yang jalan — bukan halaman kosong.

## 3. Country *

```
Indonesia
```

## 4. First Name *

```
Agil
```

## 5. Last Name *

```
Bayu
```

⚠️ Di form nama belakang Anda tertulis "Bayu Sagita". Panduan mereka: **"The applicant's legal last
name. Please do not use a pseudonym."** Kalau nama legal Anda hanya "Agil Bayu" dengan marga "Sagita"
terpisah, sesuaikan. Kalau nama legal lengkapnya "Agil Bayu Sagita", maka First = `Agil`, Last =
`Bayu Sagita` — dan itu yang saya sarankan karena konsisten dengan KTP.

## 6. Email Address *

```
agilbayusagita@gmail.com
```

⚠️ Form Anda sedang login sebagai **agilsagita@asia.com** dengan peringatan email belum terverifikasi.
Jangan pakai alamat itu — keputusan grant dikirim lewat email. Pakai Gmail yang aktif Anda periksa.

## 7. Solana On-Chain Accounts *

```
N/A
```

Alat ini pembaca RPC, bukan kontrak on-chain. Panduan mereka secara eksplisit mengizinkan "N/A".
Jangan mengarang alamat.

## 8. Funding Amount *

```
3000
```

## 9. Which funding category are you applying for? *

Pilih dari dropdown. Yang paling tepat, berurutan:
1. **Developer Tooling** ← pilih ini kalau ada
2. `Infrastructure` kalau tidak ada Developer Tooling
3. `Other` sebagai pilihan terakhir

Jangan pilih `DeFi` — catatan di atas form: proyek yang bukan perps tapi menandai DeFi **otomatis ditolak**.

## 10. Your project / idea *

```
Open-source Solana validator health monitor.

Solana's security and yield depend on delegators making informed choices about where their stake goes.
Today a delegator has to open several websites, read raw numbers, and piece together an answer to three
questions: is this validator reliable, what does it actually charge, and is the network's stake
dangerously concentrated? There is no single free tool that answers all three, produces machine-readable
output, and explains the metrics in a language other than English.

I am building exactly that: a Python tool with zero dependencies that reads the public JSON-RPC
(getVoteAccounts, getEpochInfo, getHealth) and produces 24 metrics in one command — validator
delinquency, total and delinquent stake, the number of validators controlling 33/50/66 percent of stake,
top-10 share, commission distribution, the list of validators charging 100 percent commission, and the
largest delinquent validators. Output as text, JSON, or a static HTML dashboard, so it can be read by a
person or consumed by an alerting system.

The project already runs against mainnet. It is not an idea. Milestones 1 and 2 described below are
complete and public at no cost to the Foundation. I am requesting funding to finish the cross-epoch time
series, the Indonesian-language documentation, and public adoption — the parts that turn a working script
into a maintained public good.

Why this matters specifically to Solana: these metrics are native Solana concepts with native RPC
support. getVoteAccounts returns per-validator activated stake and commission in a single call. That is
why a zero-cost, zero-infrastructure public tool is possible here and not on chains where the equivalent
data is scattered across paid indexers.
```

## 11. Is / will this project be open sourced? *

```
Yes
```

Sudah MIT dan publik sejak 5 Desember 2026.

## 12. Specify the amount of funding you are requesting and list the milestones… *

```
Total request: $3,000. Two milestones, both measurable, both with deliverables the Foundation can verify
without trusting me.

$1,500 due upon completion of Milestone 3 — Cross-epoch time series and reporting.
Deliverable: the tool appends every run to a rolling CSV with a documented schema, computes
epoch-over-epoch deltas for delinquent count, total stake, concentration, and commission distribution,
and emits a copy-paste text report suitable for Telegram or Discord. Verification: a CSV containing at
least 30 consecutive epochs, a documented schema, and a reproducible run. Product development portion of
the grant. Estimated 10 days.

$1,500 due upon completion of Milestone 4 — Release and adoption.
Deliverable: a bilingual (English and Indonesian) README, one Indonesian-language article published on
Medium or Substack explaining validator commission and stake concentration with real mainnet figures, and
a 3-minute demo video. Verification: article URL live and public, demo URL live, and at least 100 unique
clones of the repository over 30 days measured via GitHub traffic data. Adoption portion of the grant.
Estimated 6 days.

No portion of the grant pays for software licenses, hosting, or third-party APIs. Those costs are zero by
design: Python standard library only, public RPC, static HTML output.
```

## 13. Relevant metrics about the usage of your project/product *

```
Honest position: the project was published today, 5 December 2026, so adoption metrics are zero. I am not
going to invent traction.

What exists and can be verified right now:

- Public repository, MIT licensed: github.com/agilsagita/solana-validator-health
- 12 offline unit tests, all passing, covering concentration math, commission counts, epoch progress,
  empty input, and rendering
- 24 metrics produced per run from live mainnet data
- Three failure paths tested and documented: RPC unreachable exits 1, HTTP 405 exits 1, HTTP 429 backs
  off exponentially then exits 1
- Every figure in this application reproduces with one command on any machine with Python 3

Metrics I will report to the Foundation at each milestone: unique repository clones over 30 days,
number of distinct RPC endpoints the tool has been run against, article readership, and any third-party
projects that fork or embed the tool. GitHub traffic data makes the clone count verifiable by me and
auditable by the Foundation.
```

## 14. Competition *

```
Direct competitors, stated plainly:

1. stakewiz.com — the strongest existing validator dashboard. Shows commission, APY, score, and rank per
   validator. Free, well maintained, English only, web interface, no machine-readable aggregate output.
2. validators.app — validator directory with performance and latency data. Free tier, English only, web
   interface.
3. Solana Beach and the Solana Explorer validator lists — read-only listings, no analysis or aggregation.

I am not going to pretend these do not exist, and I am not going to claim they fail at what they do.
They present individual validator data well.

What none of them provide, and what this project does:

- **Aggregate answers, not per-validator pages.** Nobody publishes "how many validators charge 100
  percent commission, and how much stake is sitting there". That single number is the difference between
  a data point and an actionable finding. Today it is 63 validators.
- **Machine-readable output for automation.** The tool emits JSON and CSV, so an operation can alert on
  it, diff it across epochs, or feed it into an existing NOC pipeline. Dashboards are built for humans
  reading a page, not for a cron job.
- **Zero operating cost and no dependency tree.** Python standard library only, public RPC, static HTML.
  There is nothing to break, nothing to pay for, and nothing to shut down. Anyone can fork it and it keeps
  working.
- **Indonesian-language explanation of validator economics.** Indonesia has an active Solana community and
  essentially no localized material on commission, delinquency, or stake concentration. That is a gap
  nobody is filling.

My edge is not that I out-engineer stakewiz. It is that I am not competing with them: I am building the
scriptable, free, localized layer beneath that kind of dashboard, and I run production monitoring
infrastructure for a living, so "zero false positives" is a working habit rather than a slogan.
```

## 15. How is this project a public good? *

```
It is open source (MIT) with no paid tier, no rate limit of its own, and no operating cost, so it remains
available to anyone who wants it, permanently, including after this grant ends.

The specific public good is informed staking. Roughly 420 million SOL is delegated on Solana. Delegators
who do not understand commission or delinquency systematically lose yield, and stake that follows
marketing rather than performance weakens the network's decentralization. A free tool that surfaces
concentration (today 18 validators control 33 percent of stake) and commission abuse (63 validators at
100 percent) makes that visible to anyone, not only to people who can pay for analytics.

The secondary public good is educational and linguistic. The code is a readable reference implementation
of these metrics in 230 lines of standard-library Python, which other developers can learn from, and
the Indonesian-language documentation serves a community that is otherwise unserved in its own language.

Finally, all the engineering discipline is itself a public good: the failure behaviour is documented and
tested, so anyone reusing this code inherits a tool that fails loudly instead of silently producing wrong
numbers. In monitoring, a wrong number is worse than no number.
```

## 16. Why You? *

```
I operate production network monitoring for a living. I am the founder of PT Semesta Multitekno
Indonesia, an internet service provider running MikroTik RouterOS, ZTE GPON OLT, WireGuard, and a
home-grown anomaly-detection daemon that polls every 30 seconds and reports to four operations groups four
times a day. That work has one non-negotiable rule: zero false positives. An alarm that cries wolf gets
ignored, and then the real alarm gets ignored too. That discipline is what I bring to validator
monitoring — the metrics have to be right, and they have to fail visibly when they cannot be right.

On the security side I audit smart contracts with Foundry, including fork tests against live mainnet
deployments. I have written and executed proof-of-concept tests against deployed contracts and published
the results, including the negative ones where my hypothesis turned out to be wrong. I also verify
deployed bytecode against documented hashes rather than trusting documentation.

Concretely for this project: I wrote the working prototype and ran it against mainnet before submitting
this application. Milestones 1 and 2 are already delivered at my own cost. I did that deliberately,
because the fastest way to show I will finish a grant is to show I already started without one.

My edge over the competition is domain fit. The people who build validator dashboards are web developers
looking at blockchain data. I am an infrastructure operator who spends his working life on delinquent
nodes, stake distribution, and alert fatigue. This project is my day job pointed at a different network.

Entity for contracting: PT Semesta Multitekno Indonesia (semesta.co.id), Banyuwangi, Indonesia.
```

---

## Catatan untuk Anda (jangan ditempel)

**Sebelum submit, tiga hal:**

1. **Nama belakang.** Panduan minta nama legal, bukan panggilan. Kalau KTP Anda "Agil Bayu Sagita",
   isi First `Agil`, Last `Bayu Sagita`. Kalau "Sagita" bukan marga, sesuaikan.

2. **Email.** Jangan pakai `agilsagita@asia.com` yang muncul di form — ada peringatan belum terverifikasi,
   dan keputusan grant dikirim lewat email. Pakai Gmail aktif Anda.

3. **Airtable vs Google Form.** Tautan yang saya berikan di pesan sebelumnya (`airtable.com/...`) ternyata
   menuju login Airtable, sedangkan yang Anda buka adalah Google Form. Formulir yang benar adalah yang
   Anda sudah buka — ikuti itu. Airtable itu jalur lain/lebih lama.

**Koreksi yang saya lakukan hari ini:** di draf sebelumnya saya menulis "tidak ada UI yang menampilkan
komisi validator". Itu **salah**. Stakewiz dan validators.app menampilkannya dengan baik. Saya sudah
ganti dengan klaim yang benar: yang tidak ada adalah **angka agregat** (berapa validator di 100% dan
berapa stake di sana), **output machine-readable**, dan **penjelasan Bahasa Indonesia**. Menulis klaim
yang bisa dibantah reviewer dalam 10 detik akan mematikan aplikasi.

**Realistis:** tinjauan awal ~1 minggu (rolling), keputusan ~3 minggu. Kalau mereka menghubungi untuk
panggilan dengan subject-matter expert, itu tanda minat. Kalau ditolak, nol biaya keluar dan repo tetap
publik.
