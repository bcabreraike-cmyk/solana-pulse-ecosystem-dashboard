# Solana Pulse — sample report

**Sample date:** 2026-08-13  
**Source:** Solana mainnet public JSON-RPC (`https://api.mainnet-beta.solana.com`)

## Snapshot

| Metric | Value |
| --- | ---: |
| RPC health | `ok` |
| Slot | 439,087,844 |
| Block height | 417,139,352 |
| Epoch | 1,016 — 40.7% through the epoch |
| Estimated TPS | 4,512.6 |
| Average slot time | 0.417 seconds |
| Active validators | 688 |
| Delinquent validators | 9 |
| Circulating supply | 582,613,952.99 SOL |
| Total supply | 632,135,573.88 SOL |

## Performance sample

The RPC returned a 60-second sample at slot 439,087,822 with 144 slots, 270,753 total transactions, and 172,070 non-vote transactions. The dashboard derives the TPS estimate as `numTransactions / samplePeriodSecs` and average slot time as `samplePeriodSecs / numSlots`.

## Methodology

The live page calls `getHealth`, `getSlot`, `getBlockHeight`, `getEpochInfo`, `getSupply`, `getVoteAccounts`, and `getRecentPerformanceSamples`. The page has no backend, API key, wallet connection, or external dependency. A future scheduled job can persist the same JSON response and compare snapshots for anomaly detection such as TPS drops, slow slots, or rising delinquency.

The snapshot is provided as a sample; values on the dashboard are refreshed from RPC at runtime.
