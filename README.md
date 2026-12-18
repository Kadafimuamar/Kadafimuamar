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

## Selected upstream contributions

Merged pull requests in established open-source projects, on GitHub
since 2018:

| Project | Contribution |
|---|---|
| **[cube-js/cube](https://github.com/cube-js/cube/pull/14008)** | Fix Vue 3 QueryBuilder dropping the configured timezone from queries. |
| **[awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator/pull/1742)** | Add `--json` output to `cao profile list` for machine-readable profile data. |
| **[rlaope/oh-my-hermes](https://github.com/rlaope/oh-my-hermes/pull/3728)** | Reject non-finite `--days` values in cache handling instead of silently accepting them. |
| **[eugenioenko/ttt](https://github.com/eugenioenko/ttt/pull/2152)** | Kill the LSP server process when its connection drops, instead of leaving it running; also preserve literal tilde folder paths in saved workspaces ([#2129](https://github.com/eugenioenko/ttt/pull/2129)). |
| **[Phenzic/shiplogue](https://github.com/Phenzic/shiplogue/pull/26)** | Fix standup grounding missing non-bullet `#number` references and revision resolving against the wrong working directory, with regression tests. |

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
