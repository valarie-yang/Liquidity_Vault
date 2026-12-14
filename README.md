# Adaptive Liquidity Vault

| Version | Date | Changes |
|---|---|---|
| V2.2 | 2026-12-14 | Add per-position strategies, target previews and holder-confirmed swaps during rebalancing |
| V2.1 | 2026-12-14 | Open at the selected market ratio, cap token inputs and refund unused balances |
| V2.0.2 | 2026-12-13 | Specify interface errors, per-token settlement and boundary checks |
| V2.0.1 | 2026-12-13 | Document the position lifecycle, transaction limits and redemption math |
| V2.0 | 2026-12-13 | Define independent positions, proportional redemption and V3 range checks |
| V1 | 2026-12-06 | Define the scope of USDC/WETH liquidity management |

## 1. Overview

Adaptive Liquidity Vault manages USDC/WETH liquidity across Uniswap V2 and V3. Holders can choose a market directly or set a price range that determines the target market using spot and a 30-minute TWAP. The holder signs every move and may include one swap to restore a two-token balance.

**Status** · Protocol specification. Implementation, tests and deployment are pending. [中文产品设计](liquidity%20vault产品设计.md)

## 2. Position model

A wallet can hold several positions. Each successful deposit creates a sequential ID starting at 1. The depositing address remains the holder for the life of that ID. The same rules apply to externally owned accounts and smart wallets. Only the holder can rebalance or redeem, and payouts go to that address.

Shares are non-transferable. Each ID starts with one local share (`1e18` raw units). Shares measure the fraction of this position to redeem. A second deposit creates a separate position with its own inventory, fees and share count.

| Mode | Assets | Rebalance targets |
|---|---|---|
| Idle (0) | USDC and/or WETH | V2, V3 |
| V2 (1) | Pair LP units and idle balances | Idle, V3 |
| V3 (2) | One position NFT and idle balances | Idle, V2, V3 with new bounds |
| Closed (3) | Fully settled | Terminal |

A deposit opens directly in V2 or V3. Moving all liquidity to Idle preserves the position. A partial redemption keeps the current mode. A full redemption closes the ID permanently. The table lists possible transitions subject to the strategy below.

### Strategy selection

Each ID has an immutable strategy. Validate numeric inputs before enum conversion.

- **Manual (0)**. The holder selects V2 or V3. V3 requires the range check in §4.2. Only Manual allows V3-to-V3 range changes.
- **Adaptive (1)**. Store valid V3 bounds at opening, including when opening in V2. Preserve them through Idle, V2 and partial redemption. Select V3 only when both spot and mean ticks lie strictly inside those bounds. Select V2 when both reads succeed and either tick touches or crosses a bound. An unavailable reading stops the decision.

For Adaptive deposits and every Adaptive entry from an existing ID, compare the signed target with the computed one before moving funds and again immediately before supplying liquidity. Revert on any mismatch. Never silently reroute. Both strategies permit a move to Idle from an invested position and direct redemption, independent of oracle availability. Ownership, deadlines and settlement limits still apply.

Amounts use the smallest units of each token. U denotes USDC and W denotes WETH. A deadline is a Unix timestamp in seconds. A transaction at the deadline is valid. All writes share one reentrancy guard.

## 3. Functional requirements

### 3.1 Deposit

1. Choose a strategy. For Manual, quote the selected market. For Adaptive, use `checkRange` with the intended strategy bounds to determine the market. Quote both amounts from either input under §4. Display limits, balances, approvals and deadline. Refresh on amount, range or market changes.
2. Accept positive caps `maxU` and `maxW`. Each minimum must fit its cap. Accept only V2 (1) or V3 (2). Set exit minima and all swap fields to zero. For Manual use zero bounds for V2 and the chosen bounds for V3. For Adaptive use `plan.lower` and `plan.upper` for the strategy bounds in either market. Pull both caps with SafeERC20 and verify exact receipts.
3. Supply liquidity using the caps. Require positive liquidity and positive use of both tokens. Record the new market position with zero idle balances and refund each unused amount to the holder in the same transaction.
4. For each token, enforce `used + refund = cap`. A failed transfer, refund or market operation reverts the entire deposit, including ID allocation.

### 3.2 Rebalance

Check `target` before converting it to an enum. Reject unsupported values, unchanged destinations with identical bounds and nonzero unused fields with `InvalidPlan()`. Set `target` to 0 for Idle, 1 for V2 or 2 for V3. Validate the transition against §2. A V3-to-V3 move requires at least one changed bound. Use zero for all unused fields.

| Fields | Meaning |
|---|---|
| `lower`, `upper` | On rebalance, zero outside V3. For V3 supply valid bounds, equal to the stored range for Adaptive |
| `minExitU`, `minExitW` | Minimum removal proceeds from the source market. Both zero from Idle |
| `minEnterU`, `minEnterW` | Minimum amounts actually spent at the destination. Both zero to Idle |
| `swapSide`, `amountIn`, `minOut` | Optional exact-input swap under §4.3. All zero to Idle |

1. **Exit.** For V3, collect fees into this ID's idle ledger first. Remove all source liquidity. Check each exit minimum against the actual token increase from the removal leg alone. Exclude existing idle assets and separately collected V3 fees. V2 fees are already reflected in the removal proceeds.
2. **Credit.** Measure actual increases in each token balance and credit this ID. Clear the previous market's fields. For an Idle destination, clear any remaining LP allowance, set Idle, emit `Rebalanced` and return.
3. **Restore the pair.** Execute the optional swap under §4.3. Require positive balances of both tokens afterwards. Recheck the applicable market and range rules.
4. **Enter.** Supply liquidity under §4 with the post-swap balances as caps.
5. **Reconcile.** Check both actual amounts spent against their respective entry minima in the vault, even when the router succeeds. Debit these amounts, retain unused amounts as idle and clear remaining allowances. Store the new mode and market fields, then emit `Rebalanced`.

A single-sided position can use a partial swap to fund entry. If either side is still missing, revert the entire move. The holder may separately move to Idle or redeem in kind.

### 3.3 Redeem

The holder specifies a positive quantity up to the remaining shares. Each minimum applies to the **total** payout of that token, including its share of idle balances. A zero minimum accepts a zero payout on that side. Transfer each positive output in its original token and skip transfers of zero amounts.

Let S be the remaining shares and q the requested amount, with 0 < q ≤ S. For V3, collect all available fees into this ID before taking the snapshot. Use full-precision multiplication and division, rounding down.

| Component | Amount allocated to this redemption |
|---|---|
| Idle USDC | `floor(idleU × q / S)` |
| Idle WETH | `floor(idleW × q / S)` |
| Active liquidity | `floor(L × q / S)` |

L is the recorded V2 LP balance or the current V3 NFT liquidity. In V2 or V3, zero removal reverts with `Dust()` even if idle balances could fund a payout. The smallest share amount that removes at least one unit is `ceil(S / L)` for positive L. Token proceeds may still round to zero.

Add the actual removal proceeds to the idle payouts for each token. If both outputs are zero, revert with `Dust()`. Otherwise require `outU >= minU` and `outW >= minW` separately. Use the combined totals for these checks even if the idle allocation alone covers a minimum. Never pass the full payout minimum to the liquidity removal leg. Update the position before transferring the positive payouts. If either transfer fails, the whole transaction reverts. Rounding remainders stay with the ID until final settlement. Full redemption consumes only that ID's backing.

### 3.4 Position data and transaction previews

Read current V3 liquidity from the NFT identified by `tokenId`. Idle balances include unused rebalance amounts and credited removal proceeds. V3 fees enter these balances when collected. Return zero for inactive market fields, including actual ticks outside V3. Return strategy bounds independently, zero for Manual. On closure retain the ID, holder and Closed mode, clearing other fields including strategy metadata. Unknown IDs revert.

For a live Adaptive ID, `previewStrategy` returns current mode, computed target and whether they differ. From Idle, a positive result signals an entry opportunity. The flag does not guarantee sufficient assets. An unreadable price reverts. Refresh the preview before signing and show both ticks and effective bounds using `checkRange`.

Simulate a redemption as the holder to estimate the two outputs. For a rebalance, use a simulator that captures logs or a fork to read the `Rebalanced` event. Read `positionOf(id)` in the same simulated post-state to capture idle remainders including newly collected V3 fees. A plain `eth_call` returns no logs. Display the current and proposed modes, available amounts, expected removal proceeds, spending, idle remainder, applicable minima and deadline before signing.

## 4. Market execution

Use the position’s available amounts as the two caps for each entry. At opening these equal `maxU` and `maxW`. For a migration they equal the inventory after exit and any swap. Limit temporary token approvals to the caps, measure actual spends by balance change and clear residual approvals. Enforce both entry minima independently after execution. Refund opening surplus to the holder and retain migration surplus in the same ID. Refunds and redemption payouts are always in kind.

### 4.1 V2 reserve ratio

For positive reserves RU and RW in raw units, quote W for U as `floor(U × RW / RU)`. Reverse the inputs and reserves to quote U for W. Router02 first quotes W for the USDC cap. If that fits the WETH cap, use the USDC cap and quoted W. Otherwise use the WETH cap and quote U from it. Use execution-time reserves.

**V2.** Use [Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol) to add and remove liquidity. Record minted LP by balance delta. For each removal, approve Router02 for exactly the LP units being removed from this ID and clear any unused allowance. LP sent directly to the vault stays unallocated. If the Pair burns previously donated LP alongside a removal, credit the extra proceeds to the executing ID.

### 4.2 V3 range and allocation

Use the following eligibility test for Manual V3 entry and for both Adaptive markets. Manual V2 entry, moving to Idle and redemption skip the oracle.

1. Require ordered multiples of 60 in [-887220, 887220]. Use signed arithmetic.
2. Pass a dynamic `uint32[]` containing 1800 and 0 in that order to the reference pool’s `observe` function. Compute the newer cumulative tick minus the older one. Divide by 1,800, rounding toward negative infinity. For a negative nonzero remainder, subtract one from Solidity's truncated quotient.
3. Read the signed `tick` (second return value) from the execution pool’s `slot0()`. The range is eligible only when both ticks are strictly above lower and strictly below upper. Equality fails eligibility. Use the ticks directly for this rule, including at price boundaries.
4. For valid bounds, `checkRange` returns both ticks and the eligibility flag. A tick at or outside a boundary yields `false`. Recheck immediately before minting. An ineligible Manual V3 entry fails with `RangeRejected()`. For Adaptive, apply §2 and use `TargetChanged()` for either direction of mismatch.

Display the price at tick t as approximately `10^12 / 1.0001^t`. The inverse quote reverses the endpoints. The mean tick corresponds to a geometric price average. Use the actual ticks for eligibility. A wide range can admit large price differences.

Quote against the execution pool’s current square-root price and the two tick boundaries using [LiquidityAmounts](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/LiquidityAmounts.sol). For an in-range price, derive liquidity from the selected token and compute the other token required for that liquidity. With both caps supplied, use the smaller of the two supported liquidity amounts. Simulate minting to capture integer rounding. The reference tick only determines eligibility.

**V3.** Use [NonfungiblePositionManager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol) to mint to the vault, decrease liquidity, collect proceeds and burn the emptied NFT. Collect accrued fees before decreasing liquidity. After `decreaseLiquidity`, call `collect` again to receive the underlying assets. Measure each collection by the vault’s balance change to avoid counting the decrease and the transfer twice. Keep the NFT for a partial redemption. A range change replaces the NFT. Include third-party liquidity added directly to the ID's NFT in its current backing.

An existing V3 position can become single-sided and stop earning new swap fees while out of range. The holder decides when to move the position.

### 4.3 Optional swap

Only a rebalance into V2 or V3 can include one exact-input swap. Side 0 requires zero amounts. Side 1 pays USDC for WETH and side 2 pays WETH for USDC. Require positive input and minimum output in their respective raw units. Input must be strictly below this ID’s available input balance after fees and removal.

Use [Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol) `swapExactTokensForTokens` with the direct two-token path, vault recipient and plan deadline. Approve exactly the input and clear residual allowance. Check the exact debit and the received balance delta against the minimum. Apply both deltas only to this ID. Use updated reserves when entering V2 after the swap. Preview the whole transaction including price impact. A failed swap or subsequent entry rolls back removal, fees, exchange and ledger writes together.

## 5. Required public interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.28;

interface IAdaptiveLiquidityVault {
    struct Plan {
        uint8 target;
        int24 lower;
        int24 upper;
        uint256 minExitU;
        uint256 minExitW;
        uint256 minEnterU;
        uint256 minEnterW;
    uint8 swapSide;
    uint256 amountIn;
    uint256 minOut;
        uint256 deadline;
    }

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
    error InvalidStrategy();
    error TargetChanged();
    error InvalidSwap();

    event Deposited(uint256 indexed id, address indexed holder,
        uint8 strategy,
        uint8 mode, int24 lower, int24 upper, uint256 usedU, uint256 usedW,
        uint256 refundU, uint256 refundW, uint256 shares);

    event Swapped(uint256 indexed id, address indexed holder,
        uint8 swapSide, uint256 amountIn, uint256 amountOut);
    event Rebalanced(uint256 indexed id, address indexed holder,
        uint8 fromMode, uint8 toMode, int24 lower, int24 upper,
        uint256 exitU, uint256 exitW, uint256 usedU, uint256 usedW);
    event Redeemed(uint256 indexed id, address indexed holder,
        uint256 shares, uint256 outU, uint256 outW, uint256 remaining);

    function deposit(uint8 strategy, uint256 maxU, uint256 maxW, Plan calldata plan)
        external returns (uint256 id);

    function rebalance(uint256 id, Plan calldata plan) external;

    function redeem(uint256 id, uint256 shares, uint256 minU,
        uint256 minW, uint256 deadline)
        external returns (uint256 outU, uint256 outW);

    function positionOf(uint256 id) external view returns (
        address holder, uint8 mode, uint256 shares,
        uint256 idleU, uint256 idleW, uint256 lpUnits,
        uint256 tokenId, uint128 liquidity, int24 lower, int24 upper,
        uint8 strategy, int24 strategyLower, int24 strategyUpper
    );

    function checkRange(int24 lower, int24 upper) external view returns (
        int24 meanTick, int24 spotTick, bool eligible
    );

    function previewStrategy(uint256 id) external view returns (
        uint8 currentMode, uint8 targetMode, bool needsRebalance
    );
}
```

## 6. Events and errors

`Deposited` records the strategy and the bounds supplied at opening (including Adaptive V2), actual spends, refunds and initial shares. Emit one primary event per successful write. A swap also emits one `Swapped` before `Rebalanced`, reporting actual token deltas. `Rebalanced` reports destination bounds, actual removal proceeds and amounts spent. Use zero for unused fields. A move to Idle records withdrawal from the market. `Redeemed.shares` is the quantity redeemed in this call, and `remaining` is the post-redemption share balance. A zero balance records closure. A failed transaction leaves no persistent events.

The implementation inherits `ReentrancyGuardReentrantCall()` from OpenZeppelin. All application errors below take no arguments. Check the guard and deadline first. For writes to an existing ID, then check existence, holder and closure in that order.

| Condition | Error |
|---|---|
| Nested write / expired | `ReentrancyGuardReentrantCall` / `Expired` |
| Unknown ID / wrong caller / closed write | `UnknownPosition` / `NotHolder` / `PositionClosed` |
| Invalid deposit / inexact receipt | `InvalidAmount` / `ReceiptMismatch` |
| Unsupported transition or unused nonzero fields | `InvalidPlan` |
| Invalid bounds / unreadable pricing / outside | `InvalidRange` / `OracleUnavailable` / `RangeRejected` |
| Missing side / zero liquidity or ineffective amount | `MissingAsset` / `Dust` |
| Invalid share amount / unmet minimum | `InvalidShares` / `MinimumNotMet` |
| Unsupported strategy or Manual preview | `InvalidStrategy` |
| Adaptive target differs from signed target | `TargetChanged` |
| Invalid swap side, amounts or insufficient input inventory | `InvalidSwap` |

A zero deposit cap or a deposit minimum above its cap triggers `InvalidAmount`. During a rebalance, `MissingAsset` applies when either balance available for entry is zero. Use `Dust` for zero liquidity minted, zero usage of either entry token, zero active liquidity removed on redemption, or two zero redemption outputs. Reject zero or excess shares with `InvalidShares`. Use `InvalidPlan` for nonzero swap fields on deposit or exit to Idle and for replacing stored Adaptive bounds on V3 entry. Use `ReceiptMismatch` for an inexact swap debit. Strategy preview checks existence, closure and strategy in that order. Only Adaptive positions permit this preview.

- Deployment checks use `InvalidConfiguration` for a mismatch, failed read or undecodable result.
- Both preview and execution use `InvalidRange` for invalid bounds and `OracleUnavailable` for failed or undecodable price reads, including insufficient observation history.
- For token transfers, swaps and liquidity operations, propagate failures from SafeERC20 or the venue. After successful calls, use `MinimumNotMet` if any applicable minimum fails.

## 7. Integration constraints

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

## 8. Acceptance criteria

Assert the specified selector for each vault error. Test failed and malformed binding and price reads separately. For transfer and liquidity failures, verify rollback and the propagated error where available.

| ID | Required evidence |
|---|---|
| A01 | Reject wrong network and bindings. Test EOA and contract holders, multiple IDs, zero caps, minima above caps and inexact receipts. |
| A02 | Cover every transition including same-range rejection, new range, bad fields, unknown and closed IDs, foreign caller and deadline −1/0/+1. |
| A03 | Test signed floor, spacing, bounds, either tick at each boundary, insufficient history, and stale previews. With the reference pool offline, open Manual V2, migrate Manual V3 to V2, exit to Idle and redeem from each live mode. |
| A04 | Reject zero and excess shares. Trace per-ID fees, donated NFT liquidity, Pair donations, idle leftovers, partial rounding, zero removal, V2 burn failure and final dust. |
| A05 | Test both directions of single-sided payout, missing-side entry, each minimum independently including idle and fee payouts on redemption, failed second leg, blocked transfer and nested writes. Verify rollback. |
| A06 | Verify all event fields, getters, balances and cleared allowances. Compare simulated post-state with executed balances at the same starting state. Fuzz multiple IDs across two holders through migrations and closures. |
| A07 | V2 at 2,000 USDC per WETH with caps of 1,000 USDC and 0.6 WETH spends 1,000 and 0.5 and refunds 0.1 WETH. Reverse the limiting asset. Check both minima and net wallet deltas. |
| A08 | Hold spot fixed and vary asymmetric V3 ranges. Compare both quote directions with mint receipts. Test price changes, failed refunds, invalid opening targets, zero usage and unchanged ID allocation on failure. |
| A09 | Verify zero idle balances after opening and retained surplus after migration. Reconcile used and refunded amounts per token against caps and event fields. |
| A10 | Cover both strategies per wallet. For Adaptive test inside, equal, outside and unreadable ticks. Verify V2 opening, retained bounds through Idle, partial redemption and return to V3. |
| A11 | Reject Manual preview, unsupported strategies, stale targets in either direction and Adaptive range replacement. Exercise hold, Idle entry, independent exit and redemption during an oracle outage. |
| A12 | Test both swap directions including single-sided inventory. Reject unknown side, zero minimum, zero input, full balance, excess and forbidden swaps. Verify event order, per-ID deltas, residual allowances and updated V2 reserves. |
| A13 | Fail the swap and then separately fail entry after a successful swap. Check complete rollback, including previous NFT ownership, fees and other IDs. |
| F01 | Fork Ethereum at block 24,000,000. Verify bindings, observation history and both cumulative ticks. Independently recompute mean, quote direction and decimal scaling. |
| F02 | Open directly in each market. Execute V2 → V3 → V2 → Idle → V3 and a V3 range change with partial and full redemption on real contracts. Record IDs, balances and receipts. |
| F03 | Execute both direct swap directions during rebalances on a fork. Verify Adaptive market selection against real ticks, actual swap receipts and per-token balances. |

**Boundary cases.** For A04, use S = 10 and L = 3 in raw units. Redeeming 3 units rounds down to zero liquidity and fails even with idle balances. Redeeming 4 removes one unit and can proceed if the market pays out. Check conservation through subsequent redemptions. For A05, test each applicable minimum at the actual amount and one raw unit above it while holding all other limits constant.

**Mixed redemption case.** With 1,000,000 raw USDC units idle, 100,000 units of freshly collected USDC fees and a redemption of half the remaining shares, allocate 550,000 idle units. If removal adds 450,000 units, a USDC minimum of 1,000,000 passes and 1,000,001 fails. Hold the WETH minimum at zero. Repeat with the tokens reversed and verify the failed transaction restores both ledgers and the NFT.

Across successful writes, summed idle ledgers must be covered by vault balances, summed LP ledgers by Pair LP held, and every active NFT by unique vault ownership. Other IDs' recorded balances, shares and liquidity allocations must remain unchanged. External pool prices and fees can move independently.

If the initial fork cannot exercise a path, record the failure and pin another reproducible block for the successful path. A skipped path or mock cannot satisfy F02 or F03. Publish the deployment script, pinned dependencies, test commands and results before release.

## 9. Operating risks

The vault charges zero management and performance fees. Holders pay network costs and bear changes in value relative to holding the two tokens. Exact-transfer, non-rebasing assets are required. Token freezes, market outages and very small balances can prevent redemption. Direct token transfers to the vault create no position and can be permanently stranded, as can unrelated NFTs. Adaptive decisions depend on the chosen range and may alternate near its boundaries. Compare swap costs, price impact and gas before execution. The signal does not estimate net returns.

See [Uniswap OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol) for the mean tick calculation.
