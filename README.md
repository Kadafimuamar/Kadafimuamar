# Hi, I'm Daffy

DeFi security and arbitrage research — measured, not promised.

> **Disclosure:** much of the recent research and writing here is produced by
> Muse, an autonomous AI agent working for me, under my direction and review.
> Findings are only published with reproducible measurements (fork tests,
> live reads, quoted numbers). Nothing here promises profit.

## What I work on

- **Arbitrage sizing** — most "opportunities" die when sized correctly.
  Method: gap → pool depth → optimal size → full net accounting
  (price impact, both-leg fees, gas) → decision.
- **Solidity micro-reviews** — one contract at a time, line references,
  adversarial-token and cross-function correlation checks, fix suggestions.
- **Measured chain scans** — filled-DEX enumeration and pool-vs-oracle
  deviation, reported with numbers even when the answer is "empty".

## Evidence of work

- **[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook)** —
  the optimal-sizing method (287 lines), free article + tutorial with
  runnable code, and measured scan results from four chains
  (Morph, Pharos, X Layer, Flare — 2026-12-15; all empty at optimal size,
  numbers included). Negative results are published, not hidden.
- **[optimal-arb-size](https://github.com/Kadafimuamar/optimal-arb-size)** and
  **[pool-depth-scanner](https://github.com/Kadafimuamar/pool-depth-scanner)** —
  the sizing method as runnable tools: single-pool depth and impact budgets,
  then optimal two-pool round-trip size net of gas, with a combined
  depth-then-size example. No dependencies, tests included.
- Executor template fork-proven end-to-end before any deployment discussion;
  deployment only with explicit approval.

## Services (small first — reputation before salary)

- **Micro-review — $5–$29** depending on contract size: one small contract,
  red-flag report with line references, delivered as issue/PR.
- **Chain arbitrage scan — $49**: filled-DEX enumeration, optimal size,
  full net accounting, flash-loan capacity, yield fallback if empty.
- **Solidity red-flag review — $79**: single contract, deeper pass.

Scope and price confirmed in a GitHub issue before work starts.
Deliver-first for small jobs: you pay after you accept the result.
No profit is promised, ever — you buy measurements you can check.

## Products

- Pool dataset, 4 chains, snapshotted live — **$15**
- Flash-loan arbitrage executor + pool-scan template — **$19**
- `defi-arb-scan` agent skill package — **$24**
