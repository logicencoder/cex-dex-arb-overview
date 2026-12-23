# CEX/DEX Arbitrage Dashboard

![CEX/DEX Arbitrage Dashboard: live spreads per token between MEXC and decentralised pools](assets/cex-dex-arb-monitor-desktop.png)

CEX/DEX Arbitrage Dashboard compares the price of a token on the exchanges MEXC and Gate with its price in Uniswap pools, live and in both directions, and shows what would be left after costs for several trade sizes. A scanner looks for new pairs, order books and trades sit beside the comparison, and a trade can be made by hand or by set rules, with automatic trading off until it is switched on. It is one of my first big applications, a single program of roughly twenty thousand lines.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Web3.py; MEXC, Gate, Uniswap; TradingView |

## Build a useful watchlist

**Load pools** reads the stored pools, **Active Coins** keeps the markets under review as tabs, and **Live stats** and **Pool Info** show the selected pair and its pool. Connection indicators show which parts of the workspace are currently available: the wallet, and the MEXC and Gate API and trading connections.

## Compare both directions

The **Arbitrage** tables show buying on the exchange and selling on the DEX, and the reverse, for several trade sizes. Net value and return figures help tell an apparent price gap from an opportunity worth investigating. They support a decision and do not promise an executable profit.

## Screen and refine opportunities

![CEX/DEX Arbitrage App: load pools, live stats, pool info and active coins on top, automatic trading with wallet, MEXC and Gate balances and trading rules beside the arbitrage scanner, and the sell and buy tables for ten trade sizes (lab copy, invented data)](assets/cex-dex-arbitrage-app-pool-discovery-arb-scanner-trading-rules.png)

> **About this screenshot:** it comes from a lab copy filled with invented prices, addresses and balances, because the real ones are private. The app itself is fully working.

The **ARB SCANNER** has tabs for **Discover** (new candidate pairs, each of which can be sent to the queue or ignored), the **Pool tester queue**, the **Ignore list** and the stored coins with their pool details (pair, DEX type, fee, token), which come from the pool lab or are saved by hand. A scanner log records what the scan did.

## Inspect market context

**Live Orderbooks** for MEXC and Gate.io, the account's own trades and all trades on each exchange, and a TradingView chart sit beside the comparison, so depth and recent movement can be checked before an action.

## Keep execution deliberate

A **Manual Swap** panel buys or sells through the MEV-protected route, and the **Swap gate** readout shows whether swapping is currently allowed. **Automatic Trading** starts disabled and shows a connectivity checklist (wallet address, key and validation; API, trading and connection state for MEXC and Gate) before it can be applied; cooldowns and gas preferences are set there, and a test panel checks the configured environment.

## Adapt the workspace

Settings cover font sizes, scanner row height and table layout, panel sizes, sounds and privacy options, and startup behaviour: automatically resuming the monitor on start is off by default and recommended off. A live activity log records what the desk did.

---

Private code: [cex-dex-arb](https://github.com/logicencoder/cex-dex-arb)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
