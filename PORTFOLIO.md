# 0xnija · Security portfolio

[← Profile](./README.md) · [Portfolio website](https://0xnija.github.io/) · [Sherlock](https://audits.sherlock.xyz/watson/0xnija) · [Code4rena](https://code4rena.com/@0xnija) · [Cantina](https://cantina.xyz/u/0xnija)

[Published findings](#published-findings) · [Contest results](#contest-results) · [Private reviews](#private-reviews) · [Formal verification](#formal-verification--lean-4)

## Published findings

These Code4rena reports credit me as a co-finder. Search for `0xnija` in each report to see the attribution.

| Report | Focus | My findings |
| :--- | :--- | :--- |
| [Reflector V3](https://code4rena.com/reports/2025-10-reflector-v3) | Oracle administration and pricing | 1 high, 3 medium |
| [GTE Perps and Launchpad](https://code4rena.com/reports/2025-08-gte-perps-and-launchpad) | Liquidity withdrawals and fee accounting | 2 high, 1 medium |
| [Sequence](https://code4rena.com/reports/2025-10-sequence) | Smart wallet signature validation | 2 medium |

## Contest results

| Result | Project | Stack or scope | Platform |
| :--- | :--- | :--- | :--- |
| **3rd** | Lido Finance | Solidity | — |
| **4th** | [Clementine](https://cantina.xyz/competitions/ce181972-2b40-4047-8ee9-89ec43527686/leaderboard) | Rust | Cantina |
| **5th** | [Sequence](https://code4rena.com/audits/2025-10-sequence) | Solidity | Code4rena |
| **Top 5** | [genius-contracts](https://cantina.xyz/competitions/12acc80c-4e4c-4081-a0a3-faa92150651a/leaderboard) | Rust, TypeScript, Solidity | Cantina |
| **7th** | [Reflector V3](https://code4rena.com/audits/2025-10-reflector-v3) | Rust | Code4rena |
| **8th** | [SukukFi](https://code4rena.com/audits/2025-11-sukukfi) | Solidity | Code4rena |
| **8th** | [circuit-puzzles](https://cantina.xyz/competitions/7d650b99-8a40-49d1-9b65-2b060accfbb7/leaderboard) | Chia | Cantina |
| **8th** | [Solaxy](https://cantina.xyz/competitions/50d38b86-80a0-49af-9df8-70d7d601b7d7/leaderboard) | Solana | Cantina |
| **10th** | [Index Fun Order Book](https://audits.sherlock.xyz/contests/1197) | Solidity | Sherlock |
| **Top 10** | Fluid DEX v2 | DEX | — |
| **Top 10** | DualGuard | — | — |
| **11th** | [Monolith Stablecoin Factory](https://audits.sherlock.xyz/contests/1212) | Solidity | Sherlock |
| **11th** | [Swafe](https://code4rena.com/audits/2025-11-swafe) | Rust | Code4rena |
| **14th** | [XRP Ledger](https://audits.sherlock.xyz/contests/1260) | Ledger infrastructure | Sherlock |
| **Top 15** | [GTE Perps and Launchpad](https://code4rena.com/audits/2025-08-gte-perps-and-launchpad) | Solidity | Code4rena |
| **Top 15** | [ammalgam-contracts](https://cantina.xyz/competitions/02c29467-cb27-4beb-b2ef-500ad95e1a51/leaderboard) | Solidity | Cantina |
| **15th** | [succinct-network](https://cantina.xyz/competitions/bd882748-077e-4e55-853f-f8df70109dbb/leaderboard) | Solidity | Cantina |
| **17th** | [Metric](https://audits.sherlock.xyz/contests/1279) | Solidity | Sherlock |

Project links lead to contest pages and leaderboards. I use a range when rankings differ across sources.

## Private reviews

I've completed **14 engagements through Sherlock Audit Engine**. The four listed below account for **44+ accepted findings**.

| Engagement | Date | Scope | Result | Disclosure |
| :--- | :--- | :--- | :--- | :--- |
| **Kamino MetaVault** | Nov 2026 | Solana lending vaults · Rust | **Top 5** | Private |
| **Uniswap** | Oct 2026 | AMM and exchange | **Top 10** | Public results |
| **Aero** | Oct 2026 | DEX on Base · Solidity | **Top 8** | Public results |
| **Polygon Heimdall V2** | Jul 2026 | Polygon client · Go | **Top 8** | Public results |

I also completed **two independent reviews** under NDA in 2025 and 2026. Unpublished client reports remain confidential until clients authorize disclosure.

## Formal verification & Lean 4

I use Lean 4 to model protocol state transitions, formalize security invariants, and investigate complex vulnerabilities in smart contracts and blockchain systems. My workflow combines machine-checked proofs, bounded counterexample searches, and contract-level testing to uncover edge cases in authorization, accounting, arithmetic, and cross-chain interactions. I validate candidate findings against implementation behavior and document the assumptions and limitations of each verification result.

`Lean 4` · `Formal verification` · `Invariant analysis` · `Counterexample search` · `Foundry`

For audit inquiries, [contact me on Sherlock](https://audits.sherlock.xyz/watson/0xnija).
