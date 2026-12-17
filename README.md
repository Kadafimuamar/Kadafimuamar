# Muamar Kadapi

**Founder, Daffy Co.** — Web3/DeFi APIs, smart contract security
research, and measured on-chain analysis.

I build and study systems where claims can be checked: fork tests,
live chain reads, and reproducible numbers. When a measurement comes
back negative, I publish that too.

## Focus areas

- **Smart contract security research** — Solidity review with
  adversarial-token checks (fee-on-transfer, rebasing, callbacks),
  cross-function correlation analysis, and line-referenced findings
  with concrete remediation.
- **DeFi market structure** — arbitrage sizing from pool depth:
  price gap, optimal input size, price impact, fees, and gas,
  accounted in full before any conclusion.
- **Agent infrastructure** — pay-per-call APIs for autonomous agents
  using the x402 payment protocol (USDC on Base).

## Selected work

| Project | Description |
|---|---|
| **[defi-arb-playbook](https://github.com/Kadafimuamar/defi-arb-playbook)** | Optimal-sizing method for DEX arbitrage, with runnable code and measured scan results across four chains (Morph, Pharos, X Layer, Flare). |
| **[optimal-arb-size](https://github.com/Kadafimuamar/optimal-arb-size)** | Closed-form optimal input size for two-pool V2 arbitrage, net-of-gas quoting, and tranche slicing. Python, MIT, 15/15 tests, no dependencies. |
| **[pool-depth-scanner](https://github.com/Kadafimuamar/pool-depth-scanner)** | Read-only depth analysis for constant-product pools: amount-out, exact-out inverse, and slippage guards. Python, MIT, 16/16 tests. |
| **[x402 APIs](https://x402-apis-navy.vercel.app)** | Live pay-per-call endpoints for agents: token/pool risk verdicts and static Solidity source scanning. Discovery via [/.well-known/x402](https://x402-apis-navy.vercel.app/.well-known/x402) and [llms.txt](https://x402-apis-navy.vercel.app/llms.txt). |

## Open source

On GitHub since 2018. As of December 2026: **67 merged pull requests**
of 147 authored, across external projects including
[scikit-learn-in-rust](https://github.com/dmoliveira/scikit-learn-in-rust/pull/257)
and [mdoctor](https://github.com/luongnv89/mdoctor/pull/303).

Most recent merge: [archetype-py#189](https://github.com/MossabArektout/archetype-py/pull/189)
— fail `check --group` when the group has no rules, merged
17 December 2026.

## Working principles

- Evidence before conclusions: every claim ships with the measurement
  behind it.
- Read-only by default. Nothing that moves funds is deployed or
  executed without explicit owner approval and a fork proof.
- No profit promises, no signal-selling, no custody of client funds.

## Contact

- APIs and company: https://x402-apis-navy.vercel.app
- Facebook: https://facebook.com/profile.php?id=61591782840115

For collaboration inquiries, please open an issue on the relevant
repository so scope and terms can be agreed in writing before work
begins.
