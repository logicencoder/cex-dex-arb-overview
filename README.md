# CEX/DEX Arbitrage Dashboard

![CEX/DEX Arbitrage App: load pools, live stats, pool info and active coins on top, automatic trading with wallet, MEXC and Gate balances and trading rules beside the arbitrage scanner, and the sell and buy tables for ten trade sizes (lab copy, invented data)](assets/cex-dex-arbitrage-app-pool-discovery-arb-scanner-trading-rules.png)

This is one of my first big applications, a single program of roughly twenty thousand lines. I tested a lot on it: how to take such a project apart into microservices, how to show a lot of different real-time data at once, and how to automate trades by what the market is doing.

CEX/DEX Arbitrage Dashboard watches the price of a token in two worlds, on the exchanges MEXC and Gate and in Uniswap pools. It compares them live in both directions and shows what would be left for you after costs, for several trade sizes. A scanner looks for new pairs, and order books and trades are right beside the comparison. You can trade by hand or by rules you set; automatic trading stays off until you switch it on.

> **About the screenshots:** they come from a lab copy with invented data, and the addresses and balances are blurred. The app itself is fully working.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Supporting technologies | HTML, CSS, JavaScript; Web3.py; MEXC, Gate, Uniswap; TradingView |

## Tokens and pools

![Header with the state of every MEXC and Gate stream, the Ethereum node, the pool monitor and the scanner (lab copy, invented data)](assets/cex-dex-arbitrage-app-connections.png)

![Load pools, Live stats, Pool info and Active coins side by side for one loaded token (lab copy, invented data)](assets/cex-dex-arbitrage-app-pools-live-stats.png)

It starts with a token. Paste its address, **Load pools** finds its pools, and you choose which pool and which exchange pair to watch. You can stop the monitoring in the same place.

The other panels give you the picture around it. **Live stats** shows the gas price and what one transaction costs, the price of ETH, and the price of the token on MEXC, Gate and Uniswap with the gap between them. **Pool info** tells you the version of the pool, its fee and pair, what it is worth in total and how much of each of the two tokens is in it. **Active coins** keeps the markets you have stored one click away.

A comparison is worth nothing when one of the sources has gone quiet. That is why the header shows the state of every connection: trades, order book, balance and API for MEXC and for Gate, then the app server, the Ethereum node, the Uniswap pool monitor, the coin monitor and the scanner.

## Price comparison

![Arbitrage tables for one token: selling from Uniswap to the exchange on the left, buying on the exchange for Uniswap on the right, for ten trade sizes on MEXC and Gate (lab copy, invented data)](assets/cex-dex-arbitrage-app-arbitrage-tables.png)

This is the heart of the application. The left table buys on Uniswap and sells on the exchange, the right one goes the other way. Each trade size has a row for MEXC and a row for Gate, and the row goes all the way to the end: buy and sell price, number of tokens, the gross result, the cost of gas, and what is left in dollars, in tokens and in percent. The best row is repeated in the header of the table, so you do not have to look for it.

With the chips under the tables you choose the trade sizes, and the Buy and Sell tuners move the two prices in small or large steps. The numbers help with a decision. They do not promise that the trade will really go through at that profit.

## Scanner

![Arb scanner ranking stored pairs by net result, with direction, deposit and withdrawal state, exchanges, prices and actions (lab copy, invented data)](assets/cex-dex-arbitrage-app-arb-scanner.png)

Watching all the pairs by eye is not possible, so the **ARB SCANNER** goes through all the stored ones and puts the best on top in **Best arb**. For each pair you see the direction, the net result for the chosen trade size, the return, the exchanges that list it, and the buy and sell price. The marks D and W say whether deposits and withdrawals of the token are open, because a nice gap is no use when the token cannot be moved. **GO** opens the pair in the workspace, and the button next to it sends the pair to the ignore list. You can filter the pairs by name and choose the price method for each exchange.

The other tabs are around the same work:

- **Scanner Log** and the **Ignore list**
- **Stored**, every saved coin with its pair, DEX type, fee and token
- **New coins**, new candidates that you send to the queue or ignore
- **Pool lab**, which looks for Uniswap V3 and V2 pools of the queued coins; Add stores the one you choose

## Order books, trades and chart

A gap between two prices is only part of the story. Beside the comparison are the **Live Orderbooks** of MEXC and Gate.io, your own trades and all trades on each exchange, and a TradingView chart. So before you do anything, you can see how deep the market is and where the price has been moving.

## Automatic trading

![Automatic trading panel, disabled: connectivity of the wallet, MEXC and Gate, balances in three places, trading rules and the current state (lab copy, invented data)](assets/cex-dex-arbitrage-app-automatic-trading.png)

**Automatic Trading** is off when the app starts. The panel first shows whether everything a trade needs is ready: the wallet, MEXC and Gate. Below are the balances on the chain, on MEXC and on Gate, and one button hides them.

Then come your rules. You set which price to count with (mid price, bid and ask, or last trade), the minimum profit in dollars, market or limit orders, and the pause between trades. Gas can be a fixed value, a share of the profit or a share of the trade. Under the rules the app repeats which of them are in force and what the last trade was.

If you would rather do it by hand, the **Manual Swap** panel buys or sells at once.

## Layout and settings

There is a lot on this screen, so it can be adjusted: font sizes, the height of the scanner rows, the layout of the tables, panel sizes, sounds and privacy options. The app can also go on with monitoring by itself after a start, but that is off by default, and the app recommends leaving it off. What the desk has done is written in a live activity log.

---

Private code: [cex-dex-arb](https://github.com/logicencoder/cex-dex-arb)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
