# Filter endpoints re-measured, 2026-12-26

**Why.** The recorder read almost nothing on Arbitrum from 2026-12-23 08:08 UTC. Tenderly's Arbitrum gateway had closed to
keyless use, and arb1.arbitrum.io answered the recorder with HTTP 429, so the filtered feed had nowhere else to go.

**Method.** From a home connection, about 19:20 to 19:40 UTC:
1. The live watched list as sender, over one chunk of blocks ending two minutes behind the tip, sent to every endpoint of
   a chain. The replies were compared by transaction hash and log index.
2. The largest list below (real addresses padded with random ones), three tries, alternating receiver and sender.

**Not measured:** any of these from Cloudflare, where the recorder runs. A provider can answer a home connection and refuse
a shared data-centre address, as arb1 does. The recorder's `recorded24h` shows the result after a deploy.

| Chain | Endpoint | Blocks | Addresses | 3 tries | Same logs as the others |
|---|---|---|---|---|---|
| Ethereum | ethereum-rpc.publicnode.com | 100 | 1,000 | 3/3 | yes, 358 of 358 over 50 blocks |
| Ethereum | eth.api.pocket.network | 100 | 1,000 | 3/3 | yes, 358 of 358 over 50 blocks |
| Ethereum | rpc.mevblocker.io | 50 | 1,000 | 2/3, one timeout | not compared (timed out) |
| Base | base.api.pocket.network | 1,000 | 1,000 | 3/3 | yes, 3 of 3 |
| Base | base.public.blockpi.network/v1/rpc/public | 1,000 | 1,000 | 3/3 | yes, 3 of 3 |
| Arbitrum | arb1.arbitrum.io/rpc | 1,200 | 997 | 3/3 | yes, 16 of 16 |
| Arbitrum | arb-one.api.pocket.network | 5,000 | 997 | 3/3 | yes, 16 of 16 over 1,200 blocks |
| Avalanche | avax.api.pocket.network | 1,800 | 1,000 | 3/3 | yes, 21 of 21 |
| Polygon | poly.api.pocket.network | 1,200 | 1,000 | 3/3 | yes, 113 of 113 |
| Optimism | op.api.pocket.network | 1,500 | 1,000 | 3/3 | yes, 2 of 2 |
| Optimism | optimism.public.blockpi.network/v1/rpc/public | 1,500 | 1,000 | 3/3 | yes, 2 of 2 |
| Tron | tron.api.pocket.network | 600 | 700 (1,000: HTTP 400 "too complex/large") | 3/3 | yes, 1,196 of 1,196 |

**100 blocks only** (3/3 at 1,000 addresses, 997 on Arbitrum): drpc on Base, Arbitrum, Avalanche, Polygon and Optimism;
Sentio on the same five, where it had served 1,000 to 5,000 blocks in October. api.avax.network answered 100 blocks once
with the live list.

**Did not qualify for Arbitrum:** publicnode (HTTP 403, wants a token two minutes behind the tip), 1rpc.io (50 blocks), Blast (10 blocks), OnFinality (HTTP 429),
zan.top (wants an account), meowrpc (no eth_getLogs), nodies (HTTP 403 to a large request), SubQuery and blockpi (no answer).
