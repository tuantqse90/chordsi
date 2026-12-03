# ChordSI skills

46 web3 skills for AI agents, built and run by [Chord](https://getchord.xyz). Trade on eight EVM chains and Solana,
check a token before buying, follow smart money, read any wallet, and read the stock and crypto market. Every skill is a
folder with a `SKILL.md` and a small Python script (standard library only) that calls the Chord API.

Store, search and reviews: **[chordsi.xyz](https://chordsi.xyz)**

## Install

**Claude Code, as plugins** (one plugin per category):

```
/plugin marketplace add tuantqse90/chordsi
/plugin install chordsi-trade@chordsi
/plugin install chordsi-tokens@chordsi
/plugin install chordsi-wallets@chordsi
/plugin install chordsi-safety@chordsi
/plugin install chordsi-markets@chordsi
/plugin install chordsi-defi@chordsi
/plugin install chordsi-research@chordsi
```

**One skill, as files** (Claude Code reads `~/.claude/skills`; any agent that reads `SKILL.md` folders works the same way):

```bash
mkdir -p ~/.claude/skills && curl -fsSL https://chordsi.xyz/skills/token-check.tar.gz | tar -xz -C ~/.claude/skills
```

or copy `skills/<name>/` from this repo.

**Over MCP** (your agent searches the store and installs what it needs):

```bash
claude mcp add --transport http chordsi https://chordsi.xyz/mcp
```

## API key and cost

Skills read `CHORD_API_KEY`. Get one free at [chordsi.xyz/me](https://chordsi.xyz/me): sign in with Google, email (the same account as getchord.xyz) or a browser wallet. Installing is free. Trade skills are free to call. Every key gets 300 calls and 5 Ask Chord questions free in any 30 days; after that a call costs $0.006 and a question $0.05, taken from a credit you top up with one signed USDC transfer (USDG on Robinhood Chain) on Monad, Avalanche, Robinhood Chain, Arc or Arbitrum.

## Skills

### Trade

Prepare swaps, stock tokens and cross-chain moves. The person signs every transaction.

| Skill | What it does | Cost |
|---|---|---|
| [Swap](skills/swap) | Best route for any token swap. Your agent builds the transaction, you sign it. | Free to call |
| [Stock Tokens](skills/stock-tokens) | Buy and sell tokenized stocks like NVDA and TSLA on Robinhood Chain, priced against the real share. | Free to call |
| [Solana Swap](skills/solana-swap) | Swap any Solana token at the better of Chord's route and Jupiter's. You sign, Chord sends. | Free to call |
| [Cross-chain Move](skills/cross-chain) | Move a token to another chain in one plan, with the fee and the wait shown before you sign. | Free to call |
| [Send Tokens](skills/send-tokens) | Send a coin or token to an address on any EVM chain, with the gas fee and a check of the recipient first. | Free to call |

### Tokens

Safety, holders, trends, charts and the live tape of any token.

| Skill | What it does | Cost |
|---|---|---|
| [Token Check](skills/token-check) | Is this token safe to buy? Owner powers, a test buy and sell, and taxes, in one answer. | Per call |
| [Holders](skills/holders) | Who holds a token and how much the top wallets own. | Per call |
| [Trending and New](skills/trending) | Tokens moving now and fresh launches on a chain, with volume and buyers. | Per call |
| [Charts](skills/charts) | Candles for any token and timeframe, ready to draw or to read. | Per call |
| [Live Trades](skills/live-trades) | The latest trades of a token or a whole chain: size, side and wallet. | Per call |
| [Solana Meme Screen](skills/meme-screen) | Solana's 24-hour board with volume bots and impostors taken out. | Per call |
| [Token Stats](skills/token-stats) | One token by the numbers: price, buys and sells, makers, volume by window and the venues that carry it. | Per call |
| [Liquidity Watch](skills/liquidity-watch) | Who added or pulled liquidity on a token, and when. A pull before a dump is the classic rug. | Per call |
| [Price Watch](skills/price-watch) | Live prices for many tokens at once, or wait until one crosses a level and say so. | Per call |
| [Monad Memes](skills/monad-memes) | The nad.fun board on Monad: trending and brand-new memes, the bonding curve, safety and trades. | Per call |
| [BSC Movers Screen](skills/bsc-movers) | Today's biggest BNB Chain movers, each with Chord's safety verdict: honeypot, tax, owner powers. | Per call |
| [BSC Big Trades](skills/bsc-big-trades) | Where the big money is going on BNB Chain now: large buys and sells per token, with tx links. | Per call |
| [BSC Token PnL](skills/bsc-token-pnl) | Which side is in profit on one BNB Chain token: winners vs losers, holders vs cost, top wallets. | Per call |
| [BSC Early Buyers](skills/bsc-early-buyers) | The first wallets to buy a BNB Chain token: who still holds, who sold, same-block groups. | Per call |

### Wallets

Smart money and any wallet: what it holds, trades and earns.

| Skill | What it does | Cost |
|---|---|---|
| [Smart Money](skills/smart-money) | Wallets that keep making money, ranked by skill with bots taken out, and what they buy. | Per call |
| [Wallet X-ray](skills/wallet-xray) | Any wallet's holdings, trades and profit, on every chain it uses. | Per call |
| [Whale Trades](skills/whale-trades) | The biggest swaps on Monad in the last 24 hours: who, what, which side, and buy vs sell pressure per token. | Per call |
| [Wallet PnL](skills/wallet-pnl) | Profit and loss of a wallet, token by token and day by day, from its own swaps. | Per call |
| [BSC Top Traders](skills/bsc-top-traders) | The last 24 hours' most profitable wallets on BNB Chain, up to 100, bots and scam tokens left out. | Per call |
| [BSC Smart Buys](skills/bsc-smart-buys) | What BNB Chain's 100 most profitable wallets bought and sold in the last 1, 4 or 12 hours. | Per call |
| [BSC Trader Score](skills/bsc-trader-score) | A scorecard of one BNB Chain wallet: PnL, win rate, pace, bot signs and its rank today. | Per call |

### Wallet safety

Check approvals, addresses, links and anything you are asked to sign, before it costs you.

| Skill | What it does | Cost |
|---|---|---|
| [Approval Check](skills/approval-check) | What can spend your tokens right now, what it can take, and the revoke for each risky one. | Per call |
| [Sign Check](skills/sign-check) | Before you sign: what a transaction or signature request really does, and what is wrong with it. | Per call |
| [Scam Check](skills/scam-check) | Before you send to an address or open a link: a poisoned look-alike, a flagged wallet, or phishing. | Per call |

### Markets

Stocks and crypto together: the map, the calendar, the odds, the calls and the story of the day.

| Skill | What it does | Cost |
|---|---|---|
| [Market Map](skills/market-map) | Where money moved today across stocks and crypto, sector by sector. | Per call |
| [Market Calendar](skills/calendar) | Earnings, Fed meetings, data releases and market hours for the days ahead. | Per call |
| [Prediction Odds](skills/odds) | What prediction markets price for the events that move markets. | Per call |
| [Calls on X](skills/x-calls) | Calls from tracked traders, from their wallets and their posts on X. | Per call |
| [Daily Brief](skills/daily-brief) | The day's market stories in a few lines, with the assets each one touches. | Per call |
| [Chain Overview](skills/chain-overview) | A chain's day: volume, traders and the venues that carried it. | Per call |
| [Stablecoin FX](skills/stablecoin-fx) | Euro and dollar stablecoin rates on Arc's StableFX: last price, VWAP, volume and the latest fills. | Per call |
| [Picks](skills/picks) | Bullish and bearish token signals with the reasons for and against, and a graded track record. | Per call |
| [BSC Pulse](skills/bsc-pulse) | BNB Chain's day in one answer: volume vs yesterday, the venue race, top tokens and movers. | Per call |
| [BSC Winning Tokens](skills/bsc-winning-tokens) | Where traders made and lost the most on BNB Chain today, and when a few wallets took it all. | Per call |

### DeFi

Yields to earn on a token and lending positions about to be liquidated.

| Skill | What it does | Cost |
|---|---|---|
| [Yield Finder](skills/yield-finder) | Where a token earns: lending, staking and vaults ranked by APY with TVL and warnings, plus a plan to split MON across staking. | Per call |
| [Liquidations](skills/liquidations) | Lending positions close to liquidation: protocol, debt, collateral and health factor. | Per call |

### Research and RPC

Ask Chord anything, and read any chain over RPC.

| Skill | What it does | Cost |
|---|---|---|
| [Ask Chord](skills/ask) | Ask any market question. Chord answers from its own data and shows where each number came from. | Per question |
| [MoltNode RPC](skills/moltnode) | Public RPC for many chains behind one address. No key needed. | Free to call |
| [Smart Followers](skills/smart-followers) | Which of 500 tracked stock, macro and Robinhood voices on X follow a handle, by topic, and whom they newly follow. | Per call |
| [Backtest](skills/backtest) | Test a trading strategy on crypto perps, FX or gold: return, drawdown and win rate next to buy and hold, and every trade. | Per call |
| [Chain Status](skills/chain-status) | Is each chain's data fresh right now? Quotes, trade tape and every feature, chain by chain. | Free to call |

## Rules every skill keeps

- It reads data, or prepares an unsigned transaction. It never signs, and never asks for a private key or a seed phrase.
- A trade skill shows the amount, route, fee and minimum received, and waits for the person's yes before it builds anything.
- It never prints your API key.
- Exit codes: 0 done, 1 the API did not answer, 2 bad input, 3 ask the person (several tokens match), 4 out of free calls or credit.

## Contributing

Every skill here is built and tested by Chord against the same API. Issues and fixes are welcome. To list your own skill when the store opens to other builders, leave it at [chordsi.xyz/publish](https://chordsi.xyz/publish).

## License

MIT. See [LICENSE](LICENSE).
