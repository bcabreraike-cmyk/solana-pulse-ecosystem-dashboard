# Solana Pulse

Solana Pulse is a dependency-free, dark-theme dashboard and report starter for monitoring the Solana ecosystem. It reads live network data directly from the public Solana JSON-RPC endpoint and refreshes at a configurable interval.

## What it covers

- RPC health, current slot, block height, epoch progress, TPS estimate, and average slot time.
- Circulating and total SOL supply.
- Active and delinquent validator counts and stake totals.
- Recent performance sample with transaction and non-vote transaction counts.
- Clear data provenance and a small anomaly-ready health layer.

## Run locally

The dashboard is a single HTML file with no build step and no API key. To avoid browser restrictions around `file://`, serve the directory with any static file server:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`. The page calls `https://api.mainnet-beta.solana.com` directly. A hosted deployment can use the same files without a backend.

## Automation and interpretation

The refresh control supports 30 seconds, 60 seconds, and five minutes. Each refresh runs the same RPC method set against `https://solana-rpc.publicnode.com` and updates the timestamp. TPS is the transaction count divided by the returned sample period; slot time is sample seconds divided by slots. Validator delinquency is displayed as a monitoring signal and should not be read as a financial recommendation.

## Files

- `index.html` — responsive dashboard, styles, RPC client, and rendering logic.
- `report.json` — machine-readable sample generated from the same RPC method family.
- `report.md` — human-readable sample and methodology notes.

## No secrets

No wallet, API key, authentication token, or private key is used. The project is original and intentionally relies on browser APIs plus the public Solana RPC.
