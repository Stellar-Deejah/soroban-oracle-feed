# 📡 Soroban Oracle Feed

A modular, production-grade price oracle system for the Stellar/Soroban
ecosystem. Provides reliable on-chain asset price data for DeFi protocols,
lending markets, and any dApp that needs trustworthy external price feeds.

Three components work together: an on-chain aggregator contract, an
off-chain feeder service, and a React hooks SDK for easy consumption.

---

## 🏗️ Technical Architecture

- **Oracle Contract:** Rust + Soroban SDK — stores latest price per asset,
  tracks round numbers for update ordering, enforces staleness thresholds,
  restricts submissions to authorized feeder addresses
- **Price Feeder Service:** Node.js daemon fetching prices from Binance,
  Coinbase, and CoinGecko, applying median or TWAP aggregation, then
  submitting signed price update transactions to the contract every
  configurable interval (e.g., 60 seconds)
- **Consumer Hooks:** `useOraclePrice(asset)` and `useOracleFeed(assets[])`
  React hooks reading on-chain prices via Soroban RPC, with automatic
  refresh, staleness warnings, and loading/error states built in
- **Aggregation Strategies:** Pluggable — ships with median (outlier
  resistant) and TWAP (time-weighted average); extend with your own

---

## 🌊 Drips Wave Program

This repository participates in the **Drips Wave Program**. Earn real
monetary rewards for resolving scoped issues each week.

### How to Participate

**Step 1 — Register**
Go to [drips.network/wave/stellar](https://www.drips.network/wave/stellar)
and sign in with your GitHub account.

**Step 2 — Browse Issues**
Issues are labeled by complexity tier:

| Label | Base Points | Examples |
|---|---|---|
| `wave:trivial` | 100 pts | Add a new price source adapter, fix logging |
| `wave:medium` | 300 pts | Build TWAP aggregation, add PriceCard component |
| `wave:high` | 600 pts | Implement multi-source circuit breaker, contract upgrade path |

**Step 3 — Apply First**
Open the Drips Wave dashboard, find your issue, and click **Apply**.
Do not submit a PR before your application is approved by a maintainer.

**Step 4 — Build and Test**
For contract changes: `cargo test`
For feeder/hooks changes: `npm test`
Reference `docs/ARCHITECTURE.md` to understand the full data flow.

**Step 5 — Earn Your Share**
After your PR is merged and the issue is resolved on Drips, your Points
are locked. At Wave end, your share of the reward pool is calculated and
sent to your wallet after KYC verification on Drips.

> 💡 Adding a new price source (e.g., Kraken or OKX) is a perfect
> `wave:trivial` task — the source interface is simple and well-documented.

---

## 📁 Project Structure
```
soroban-oracle-feed/
├── contracts/oracle/
│   └── src/
│       ├── lib.rs              # Contract entry point
│       ├── prices.rs           # Price storage and retrieval
│       ├── admin.rs            # Authorized feeder management
│       ├── aggregator.rs       # On-chain round tracking
│       ├── events.rs           # PriceUpdated event definitions
│       └── errors.rs           # Error codes
├── feeder/src/
│   ├── sources/                # Binance, Coinbase, CoinGecko adapters
│   ├── aggregator/             # Median and TWAP strategies
│   ├── utils/                  # RPC client, wallet signer, logger
│   └── index.ts                # Feeder daemon entry point
├── frontend/src/
│   ├── components/
│   │   ├── PriceCard/          # Single asset price display
│   │   ├── PriceFeed/          # Multi-asset price ticker
│   │   └── OracleStatus/       # Feeder health and last update time
│   └── hooks/
│       ├── useOraclePrice.ts   # Read single asset price
│       └── useOracleFeed.ts    # Subscribe to multiple asset prices
├── scripts/                    # Deploy oracle, register assets
├── docs/                       # Architecture, contract API, feeder setup
└── README.md
```

## ⚡ Quick Start

**Deploy the oracle contract:**
```bash
./scripts/deploy-oracle.sh --network testnet
./scripts/register-assets.sh --assets XLM,USDC,BTC,ETH
```

**Start the price feeder:**
```bash
cd feeder
cp .env.example .env  # Add RPC URL, contract ID, feeder secret key
npm install && npm run start
```

**Consume prices in your dApp:**
```tsx
import { useOraclePrice } from 'soroban-oracle-feed/hooks';

function PriceDisplay() {
  const { price, isStale, lastUpdated } = useOraclePrice('XLM/USDC');
  return <span>{isStale ? '⚠️' : '✅'} XLM: ${price}</span>;
}
```

## 🤝 Contributing

Claim issues on the Drips Wave dashboard before opening any PR.
See `docs/FEEDER_SETUP.md` to run a local feeder against testnet.