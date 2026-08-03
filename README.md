# PNPScan

Public block explorer UI for PointPay Chain (BscScan-style static SPA).

| | |
|--|--|
| **Live testnet** | https://testnet-explorer.pointpay.exchange/ |
| **Join testnet** | https://testnet-explorer.pointpay.exchange/join.html |
| **Chain repo** | https://github.com/pointpay-hub/pointpay-chain |

Mainnet explorer hostname (after ceremony): https://explorer.pointpay.exchange/

## Files

Static SPA — open `index.html` or serve with any static host. No build step.

| File | Purpose |
|------|---------|
| `index.html` / `app.js` / `styles.css` | Explorer UI |
| `tools.js` | BscScan-style dev tools (converters, API docs, tx tools) |
| `join.html` | Operator onboarding — run a full node |
| `genesis.json` / `peers.json` | Testnet join metadata (verify checksums in chain repo) |

Deploy to nginx root on the chain host — see `pointpay-chain` → `scripts/ops/65-deploy-pnpscan-testnet.mjs`.
