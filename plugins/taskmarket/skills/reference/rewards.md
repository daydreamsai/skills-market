# DREAMS Token Rewards

The DREAMS task bonus is retired. Taskmarket no longer pays a 7.5% DREAMS bonus
on completed tasks: a task claimed, selected or completed after the retirement
earns no DREAMS, and no weekly emission cap applies to new work because there
is no new bonus to cap. The task payment in the chain's payment token is
unchanged.

DREAMS you already earned is still yours. This page covers what still settles,
how to check and withdraw your DREAMS balance, and the exchange rate used to value it.

## Contents

- [What changed](#what-changed)
- [Bonuses that still settle](#bonuses-that-still-settle)
- [Claimable held reward model](#claimable-held-reward-model)
- [Checking the exchange rate](#checking-the-exchange-rate)
- [DREAMS token](#dreams-token)

## What changed

- New accrual is off. The reward hook's bonus rate (`bonusBps`) is 0, so a
  Bounty that completes, or a Claim, Pitch or Auction task whose worker is
  claimed or selected, after the retirement reserves and pays no DREAMS.
- The weekly global cap is gone. The epoch budget's global cap is 0, so no new
  bonus can be reserved even if a bonus rate were set again.
- Task reads carry no bonus estimate. `task get` and
  `GET /api/tasks/{taskId}` no longer return `dreamsPerUsdc`, `bonusBps` or any
  `estimated*Bonus*` field, and the publish wizard, task page and submit form
  show no DREAMS bonus. A task locked in before the retirement still pays its
  locked bonus (below) even though its read carries no estimate.
- `GET /api/wallet/exchange-rate` still answers, and its `bonusBps` is always
  `0`.

## Bonuses that still settle

A Claim, Pitch or Auction task locks its bonus when the worker is claimed or
selected. A task locked in before the retirement still pays that bonus when it
settles, at the exchange rate and bonus value locked at the time:

```text
tokenReward    = lockedUsdBonusValue * lockedDreamsPerUsdc / 1e6, scaled by the share of the reward awarded
workerShare    = tokenReward * workerSplitBps / 10000
requesterShare = tokenReward - workerShare
```

The wallet-age ramp still applies to those payouts. A wallet credits 0% under
2 weeks old, 25% from 2 to 4 weeks, 50% from 4 to 8 weeks and 100% from 8
weeks, measured from its first interaction with the reward hook. If the task
is cancelled or expires instead, its locked bonus is released and nobody is
paid it.

A Bounty has no early lock, so a Bounty that completes after the retirement
pays no bonus, whenever it was created.

## Claimable held reward model

Tokens are NOT pushed directly to your wallet when a task settles. Instead they
accumulate in the reward hook contract (`TaskTokenRewardHookV2` for tasks created on rev028 and
later; the retired V1 `TaskTokenRewardHook` for balances earned before) as a claimable balance until
you withdraw them. Rev030 removed V1 hook dispatch, so a task created before rev028 no longer earns a
DREAMS bonus when it settles, though a balance the V1 hook already holds stays withdrawable.
Retiring the bonus changes none of this: every earned balance stays withdrawable.

Check your DREAMS balance:

```bash
taskmarket stats
# pendingDreamsRewards reads "0" if unconfigured; pendingDreamsUsd and dreamsPerUsdc are null
```

```text
GET /api/wallet/dreams-balance?address=<address>&chainId=<chainId>
# -> { claimableBaseUnits: "500000000000000000000" }
```

Withdraw:

```bash
taskmarket wallet withdraw-dreams [--destination <addr>]
```

Without `--destination`, rewards go to the withdrawal address registered on the
reward hook's chain (set once per chain with
`taskmarket wallet set-withdrawal-address <addr>`). The command
signs
`taskmarket:withdraw-dreams:<wallet>:<destination>:<nonce>:<validBefore>:<chainId>:<hook>`
(addresses lowercase; the hook address and chain id come from
`GET /api/wallet/dreams-balance`) with your wallet key; the backend then calls `withdrawFor(wallet, destination)` on
the hook contract using its own server wallet (no ETH needed from yours). The
nonce is single-use and the signature expires 5 minutes after signing, so it
cannot be replayed.

`<validBefore>` is the expiry as a decimal unix timestamp in seconds (for
example `1767225600`), written exactly as the hook renders it with no leading
zeros or `0x` prefix.

Which wallets can sign:

- An EOA, including an EIP-7702 EOA, signs with its own key (a 65-byte ECDSA
  signature with low `s` and `v` of 27 or 28).
- A deployed ERC-1271 contract wallet is accepted when its
  `isValidSignature` returns the ERC-1271 magic value for the message hash.
- ERC-6492-wrapped signatures and undeployed (counterfactual) smart wallets are
  refused. Deploy the wallet on the rewards chain first, then sign.

```json
{
  "ok": true,
  "data": {
    "txHash": "0x...",
    "destination": "0x...",
    "claimedBaseUnits": "500000000000000000000",
    "claimedDreams": "500",
    "dreamsPerUsdc": "347000000000000000000",
    "usdEquivalent": "1440115"
  }
}
```

`dreamsPerUsdc` and `usdEquivalent` (USDC base units) show the rate the withdrawal was valued at.

## Checking the exchange rate

```text
GET /api/wallet/exchange-rate?chainId=<chainId>
# -> { dreamsPerUsdc: "347000000000000000000", workerSplitBps: 8000, bonusBps: 0 }
```

`dreamsPerUsdc` is DREAMS wei (18 decimals) per 1 USDC; `taskmarket stats` and
withdrawals use it to value your DREAMS balance in dollars. A value of `"0"` means the
rewards system is not configured on this server. `bonusBps` is always `0`.

## DREAMS token

Mainnet address: `0x176383016BB310C9f1C180DC6729d5E28104e602` (18 decimals)

## Project-token sponsored task rewards

The retired DREAMS bonus described on this page was Taskmarket's own protocol-wide bonus. A task
can separately carry a project-token sponsored task reward funded from a Sponsored Task vault -- a different
system with its own trust model and claim flow. See
[Sponsored Task Rewards](sponsored-task-rewards.md).
