# Holosol x402 v2 Endpoint Reference

Always verify live routes and current pricing from `https://holosol.xyz/.well-known/x402.json` before paying.

## Primary Live Origins

- **SuperRPC Solana** (`POST https://holosol.xyz/rpc`): JSON-RPC 2.0; free `getVersion`, paid reads via x402 v2 (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` and EVM USDC).
- **SuperRPC EVM** (`POST https://holosol.xyz/evm/<chain>`): Slugs `base`, `ethereum`, `arbitrum`, `optimism`, `polygon`, `avalanche`, `bnb`, `monad`, `sei`, `xlayer`, `hyperevm`, `elysium`, `robinhood`; free `eth_chainId`.
- **Zero-SDK Claim** (`GET` / `POST https://holosol.xyz/x402/claim`): Exchange a confirmed on-chain transfer for a reusable `/s/<token>` session URL.
- **Hosted MCP** (`POST https://holosol.xyz/mcp`): Streamable HTTP MCP (`initialize` and `tools/list` free).
- **Pulse Telemetry** (`POST https://holosol.xyz/pulse/api/x402/stream/players`): Paid JSON telemetry (`POST` with `{}`); free live SSE at `https://holosol.xyz/pulse/sse`.
- **FTL Solana DeFi** (`GET https://ftl.holosol.xyz/api/x402/games`): Free JSON catalog listing paid `POST https://ftl.holosol.xyz/api/x402/game/*` routes.

## Client Interop Endpoint Notes (`@x402/*` v2.34+)

- **Facilitator alignment**: live facilitators (`facilitator.payai.network`, `facilitator.kobaru.io`, `facilitator.ultravioletadao.xyz`, `x402.dexter.cash`) publish supported v2 kinds and Solana `feePayer` keys at `<facilitator>/supported`.
- **Adapter repository**: MIT drop-in wrappers for `viem`, `ethers`, `@solana/web3.js`, `web3.py`, `solana-py`, and Go live at `https://github.com/staccDOTsol/holosol-adapters`.
