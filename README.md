# Adaptive Liquidity Vault

| Version | Date | Changes |
|---|---|---|
| V2.0 | 2026-12-13 | Isolated positions, holder-directed migration, local shares and a V3 range check |
| V1 | 2026-12-06 | Shared vault with transferable shares and administrator-directed allocation |

**Specification only.** Implementation, verification and deployment are pending. [产品设计](liquidity%20vault产品设计.md)

A USDC/WETH holder can move one position between Uniswap V2 and V3 without moving anyone else's capital. Each position has its own inventory and redemption fraction. A holder can exit either venue without an oracle reading.

## 1. Position model

One vault holds many positions. Each successful deposit allocates a new, monotonically increasing ID starting at 1. The caller is its permanent holder. EOAs and smart wallets have identical rights. There is no administrator, operator approval, upgrade, global pause, platform fee, automatic execution or swap route.

Each ID starts with `1e18` raw shares (one whole local share). Shares have meaning only within that ID. No ALV token, transfers, subsequent deposits into the same ID or cross-position claims. A position in a narrow range can have a different asset mix from a full-range position even if both started with the same amounts.

| Mode | Backing in addition to idle balances | Allowed destinations |
|---|---|---|
| Idle (0) | None | V2, V3 |
| V2 (1) | Allocated Pair LP units | Idle, V3 |
| V3 (2) | One Position Manager NFT | Idle, V2, V3 with changed bounds |
| Closed (3) | None | Terminal |

Partial redemption preserves the mode. Full redemption closes any live position. An unknown ID is distinct from a closed position. Keep the holder and ID for history. Clear all balances, shares, liquidity references and bounds on closure. Clear obsolete venue fields on every transition.

## 2. Integration boundary

Target Solidity 0.8.28, OpenZeppelin Contracts 5.x (pin an exact release before building) and Foundry. Use minimal ABI interfaces compatible with 0.8.28 for deployed Uniswap contracts. Keep legacy protocol implementations outside the build.

Ethereum mainnet bindings (chain ID 1), fixed in the implementation:

| Component | Address |
|---|---|
| USDC (U, 6 decimals) | `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48` |
| WETH (W, 18 decimals) | `0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2` |
| V2 Pair | `0xb4e16d0168e52d35cacd2c6185b44281ec28c9dc` |
| V2 Router02 | `0x7a250d5630b4cf539739df2c5dacb4c659f2488d` |
| V3 execution pool (0.30%) | `0x8ad599c3a0ff1de082011efddc58f1908eb6e6d8` |
| V3 reference pool (0.05%) | `0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640` |
| V3 NonfungiblePositionManager | `0xc36442b4a4522e871399cd717abdd847ab11fe88` |

Before accepting deposits verify chain, deployed code, decimals, factory-derived pair and pools, token0 = U, token1 = W, fees and execution spacing 60 at deployment. Reject misconfiguration with `InvalidConfiguration()`. No caller-supplied router, oracle, recipient or arbitrary calldata. Use separate harnesses for mocks.

## 3. Proposed API

All token amounts use raw units, all deadlines Unix seconds. Every write rejects a timestamp **greater than** its deadline. All writes share a reentrancy guard. Only the recorded holder may change an existing position.

```solidity
struct Plan {
    uint8 target;
    int24 lower;
    int24 upper;
    uint256 minExitU;
    uint256 minExitW;
    uint256 minEnterU;
    uint256 minEnterW;
    uint256 deadline;
}

function deposit(uint256 amountU, uint256 amountW, uint256 deadline)
    external returns (uint256 id);

function rebalance(uint256 id, Plan calldata plan) external;

function redeem(uint256 id, uint256 shares, uint256 minU,
    uint256 minW, uint256 deadline)
    external returns (uint256 outU, uint256 outW);
```

- **Deposit** pulls both positive amounts from the caller via SafeERC20 after approval. Require exact balance increases and record only those amounts as Idle. Neither an initial seed nor a price ratio is required.
- **Rebalance** moves the entire position, preserving its shares. Target 0 withdraws to Idle. Target 1 enters V2. Target 2 enters V3 or changes its range. Reject any other target, an unchanged mode with unchanged bounds, nonzero bounds outside target 2, nonzero exit minima from Idle or nonzero entry minima to Idle.
- **Redeem** burns the requested local shares and pays the caller. Independent output minima apply to total payouts including idle inventory. A zero minimum accepts zero on that side. Neither side can be discarded on request.

Read API:

```solidity
function positionOf(uint256 id) external view returns (
    address holder, uint8 mode, uint256 shares,
    uint256 idleU, uint256 idleW, uint256 lpUnits,
    uint256 tokenId, uint128 liquidity, int24 lower, int24 upper
);

function checkRange(int24 lower, int24 upper) external view returns (
    int24 meanTick, int24 spotTick, bool eligible
);
```

Read actual V3 liquidity by token ID. Idle balances exclude uncollected fees. Use indexed events to discover IDs. For execution estimates, simulate the actual write with the holder as caller and inspect its return values. For rebalance, use a log-capable simulator or a fork to inspect the event. A plain eth_call does not return logs. Show the user the estimates and collect explicit limits before signing.

## 4. TWAP decision

A V3 range must cover both recent market history and the current execution tick. A range around a short-lived move can miss the recent market entirely. The holder picks the venue and bounds. The signal can reject entry, never initiate a transfer.

1. Require ordered multiples of 60 in [-887220, 887220]. Use signed arithmetic.
2. Read `observe([1800, 0])` on the reference pool. Compute the newer cumulative tick minus the older one. Divide by 1,800, rounding toward negative infinity. For a negative nonzero remainder, subtract one from Solidity's truncated quotient.
3. Read the execution pool's `slot0.tick`. Require both ticks strictly above lower and strictly below upper. Equality fails. Use the ticks directly for this rule, including at price boundaries.
4. Return false for valid bounds that miss either tick. Invalid bounds and failed observations revert. Repeat the check during execution immediately before V3 mint. Failed admission reverts the entire transaction, including an earlier exit.

For example, with mean 200,000 and spot 200,100, [199,980, 200,160] passes and [200,040, 200,160] fails. A preview is valid only at the state it read. The displayed USDC per WETH at tick t is approximately `10^12 / 1.0001^t`. Reverse the endpoints for display. The mean tick implies a geometric price average. A very wide range can pass even with large price deviations.

No check on deposit, V2 entry, ongoing holdings, exit to Idle or redemption. An out-of-range position can become single-sided and stop accruing swap fees until it returns in range. No forced exit or cooldown.

## 5. Asset flows and rounding

### 5.1 Migration

Withdraw the old venue first, crediting only its actual proceeds to this ID. V3 fees are collected separately before withdrawal. Exit minima constrain the two underlying principal outputs from removing liquidity, excluding pre-existing idle funds and separately collected V3 fees. V2 fees are embedded in LP proceeds. An Idle target stops here.

For a new LP position, require both available amounts positive. Offer at most this ID's idle U and W as desired amounts. Limit allowances to those amounts and clear residual allowances after success. Entry minima constrain amounts **spent**. They do not cap spending. Require positive usage on both sides and positive new liquidity. Keep unused amounts idle under this ID. Any failure rolls back exit, entry, approvals and accounting together.

- V2 uses [Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol) add/remove liquidity. Credit minted LP by actual delta. Debit only this ID's LP. If the Pair already holds donated LP, any extra proceeds burned with this removal accrue to the executing ID. LP transferred directly to the vault is unallocated.
- V3 uses [Position Manager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol) mint, decrease, collect and burn. Mint to the vault. No direct pool mint callback in the vault. Treat third-party liquidity added to that token ID as part of its backing. Burn an emptied NFT after collecting all owed tokens. A range change replaces the NFT.

If the destination cannot use both assets, the holder can separately withdraw to Idle or redeem, adjust externally and open a new position. The vault never takes missing assets from another ID.

### 5.2 Redemption

Let S be remaining shares and q the requested amount, with 0 < q ≤ S. For V3 first collect all available fees into that ID's idle ledger, then snapshot. Calculate each idle payout as `floor(idle × q / S)` and remove `floor(L × q / S)` LP units or NFT liquidity using full-precision mulDiv. Read L from the ID's LP ledger or current NFT. Reject zero removal in an active mode. The smallest q yielding one liquidity unit is ceil(S/L), which does not guarantee positive token outputs.

Add the actual incremental proceeds of this removal to the two idle payouts. Apply the holder's combined minima after removal. Revert on two zero outputs, insufficient proceeds or upstream failure, including a V2 burn below its minimum size. Skip zero transfers. Update shares and inventory before paying out. A full redemption consumes the entire ID including dust, never the vault's global balance. If a token transfer fails, neither payout settles.

Example: redeeming 0.25 of 1 share with 1,000 USDC and 0.5 WETH idle pays 250 USDC and 0.125 WETH. After migration, redeeming 0.375 of the remaining 0.75 consumes half the remaining backing, subject to rounding.

## 6. Observability and failure semantics

```solidity
event Deposited(uint256 indexed id, address indexed holder,
    uint256 amountU, uint256 amountW, uint256 shares);
event Rebalanced(uint256 indexed id, address indexed holder,
    uint8 fromMode, uint8 toMode, int24 lower, int24 upper,
    uint256 exitU, uint256 exitW, uint256 usedU, uint256 usedW);
event Redeemed(uint256 indexed id, address indexed holder,
    uint256 shares, uint256 outU, uint256 outW, uint256 remaining);
```

Emit once per successful write. Rebalanced reports destination bounds and principal exit amounts. Idle destination means exit. Zero remaining means closure. Failed calls persist no events.

All listed application errors take no arguments. Check the guard, deadline, then ID existence, caller and closure where applicable. Test each isolated failure by selector.

| Condition | Error |
|---|---|
| Nested write / expired | `ReentrancyGuardReentrantCall` / `Expired` |
| Unknown ID / wrong caller / closed write | `UnknownPosition` / `NotHolder` / `PositionClosed` |
| Invalid deposit / inexact receipt | `InvalidAmount` / `ReceiptMismatch` |
| Unsupported transition or unused nonzero fields | `InvalidPlan` |
| Invalid bounds / unreadable pricing / outside | `InvalidRange` / `OracleUnavailable` / `RangeRejected` |
| Missing side / zero liquidity or ineffective amount | `MissingAsset` / `Dust` |
| Invalid share amount / unmet payout minimum | `InvalidShares` / `MinimumNotMet` |

Unknown reads revert with UnknownPosition. Map unreadable oracle data to OracleUnavailable. Preserve external transfer and venue errors when they revert first. If a venue returns successfully but fails a requested minimum, use MinimumNotMet.

## 7. Release checks

| ID | Required evidence |
|---|---|
| A01 | Reject wrong network and bindings. Test EOA and contract holders, multiple IDs, zero and inexact deposits. |
| A02 | Cover every transition including same-range rejection, new range, bad fields, unknown and closed IDs, foreign caller and deadline −1/0/+1. |
| A03 | Test signed floor, spacing, bounds, either tick at each boundary, insufficient history, stale preview and oracle-independent exits and V2 entry. |
| A04 | Trace per-ID fees, donated NFT liquidity, Pair donations, idle leftovers, partial rounding, zero removal, V2 burn failure and final dust. |
| A05 | Test both directions of single-sided payout, missing-side entry, each minimum independently, failed second leg, blocked transfer and nested writes. Verify rollback. |
| A06 | Verify all event fields, getters, balances and cleared allowances. Fuzz two holders through overlapping migrations and closures. |
| F01 | Fork Ethereum at block 24,000,000. Verify bindings, observation history and both cumulative ticks. Independently recompute mean, quote direction and decimal scaling. |
| F02 | Execute Idle → V2 → V3 → V2 → Idle and a V3 range change with partial and full redemption on real contracts. Record IDs, balances and receipts. |

Across successful writes, summed idle ledgers must be covered by vault balances, summed LP ledgers by Pair LP held, and every active NFT by unique vault ownership. Other IDs' recorded balances, shares and liquidity allocations must remain unchanged. External pool prices and fees can move independently.

If the initial fork cannot exercise a path, record the failure and pin another reproducible block for the successful path. A skipped path or mock cannot satisfy F02. Publish the deployment script, pinned dependencies, test commands and results before release.

## 8. Operating limits

Use standard non-rebasing, exact-transfer tokens. Token freezes, unavailable venues and sub-unit positions can block redemption. Direct transfers create no claim. There is no asset rescue route. Unallocated tokens and unrelated NFTs can be permanently stranded. Price movement, execution costs and divergence from holding both tokens remain with the holder.

Reference for mean tick calculation: [Uniswap OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol).
