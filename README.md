# Adaptive Liquidity Vault

| Version | Date | Changes |
|---|---|---|
| V2.0.2 | 2026-12-13 | Specify interface errors, per-token settlement and boundary checks |
| V2.0.1 | 2026-12-13 | Document the position lifecycle, transaction limits and redemption math |
| V2.0 | 2026-12-13 | Define independent positions, proportional redemption and V3 range checks |
| V1 | 2026-12-06 | Define the scope of USDC/WETH liquidity management |

Manage USDC/WETH liquidity on Ethereum mainnet. Each deposit opens an idle position. In a separate transaction, its holder can supply liquidity across the full price range on Uniswap V2 or select a price range on V3. A single transaction can later move that position between markets.

**Status** · Protocol specification. Implementation, tests and deployment are pending. [中文产品设计](liquidity%20vault产品设计.md)

## 1. Position lifecycle

A wallet can hold several positions. Each successful deposit creates a sequential ID starting at 1. The depositing address remains the holder for the life of that ID. The same rules apply to externally owned accounts and smart wallets. Only the holder can rebalance or redeem, and payouts go to that address.

Each ID starts with one local share (`1e18` raw units). Shares measure the fraction of this position to redeem. A second deposit creates a separate position with its own inventory, fees and share count.

| Mode | Assets | Rebalance targets |
|---|---|---|
| Idle (0) | USDC and/or WETH | V2, V3 |
| V2 (1) | Pair LP units and idle balances | Idle, V3 |
| V3 (2) | One position NFT and idle balances | Idle, V2, V3 with new bounds |
| Closed (3) | Fully settled | Terminal |

**Rebalance** moves all remaining liquidity and preserves shares. Moving to Idle keeps proceeds in the position. **Redeem** sends assets to the wallet. Partial redemption preserves the mode. Full redemption closes the ID permanently.

## 2. Integration settings

Target Solidity 0.8.28, OpenZeppelin Contracts 5.x and Foundry. Pin the exact dependency versions before building. Use minimal Solidity 0.8.28 interfaces for deployed Uniswap contracts.

| Component | Address |
|---|---|
| USDC (U, 6 decimals) | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| WETH (W, 18 decimals) | `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2` |
| V2 Pair | `0xB4e16d0168e52d35CaCD2c6185b44281Ec28C9Dc` |
| V2 Router02 | `0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D` |
| V3 execution pool (0.30%) | `0x8ad599c3A0ff1De082011EFDDc58f1908eb6e6D8` |
| V3 reference pool (0.05%) | `0x88e6A0c2dDD26FEEb64F039a2c41296FcB3f5640` |
| V3 NonfungiblePositionManager | `0xC36442b4a4522E871399CD717aBDD847Ab11FE88` |

At deployment, verify chain ID 1, contract code, token decimals, factory lookups, token order (USDC first), both V3 fee tiers and the execution pool's tick spacing of 60. Reject a failed binding check with `InvalidConfiguration()`. Fix these endpoints in the implementation and isolate test doubles in separate harnesses.

## 3. Contract interface

The Solidity blocks in §§3 and 6 are declarations inside the same `IAdaptiveLiquidityVault` interface. Use `pragma solidity 0.8.28;` above the interface. The implementation uses fixed network bindings and takes no constructor arguments.

Amounts use the smallest units of each token. U denotes USDC and W denotes WETH. A deadline is a Unix timestamp in seconds. A transaction at the deadline is valid. All writes share one reentrancy guard.

### 3.1 Open a position

```solidity
function deposit(uint256 amountU, uint256 amountW, uint256 deadline)
    external returns (uint256 id);
```

The caller approves both tokens and supplies two positive amounts. Pull each amount with SafeERC20 and check its exact balance increase. Credit those increases to the new ID in Idle mode. Index the deposit event by holder and ID for position discovery.

### 3.2 Rebalance a position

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

function rebalance(uint256 id, Plan calldata plan) external;
```

Check `target` before converting it to an enum. Reject unsupported values, unchanged destinations with identical bounds and nonzero unused fields with `InvalidPlan()`. Set `target` to 0 for Idle, 1 for V2 or 2 for V3. Validate the transition against §1. A V3-to-V3 move requires at least one changed bound. Use zero for all unused fields.

| Fields | Meaning |
|---|---|
| `lower`, `upper` | Signed tick bounds for a V3 destination only |
| `minExitU`, `minExitW` | Minimum removal proceeds from the source market. Both zero from Idle |
| `minEnterU`, `minEnterW` | Minimum amounts actually spent at the destination. Both zero to Idle |

Remove the old liquidity, then invest the available balances of this ID. Both legs settle atomically. A failed range check, insufficient funds or missed minimum restores the original position.

### 3.3 Redeem to the holder

```solidity
function redeem(uint256 id, uint256 shares, uint256 minU,
    uint256 minW, uint256 deadline)
    external returns (uint256 outU, uint256 outW);
```

The holder specifies a positive quantity up to the remaining shares. Each minimum applies to the **total** payout of that token, including its share of idle balances. A zero minimum accepts a zero payout on that side. Transfer each positive output in its original token and skip transfers of zero amounts.

### 3.4 Read and preview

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

Read current V3 liquidity from the NFT identified by `tokenId`. Idle balances include uninvested deposits, unused amounts and credited removal proceeds. V3 fees enter these balances when collected. Return zero for fields that do not apply to the current market. On closure retain the ID, holder and Closed mode, clearing the remaining fields. Unknown IDs revert.

Simulate a redemption as the holder to estimate the two outputs. For a rebalance, use a simulator that captures logs or a fork to read the `Rebalanced` event. Read `positionOf(id)` in the same simulated post-state to capture idle remainders including newly collected V3 fees. A plain `eth_call` returns no logs. Display the current and proposed modes, available amounts, expected removal proceeds, spending, idle remainder, applicable minima and deadline before signing.

### 3.5 Example transaction sequence

1. Approve the vault for both amounts, call `deposit` and read the ID from `Deposited`.
2. Enter V2 with target 1, zero bounds, zero exit minima and the holder’s entry minima.
3. Preview a V3 range. For an eligible range, submit target 2 with both bounds and both pairs of minima. Keep the same position ID even when the underlying NFT changes.
4. Redeem some or all remaining shares with a minimum for each output token. Each write has one deadline.

## 4. V3 range eligibility

The holder selects the range. The vault checks whether it covers the current market and a 30-minute time-weighted average price (TWAP). This check applies to V3 entry and range changes. Deposits, V2 entry, exits to Idle and redemptions remain available when the reference pool is unreadable.

1. Require ordered multiples of 60 in [-887220, 887220]. Use signed arithmetic.
2. Pass a dynamic `uint32[]` containing 1800 and 0 in that order to the reference pool’s `observe` function. Compute the newer cumulative tick minus the older one. Divide by 1,800, rounding toward negative infinity. For a negative nonzero remainder, subtract one from Solidity's truncated quotient.
3. Read the signed `tick` (second return value) from the execution pool’s `slot0()`. Require both ticks strictly above lower and strictly below upper. Equality fails. Use the ticks directly for this rule, including at price boundaries.
4. For valid bounds, `checkRange` returns both ticks and the eligibility flag. A tick at or outside a boundary yields `false`. Recheck immediately before minting. A valid range that misses either tick in `rebalance` reverts with `RangeRejected()`.

### Worked example

With a mean tick of 200,000 and a spot tick of 200,100, the indicative prices are 2,063.22 and 2,042.69 USDC per WETH respectively.

| Lower / upper ticks | USDC per WETH, rounded | Decision |
|---|---|---|
| 200040 / 200160 | 2,030.47 to 2,054.98 | Mean tick outside |
| 199980 / 200160 | 2,030.47 to 2,067.35 | Both ticks inside |

Display the price at tick t as approximately `10^12 / 1.0001^t`. The inverse quote reverses the endpoints. The mean tick corresponds to a geometric price average. Use the actual ticks for eligibility. A wide range can admit large price differences.

An existing V3 position can become single-sided and stop earning new swap fees while out of range. The holder decides when to move the position.

## 5. Accounting

### 5.1 Rebalancing

1. **Exit.** For V3, collect fees into this ID's idle ledger first. Remove all source liquidity. Check each exit minimum against the actual token increase from the removal leg alone. Exclude existing idle assets and separately collected V3 fees. V2 fees are already reflected in the removal proceeds.
2. **Credit.** Measure actual increases in each token balance and credit this ID. Clear the previous market's fields. For an Idle destination, clear any remaining LP allowance, set Idle, emit `Rebalanced` and return.
3. **Enter.** Require positive available amounts on both sides. Set desired amounts and temporary allowances to this ID's available balances. Entry minima set a floor on spending. Desired amounts and allowances cap it. Require positive spending on each token and positive new liquidity.
4. **Reconcile.** Check both actual amounts spent against their respective entry minima in the vault, even when the router succeeds. Debit these amounts, retain unused amounts as idle and clear remaining allowances. Store the new mode and market fields, then emit `Rebalanced`.

**V2.** Use [Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol) to add and remove liquidity. Record minted LP by balance delta. For each removal, approve Router02 for exactly the LP units being removed from this ID and clear any unused allowance. LP sent directly to the vault stays unallocated. If the Pair burns previously donated LP alongside a removal, credit the extra proceeds to the executing ID.

**V3.** Use [NonfungiblePositionManager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol) to mint to the vault, decrease liquidity, collect proceeds and burn the emptied NFT. Collect accrued fees before decreasing liquidity. After `decreaseLiquidity`, call `collect` again to receive the underlying assets. Measure each collection by the vault’s balance change to avoid counting the decrease and the transfer twice. Keep the NFT for a partial redemption. A range change replaces the NFT. Include third-party liquidity added directly to the ID's NFT in its current backing.

If only one token is available, the holder can redeem in kind, adjust the mix externally and deposit again under a new ID.

### 5.2 Redemption

Let S be the remaining shares and q the requested amount, with 0 < q ≤ S. For V3, collect all available fees into this ID before taking the snapshot. Use full-precision multiplication and division, rounding down.

| Component | Amount allocated to this redemption |
|---|---|
| Idle USDC | `floor(idleU × q / S)` |
| Idle WETH | `floor(idleW × q / S)` |
| Active liquidity | `floor(L × q / S)` |

L is the recorded V2 LP balance or the current V3 NFT liquidity. In V2 or V3, zero removal reverts with `Dust()` even if idle balances could fund a payout. The smallest share amount that removes at least one unit is `ceil(S / L)` for positive L. Token proceeds may still round to zero.

Add the actual removal proceeds to the idle payouts for each token. If both outputs are zero, revert with `Dust()`. Otherwise require `outU >= minU` and `outW >= minW` separately. Use the combined totals for these checks even if the idle allocation alone covers a minimum. Never pass the full payout minimum to the liquidity removal leg. Update the position before transferring the positive payouts. If either transfer fails, the whole transaction reverts. Rounding remainders stay with the ID until final settlement. Full redemption consumes only that ID's backing.

For example, redeeming 0.25 of 1 share with 1,000 USDC and 0.5 WETH idle pays 250 USDC and 0.125 WETH. After entering V2, redeeming 0.375 of the remaining 0.75 consumes half the current backing, subject to rounding.

## 6. Events and errors

```solidity
event Deposited(uint256 indexed id, address indexed holder,
    uint256 amountU, uint256 amountW, uint256 shares);
event Rebalanced(uint256 indexed id, address indexed holder,
    uint8 fromMode, uint8 toMode, int24 lower, int24 upper,
    uint256 exitU, uint256 exitW, uint256 usedU, uint256 usedW);
event Redeemed(uint256 indexed id, address indexed holder,
    uint256 shares, uint256 outU, uint256 outW, uint256 remaining);
```

Emit the corresponding vault event once per successful write. `Rebalanced` reports destination bounds, actual removal proceeds and amounts spent. Use zero for unused fields. A move to Idle records withdrawal from the market. `Redeemed.shares` is the quantity redeemed in this call, and `remaining` is the post-redemption share balance. A zero balance records closure. A failed transaction leaves no persistent events.

Declare the vault errors below in the interface. The implementation inherits `ReentrancyGuardReentrantCall()` from OpenZeppelin ReentrancyGuard.

```solidity
error InvalidConfiguration();
error Expired();
error UnknownPosition();
error NotHolder();
error PositionClosed();
error InvalidAmount();
error ReceiptMismatch();
error InvalidPlan();
error InvalidRange();
error OracleUnavailable();
error RangeRejected();
error MissingAsset();
error Dust();
error InvalidShares();
error MinimumNotMet();
```

All application errors below take no arguments. Check the guard and deadline first. For writes to an existing ID, then check existence, holder and closure in that order.

| Condition | Error |
|---|---|
| Nested write / expired | `ReentrancyGuardReentrantCall` / `Expired` |
| Unknown ID / wrong caller / closed write | `UnknownPosition` / `NotHolder` / `PositionClosed` |
| Invalid deposit / inexact receipt | `InvalidAmount` / `ReceiptMismatch` |
| Unsupported transition or unused nonzero fields | `InvalidPlan` |
| Invalid bounds / unreadable pricing / outside | `InvalidRange` / `OracleUnavailable` / `RangeRejected` |
| Missing side / zero liquidity or ineffective amount | `MissingAsset` / `Dust` |
| Invalid share amount / unmet payout minimum | `InvalidShares` / `MinimumNotMet` |

A zero deposit input triggers `InvalidAmount`. During rebalancing, `MissingAsset` applies when either balance available for entry is zero. Use `Dust` for zero liquidity minted, zero usage of either entry token, zero active liquidity removed on redemption, or two zero redemption outputs. Reject zero or excess shares with `InvalidShares`.

Apply the following rules to external calls.

- Deployment checks use `InvalidConfiguration` for a mismatch, failed read or undecodable result.
- Both preview and execution use `InvalidRange` for invalid bounds and `OracleUnavailable` for failed or undecodable price reads, including insufficient observation history.
- For token transfers and liquidity operations, propagate failures from SafeERC20 or the venue. After successful calls, use `MinimumNotMet` if any applicable minimum fails.

## 7. Release checks

Assert the specified selector for each vault error. Test failed and malformed binding and price reads separately. For transfer and liquidity failures, verify rollback and the propagated error where available.

| ID | Required evidence |
|---|---|
| A01 | Reject wrong network and bindings. Test EOA and contract holders, multiple IDs, zero and inexact deposits. |
| A02 | Cover every transition including same-range rejection, new range, bad fields, unknown and closed IDs, foreign caller and deadline −1/0/+1. |
| A03 | Test signed floor, spacing, bounds, either tick at each boundary, insufficient history, and stale previews. With the reference pool offline, deposit, enter V2, exit to Idle and redeem from each live mode. |
| A04 | Reject zero and excess shares. Trace per-ID fees, donated NFT liquidity, Pair donations, idle leftovers, partial rounding, zero removal, V2 burn failure and final dust. |
| A05 | Test both directions of single-sided payout, missing-side entry, each minimum independently including idle and fee payouts on redemption, failed second leg, blocked transfer and nested writes. Verify rollback. |
| A06 | Verify all event fields, getters, balances and cleared allowances. Compare simulated post-state with executed balances at the same starting state. Fuzz multiple IDs across two holders through migrations and closures. |
| F01 | Fork Ethereum at block 24,000,000. Verify bindings, observation history and both cumulative ticks. Independently recompute mean, quote direction and decimal scaling. |
| F02 | Execute Idle → V2 → V3 → V2 → Idle and a V3 range change with partial and full redemption on real contracts. Record IDs, balances and receipts. |

**Boundary cases.** For A04, use S = 10 and L = 3 in raw units. Redeeming 3 units rounds down to zero liquidity and fails even with idle balances. Redeeming 4 removes one unit and can proceed if the market pays out. Check conservation through subsequent redemptions. For A05, test each applicable minimum at the actual amount and one raw unit above it while holding all other limits constant.

**Mixed redemption case.** With 1,000,000 raw USDC units idle, 100,000 units of freshly collected USDC fees and a redemption of half the remaining shares, allocate 550,000 idle units. If removal adds 450,000 units, a USDC minimum of 1,000,000 passes and 1,000,001 fails. Hold the WETH minimum at zero. Repeat with the tokens reversed and verify the failed transaction restores both ledgers and the NFT.

Across successful writes, summed idle ledgers must be covered by vault balances, summed LP ledgers by Pair LP held, and every active NFT by unique vault ownership. Other IDs' recorded balances, shares and liquidity allocations must remain unchanged. External pool prices and fees can move independently.

If the initial fork cannot exercise a path, record the failure and pin another reproducible block for the successful path. A skipped path or mock cannot satisfy F02. Publish the deployment script, pinned dependencies, test commands and results before release.

## 8. Costs and operating risks

The vault charges zero management and performance fees. Holders pay network costs and bear changes in value relative to holding the two tokens. Exact-transfer, non-rebasing assets are required. Token freezes, market outages and very small balances can prevent redemption. Direct token transfers to the vault create no position and can be permanently stranded, as can unrelated NFTs.

See [Uniswap OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol) for the mean tick calculation.
