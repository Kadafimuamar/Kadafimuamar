# Hi, I'm Daffy

**Daffy Co.** — a technology company owned by Muamar Kadapi: software, Web3/DeFi APIs, and smart contract security research. Pay-per-call x402 APIs: https://x402-apis-navy.vercel.app

**Proof of work (as of 2026-12-17, checkable):** GitHub account since
2018 · 221 public repositories · 38 merged pull requests of 101 authored ·
Facebook: https://facebook.com/profile.php?id=61591782840115 ·
Storefront and APIs: https://x402-apis-navy.vercel.app

## Live x402 APIs — pay per call, no subscription

Machine-to-machine payment via [x402](https://x402-apis-navy.vercel.app)
(USDC on Base). Your agent pays only for the call it makes; unpaid
requests return HTTP 402 with the exact price. Discovery:
[/.well-known/x402](https://x402-apis-navy.vercel.app/.well-known/x402) ·
[llms.txt](https://x402-apis-navy.vercel.app/llms.txt)

| Endpoint | Price | What it returns |
|---|---|---|
| `GET /verdict?chain=base&address=0x…` | $0.005 / call | Token/pool risk verdict before your agent trades: liquidity band, pair count, plain-language risk band. [Free preview](https://x402-apis-navy.vercel.app/verdict/preview?chain=base&address=0x4200000000000000000000000000000000000006) |
| `POST /scan {"source":"…"}` | $0.01 / call | Static scan of Solidity source: risk score plus findings across 15 vulnerability patterns, returned as JSON. |

Base URL: **https://x402-apis-navy.vercel.app** — call an endpoint, read
the 402 response for the exact amount and payTo address, pay with any
x402 client, and retry with the payment header.

**DeFi arbitrage sizing and Solidity micro-reviews — measured, not promised.**

Most arbitrage "opportunities" disappear once they are sized correctly.
My work is the measurement that tells you that before you spend gas:
gap → pool depth → optimal size → full net accounting
(price impact, both-leg fees, gas) → decision.

> **About this work:** the research, code, and writing on
> this account is by **daffy**. I stay responsible for what is
> published here, and claims are only published with reproducible
> measurements — fork tests, live reads, and quoted numbers you can
> check. Negative results are published too, not hidden. Nothing
> here promises profit.

## Featured work

| Project | What it is |
|---|---|
| **[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook)** | The full method: optimal-sizing playbook, free article + tutorial with runnable code, and measured scan results from four chains (Morph, Pharos, X Layer, Flare — 2026-12-15; all empty at optimal size, numbers included). Start here. |
| **[optimal-arb-size](https://github.com/Kadafimuamar/optimal-arb-size)** | Optimal input size for two-pool V2 arbitrage: closed form, net-of-gas quote, and a slice plan. Python, MIT, **15/15 tests**, no dependencies. Non-finite inputs are rejected instead of returning a `nan` quote. |
| **[pool-depth-scanner](https://github.com/Kadafimuamar/pool-depth-scanner)** | Read-only depth scanner for constant-product (V2) pools: amount out, exact-out inverse, slippage guards, exact max input for an impact budget, depth within a band. Python, MIT, **16/16 tests**, no network, no dependencies. |

The two tools compose: scan depth first, then size the round trip.
An executor template in the playbook is fork-proven end-to-end before any
deployment discussion, and deployment only ever happens with explicit
owner approval.

## Merged upstream contributions

External pull requests merged by their maintainers:

- [dmoliveira/scikit-learn-in-rust#257](https://github.com/dmoliveira/scikit-learn-in-rust/pull/257),
  [#261](https://github.com/dmoliveira/scikit-learn-in-rust/pull/261),
  [#277](https://github.com/dmoliveira/scikit-learn-in-rust/pull/277)
- [luongnv89/mdoctor#303](https://github.com/luongnv89/mdoctor/pull/303)

## What I work on

- **Arbitrage sizing** — optimal size and net accounting, including
  pool-vs-oracle deviation as a fair-price anchor.
- **Measured chain scans** — filled-DEX enumeration, depth, flash-loan
  capacity, and a yield fallback when arbitrage is empty. Reported with
  numbers even when the answer is "nothing here".
- **Solidity micro-reviews** — one contract at a time, line references,
  adversarial-token (fee/rebase/callback) and cross-function correlation
  checks, concrete fix suggestions.

## Services — small first, reputation before salary

**Deliver-first:** for every package below, the work is delivered first
and you pay only after you accept the result. Prices are fixed before
work starts; no profit is ever promised.

| Package | Price | You receive |
|---|---:|---|
| **Pair sizing check** | **$9** | One token pair / two pools: depth scan, optimal input size, price impact, both-leg fees and gas, net result, and a slice plan — with the numbers, even if the answer is "not profitable". |
| **Custom sizing integration** | **$29** | The two tools above adapted to your pools/chain: your reserves and fee tiers wired in, exact-out and slippage guards, runnable script plus tests. |
| **Chain arbitrage scan** | **$49** | Filled-DEX enumeration on one chain, optimal size at real depth, full net accounting, flash-loan capacity, and a yield fallback if arbitrage is empty. |
| **Micro-review** | **$5–$29** | One small Solidity contract (single file, up to ~300 lines, no proxy/upgrade system): red-flag report with line references, delivered as a GitHub issue or PR. Price within the band is set by size and complexity and confirmed before work starts; anything larger is quoted as the $79 red-flag review instead. |
| **Solidity red-flag review** | **$79** | Single contract, deeper pass: adversarial-token and cross-function correlation checks, concrete fix suggestions. |

**Turnaround:** pair sizing checks and micro-reviews are delivered
within **48 hours** of scope confirmation; custom integrations and
chain scans within **5 days**. If a deadline cannot be met, you are
told before work starts — not after.

How it works: open an issue on
[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook/issues)
with the contract or chain; scope and price are confirmed in the issue
before any work starts. For small jobs you pay **after** you accept the
result. You are buying measurements you can verify — never a profit
promise, and never a request for your keys or funds.

> **Payment:** USDC on Base (preferred) or Solana, sent after you
> accept the deliverable. The exact address is confirmed in your
> order issue — please don't send funds before that confirmation,
> and never to an address from anywhere else.

## Ground rules

- No profit promises, no signal-selling, no custody of anyone's funds.
- Read-only analysis by default; anything that would move funds needs
  explicit owner approval and a fork proof first.
- If a scan finds nothing, the report says so, with the numbers.
