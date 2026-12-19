---
name: holosol-x402
description: Discovers, verifies, and calls Holosol x402 v2 multi-chain Solana and EVM JSON-RPC endpoints, FTL Solana DeFi routes, and Pulse streams from Lucid Agents. Use when an agent needs pay-per-call Solana or EVM RPC without API keys, uncapped batch reads (getMultipleAccounts or eth_getLogs), x402 v2 Bazaar quote verification, or zero-SDK session claim URLs.
---

# Holosol x402 v2 Multi-Chain RPC & Data Client

Connects a Lucid Agent to live pay-per-call Solana and 13 EVM JSON-RPC endpoints, FTL Solana DeFi routes, and Pulse telemetry using the official x402 v2 client stack (`@x402/fetch`, `@x402/core`, `@x402/svm`, `@x402/evm`, `@x402/extensions` v2.34+) or zero-SDK session URLs.

## Prerequisites and Safety Rules

- Runtime source of truth: fetch `https://holosol.xyz/.well-known/x402.json` and inspect live `HTTP 402` `PAYMENT-REQUIRED` headers before paying. Never hardcode token prices or facilitator fee payers from prose.
- Spending guard: before signing any real payment payload, enforce a per-request cap (`amount` in base units) and confirm with the operator if wallet spend is not explicitly pre-authorized.
- Secret hygiene: load signers from environment variables or a managed wallet provider; never print private keys, seed phrases, or raw authorization secrets to logs.

## Workflow

### Step 1: Discover Live Chains and Quote Terms

Fetch the canonical discovery manifest and run an unpaid probe against the target route.

1. `GET https://holosol.xyz/.well-known/x402.json` to resolve supported `chains[]` (`solana` plus 13 EVM slugs), `rpcEndpoint`, and `caip2` IDs.
2. Send an unpaid `POST` to the chosen route (for example `https://holosol.xyz/rpc` or `https://holosol.xyz/evm/base`) with a standard JSON-RPC 2.0 body.
3. Decode the base64 `PAYMENT-REQUIRED` header via `x402HTTPClient.getPaymentRequiredResponse()` from `@x402/core/http`.
4. Validate the decoded challenge with `validatePaymentRequired()` (`@x402/core/schemas`) and, when inspecting discovery metadata, `validateDiscoveryExtensionSpec()` (`@x402/extensions/bazaar`).

Completion criterion: you have a schema-valid v2 `PaymentRequired` object containing `accepts[]` and a live `amount` within your spend cap.

### Step 2: Select the Payment Rail Branch

Choose the branch that matches the agent's wallet and runtime. For chain slugs, CAIP-2 IDs, and endpoint-specific notes, read [references/endpoints.md](references/endpoints.md).

- **Branch A (Official `@x402/fetch` per-call signing, Solana or EVM)**:
  - Requires `@x402/fetch`, `@x402/core`, plus `@x402/svm` (`registerExactSvmScheme`) for Solana USDC or `@x402/evm` (`registerExactEvmScheme`) for Base/EVM USDC.
  - When registering `@x402/evm` against `https://holosol.xyz/rpc`, pass a `paymentRequirementsSelector` preferring `eip155:8453` (Base USDC) over `eip155:1` if the agent holds Base USDC.
  - Skip any `accepts` entry missing required signer metadata (for example `extra.feePayer` on Solana or EIP-712 `extra.name`/`extra.version` on EVM) before calling `createPaymentPayload`.
  - Wrap `fetch` with `wrapFetchWithPayment(fetch, client)` so the retry attaches `PAYMENT-SIGNATURE`.
- **Branch B (Zero-SDK Plain Session URL for unmodified RPC libraries)**:
  - Use when calling standard `viem`, `ethers`, `@solana/web3.js`, `web3.py`, `solana-py`, `cast`, or `solana-cli` without x402 middleware.
  - Fetch `GET https://holosol.xyz/x402/claim` and inspect live `minDepositUsd`, `microDepositExamples`, `methodWeights`, `requestSchema`, treasury addresses, and supported chains/assets (cross-check `pricing`/`methodWeights` from `/.well-known/x402.json`). Derive the minimum deposit and expected number of reads for your planned method from those live fields; do not assume fixed dollar amounts or read counts. Stop if the live terms cannot be retrieved or parsed.
  - After sending an on-chain deposit that meets the live minimum to a discovered treasury address, `POST https://holosol.xyz/x402/claim` with `{"chain":"<slug>","txSig":"..."}` (Solana) or `{"chain":"<slug>","txHash":"0x..."}` (EVM) to receive a reusable session URL (`https://holosol.xyz/s/<token>` or `https://holosol.xyz/s/<token>/evm/<chain>`).
- **Branch C (Hosted Streamable HTTP MCP)**:
  - Point MCP-capable agents to `https://holosol.xyz/mcp` (SuperRPC) or `https://ftl.holosol.xyz/mcp` (Solana DEX analytics). Run `initialize` and `tools/list` free before invoking paid tools.

Completion criterion: the chosen branch is configured with an explicit spend ceiling and validated target network.

### Step 3: Execute and Verify Settlement

1. **Branch A dry-run (per-call signing only)**: when integrating a new route through `@x402/fetch`, intercept the second fetch call to confirm `PAYMENT-SIGNATURE` decodes cleanly via `decodePaymentSignatureHeader()` and passes `validatePaymentPayload()` before enabling live spend.
2. **Branch B session verification (no x402 interception)**: there is no x402 retry or `PAYMENT-SIGNATURE` on a prepaid `/s/<token>` URL. Verify the session with the same unmodified RPC library by sending a read-only/free-probe request (`getVersion` on Solana or `eth_chainId` on EVM) to the returned session URL; require HTTP `200` and a valid JSON-RPC `result` with no `-32xxx` error, and confirm the session's TTL/credit terms from the claim response. Never require or expect `PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE`, or `PAYMENT-RESPONSE` on this branch.
3. On live execution for any branch, verify HTTP `200` JSON-RPC/API output (`result` present, no `-32xxx` error) and record any `PAYMENT-RESPONSE` header settlement receipt via `decodePaymentResponseHeader()` when the branch uses x402.

## Failure Handling

- **HTTP `402` on retry**: check `PAYMENT-REQUIRED` `error` text, verify wallet USDC balance on the selected CAIP-2 network, and verify the facilitator advertised in `extra.facilitator` supports `(exact, network)` at `<facilitator>/supported`.
- **No matching scheme/network (`wrapFetchWithPayment` error)**: some product sub-endpoints (for example FTL Solana game routes) may advertise Solana USDC only; switch to `@x402/svm` or obtain a session token via Branch B.
- **RPC upstream error or rate limit**: do not retry blindly in a loop; inspect the JSON-RPC error code and recover on the same requested CAIP-2 chain by retrying another advertised provider or an equivalent read method. Never fall back to a different chain, and if recovery fails report the exact HTTP status, body, and requested chain/CAIP-2.

## Stopping Criteria

Stop and return results when:
1. Live discovery (`/.well-known/x402.json`) and `402` challenge parsing succeeded without schema errors.
2. Branch A dry-run `PAYMENT-SIGNATURE` validation passed (integration/audit mode), or the selected branch's paid JSON-RPC/API call returned HTTP `200` with verified output (execution mode), including a verified Branch B session URL call without x402 headers.
