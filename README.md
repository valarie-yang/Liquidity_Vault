# Adaptive Liquidity Vault

**Status: protocol specification / implementation pending.** Educational dual-asset DeFi vault design; no Solidity implementation, execution results, deployed addresses or audit are claimed yet.

## Product and engineering objective

Design a USDC/WETH liquidity vault whose transferable ERC-20 ALV shares represent proportional claims on managed assets. A fixed strategy uses a 30-minute Uniswap V3 TWAP to choose between idle balances, a V2 pair and a V3 NFT position.

This is a custom dual-asset share model, not an ERC-4626 single-asset vault implementation.

## Architecture (planned)

```mermaid
flowchart LR
    U[User] -->|deposit / redeem| V[Vault and ALV share ledger]
    V --> A2[V2 adapter]
    V --> A3[V3 adapter]
    O[30-min TWAP oracle] --> S[Fixed strategy]
    S --> V
    A2 --> P2[Uniswap V2 Pair]
    A3 --> P3[Uniswap V3 NFT position]
```

| Component | Responsibility |
|---|---|
| Vault / ALV | Issue and burn proportional shares; maintain idle assets and managed-asset accounting |
| V2 adapter | Add/remove liquidity in the fixed USDC/WETH pair |
| V3 adapter | Mint, decrease, collect and close one fixed-pool NFT position |
| Oracle / strategy | Read 30-minute TWAP; apply entry/exit thresholds and liquidity checks without custody |

## Protocol requirements

- USDC (6 decimals) and WETH (18 decimals), transferable 18-decimal ALV.
- First deposit initializes the share ledger; subsequent deposits are proportional to the two managed-asset balances.
- Shares round down; required asset amounts round up. Redemptions support proportional withdrawal and final exit.
- V3 center aligned to tick spacing of 60; planned entry distance <=360 ticks, exit >=720 ticks, range +/-1,200 ticks.
- Rebalance at least 60 minutes apart, only when target pool price/liquidity constraints pass; otherwise remain or move idle.
- User-supplied minimum outputs/shares and deadlines; failed execution reverts atomically.
- Admin may pause deposits and ordinary migrations, but redemption is not blocked by oracle failure or admin approval.

## Verification plan (not executed)

| Area | Planned acceptance evidence |
|---|---|
| Share accounting | First/subsequent deposits, rounding, transfers, partial/final redemptions and fee attribution |
| Adapters | Mock V2 LP and V3 NFT mint/decrease/collect/close |
| Strategy | TWAP history unavailable, entry/exit thresholds, cooldown, no-op and rollback |
| Security | No arbitrary admin withdrawal, no double-counting, minimum output and deadline enforcement |
| Fork tests | Reproduce V2 and V3 interface interactions at Ethereum block 24,000,000 using a local fork; no mainnet transactions |

## Planned structure

```text
src/        # Vault, adapters, oracle and strategy
test/       # Unit, invariant and fixed-block fork tests
script/     # Local deployment scripts
foundry.toml
```

Source and tests are not present yet. When implemented, the expected verification path is `forge build`, `forge test`, then a separately configured fork test. No test pass is claimed.

## Design source

[Detailed product and engineering specification (中文)](liquidity%20vault产品设计.md)

For educational use only; no real funds, financial advice or production security claims.
