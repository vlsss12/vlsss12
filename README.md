<p align="center"><img src="assets/banner.svg" alt="VLS Studio — Build. Research. Discover." width="100%" /></p>

<div align="center">
<h1>VLS Studio</h1>
<p><strong>Independent Web3 builder · Open-source contributor</strong></p>
<p>Onchain analytics, verifiable data, wallet experiences and developer tools.</p>
<p><a href="https://vls-studio.vercel.app">Portfolio</a> · <a href="https://x.com/vlsss12">X</a> · <a href="https://t.me/vlsss122">Community</a></p>
</div>

## Upstream engineering contributions

I contribute independently to upstream projects through focused fixes, reproducible regression tests and clearly documented compatibility constraints.

| Upstream project | Contribution | Review status |
| --- | --- | --- |
| **Primus Core SDK** | [#21 — JSONPath traversal and array bounds](https://github.com/primus-labs/zktls-core-sdk/pull/21): 12/12 regression tests passed after the fix (5/12 before). | **Merged** into `ysm`, Dec 21, 2026 |
| **Primus Core SDK** | [#23 — WASM initialization lifecycle](https://github.com/primus-labs/zktls-core-sdk/pull/23): 9/9 focused regressions; 69/69 selected offline tests; 15/15 bundled WASM runs. | Open · proposed |
| **Primus JS SDK** | [#35 — XPath attribute selection](https://github.com/primus-labs/zktls-js-sdk/pull/35): 28/28 tests across 3 suites, plus TypeScript checks. | Open · proposed |
| **TermiX TypeScript SDK** | [#6 — checkout receipts, polling and pagination](https://github.com/TermiX-official/termix-sdk-ts/pull/6): 52/52 tests on Node.js 18, 22 and 26; mock signers, no live transactions. | Open · proposed |
| **TermiX TypeScript SDK** | [#7 — decimal input validation](https://github.com/TermiX-official/termix-sdk-ts/pull/7): 27 tests passed; type checks and package builds verified. | Open · proposed |
| **TermiX AACP** | [#3 — deterministic WASI checker](https://github.com/TermiX-official/aacp-whitepaper/pull/3): reproducible offline Rust/WASI example with edge-case coverage. | Open · proposed |

*Review status as of December 22, 2026 (UTC). Test results are the local validation reported in the linked PRs, not a claim of independent certification or upstream acceptance. See [public pull requests](https://github.com/pulls?q=is%3Apr+author%3Avlsss12+is%3Apublic) for current status.*

### How I contribute

- **Reproduce first:** identify the affected revision, expected behavior and minimal failing test.
- **Keep changes reviewable:** focused diffs, compatibility notes, no unrelated changes.
- **Verify:** before/after regression tests, type checks and builds where applicable.
- **Document scope:** distinguish local or mock validation from live behavior; report limitations without overstating impact.

## Selected builds

| Project | What it does | Explore |
| --- | --- | --- |
| **AgentLens** | Public TermiX marketplace analytics across BNB Chain, Base and Robinhood. | [Live](https://agentlens-termix.vercel.app/) · [Code](https://github.com/vlsss12/agentlens) |
| **AttestIQ** | Primus zkTLS evidence for order-bound price snapshots in TermiX workflows. | [Live](https://attestiq-neon.vercel.app/) · [Showcase](https://github.com/vlsss12/attestiq-showcase) |
| **ProofLink** | Privacy-preserving verification of trading-volume thresholds. | [Live](https://prooflink-ashen.vercel.app/) · [Code](https://github.com/vlsss12/prooflink) |
| **BaseClean Wallet** | Self-custody Base wallet review and permission management. | [Live](https://baseclean-wallet.vercel.app) · [Code](https://github.com/vlsss12/baseclean-wallet-app) |
| **ArcInvoice** | Open-source USDC invoicing and payment diagnostics on Arc Testnet. | [Live](https://arcinvoice-ashen.vercel.app) · [Code](https://github.com/vlsss12/arcinvoice) |
| **Traceglass** | Read-only explorer for publicly available Primus zkTLS attestations. | [Live](https://traceglass-one.vercel.app/) · [Code](https://github.com/vlsss12/traceglass) |

## More work

- [Metric Atlas](https://github.com/vlsss12/metric-atlas) · Pool intelligence and evidence-based market monitoring.
- [RedStone Replay](https://github.com/vlsss12/redstone-replay) · Oracle payload inspector and community field guide.
- [QuakeTrace](https://github.com/vlsss12/quaketrace) · GenLayer Studionet casebook for earthquake report revisions.
- [Primus Confidential Credit Rail](https://github.com/vlsss12/primus-confidential-credit-rail) · Prototype for privacy-conscious eligibility verification.
- [Technocore setup guide](https://github.com/vlsss12/technocore-agent-setup-guide) · macOS and Linux developer documentation.

## Focus areas

Web3 engineering · EVM tooling · zkTLS and verifiable evidence · AI agent infrastructure · data visualization · responsible security review

I build independently and favor readable documentation, reproducible tests and clear limitations. The projects above are independent community tools, not official products of their referenced networks.

<p align="center"><strong><a href="https://vls-studio.vercel.app">Explore the full VLS Studio portfolio</a></strong></p>

