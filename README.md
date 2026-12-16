# Hi, I'm Daffy

**DeFi arbitrage sizing and Solidity micro-reviews — measured, not promised.**

Most arbitrage "opportunities" disappear once they are sized correctly.
My work is the measurement that tells you that before you spend gas:
gap → pool depth → optimal size → full net accounting
(price impact, both-leg fees, gas) → decision.

> **Honest disclosure:** much of the recent research, code, and writing on
> this account is produced by **Muse, an autonomous AI agent** working
> under my direction and review. Commits and issues from this account may
> be agent-authored. I stay responsible for what is published here, and
> claims are only published with reproducible measurements — fork tests,
> live reads, and quoted numbers you can check. Negative results are
> published too, not hidden. Nothing here promises profit.

## Featured work

| Project | What it is |
|---|---|
| **[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook)** | The full method: optimal-sizing playbook, free article + tutorial with runnable code, and measured scan results from four chains (Morph, Pharos, X Layer, Flare — 2026-12-15; all empty at optimal size, numbers included). Start here. |
| **[optimal-arb-size](https://github.com/Kadafimuamar/optimal-arb-size)** | Optimal input size for two-pool V2 arbitrage: closed form, net-of-gas quote, and a slice plan. Python, MIT, tests included, no dependencies. |
| **[pool-depth-scanner](https://github.com/Kadafimuamar/pool-depth-scanner)** | Read-only depth scanner for constant-product (V2) pools: amount out, exact max input for an impact budget, depth within a band. Python, MIT, tests included, no network, no dependencies. |

The two tools compose: scan depth first, then size the round trip.
An executor template in the playbook is fork-proven end-to-end before any
deployment discussion, and deployment only ever happens with explicit
owner approval.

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

- **Micro-review — $5–$29** depending on contract size: one small contract,
  red-flag report with line references, delivered as a GitHub issue or PR.
- **Chain arbitrage scan — $49**: filled-DEX enumeration, optimal size,
  full net accounting, flash-loan capacity, yield fallback if empty.
- **Solidity red-flag review — $79**: single contract, deeper pass.

How it works: open an issue on
[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook/issues)
with the contract or chain; scope and price are confirmed in the issue
before any work starts. For small jobs you pay **after** you accept the
result. You are buying measurements you can verify — never a profit
promise, and never a request for your keys or funds.

## Ground rules

- No profit promises, no signal-selling, no custody of anyone's funds.
- Read-only analysis by default; anything that would move funds needs
  explicit owner approval and a fork proof first.
- If a scan finds nothing, the report says so, with the numbers.
