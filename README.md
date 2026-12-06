# Adaptive Liquidity Vault

A dual-asset liquidity vault that issues transferable ALV shares and reallocates USDC/WETH between existing Uniswap V2 and V3 positions with administrator-selected execution venues and TWAP-validated new V3 positions.

**Status:** V1 protocol specification (2026-12-06). Implementation, Foundry verification and deployment are pending.

## Overview

The vault uses one fixed asset pair and manages at most one active venue. Depositors receive ALV shares representing proportional ownership of the managed assets. Withdrawals return actual underlying assets, including the holder's share of collected fees. The administrator opens deposit windows by withdrawing to Idle and manually selects V2 or V3 and sets the proposed V3 range. The smart contract validates V3 entry conditions. Depositors and shareholders independently deposit (after initialization) or redeem without admin approval.

This protocol architecture combines standard ERC-20 accounting, V2 liquidity operations, V3 NFT positioning and TWAP. It does not implement a new AMM or attempt to guarantee returns.

## Parameters

| Parameter | Value |
|---|---|
| Assets | USDC (6 decimals), WETH (18 decimals) |
| Share token | ALV (18 decimals) |
| Trading venues | Fixed V2 USDC/WETH Pair / Router02; fixed V3 USDC/WETH 0.30% pool / Position Manager |
| Reference | Independent V3 USDC/WETH 0.05% pool |
| TWAP window | 1,800 seconds |
| V3 range | Admin-selected valid tick bounds, aligned to spacing 60; both reference and spot ticks strictly inside for new entry |
| Initial deposit | Admin; ≥100 USDC and positive WETH |
| Fees | No management or performance fees |
| Verification | Ethereum fork, block 24,000,000 |

## Architecture

```mermaid
flowchart LR
    User -->|Deposit in Idle| Vault[ALV Vault]
    Vault -->|Proportional redemption| User
    Oracle[30-minute TWAP] --> Vault
    Vault <-->|LP operations| V2[Uniswap V2]
    Vault <-->|NFT position operations| V3[Uniswap V3]
    Vault --- Idle[Idle USDC/WETH]
```

One contract owns all registered assets and positions. Use local ABI interfaces to existing protocol deployments and OpenZeppelin ERC20, SafeERC20, ReentrancyGuard and Math. No custom AMM, external strategy custody, real-time V3 valuation or upgrade infrastructure is required.

## Functional Requirements

### 1. Deposit and Mint Shares

Deposits are accepted only while unpaused and in Idle mode.

- At zero supply, only the administrator may seed an empty vault: at least 100 USDC, positive WETH, no pre-existing core balances or registered position. Mint one ALV per USDC actually received (six-to-eighteen decimal conversion); this defines initial share denomination, not a dollar peg.
- Subsequent deposits require positive managed balances for both assets and positive maximum inputs. For pre-deposit supply S and idle balances A_U/A_W:

```text
shares = min(floor(maxU × S / A_U), floor(maxW × S / A_W))
usedU  = ceil(shares × A_U / S)
usedW  = ceil(shares × A_W / S)
```

- Require shares > 0 and shares ≥ minShares; pull the computed amounts only, verify exact receipts and mint to the caller. Unused input allowances never leave the depositor.
- Example: 4,000 USDC, 2 WETH and 4,000 ALV, with maximum inputs 500 USDC and 0.5 WETH, produces 500 ALV using 500 USDC and 0.25 WETH.
- Deposits are blocked while a V2 or V3 position is active. Idle deposits are fully in cash; holders share no active LP fees during the window. This restriction avoids real-time position valuation and inactive-deposit yield dilution.

### 2. Redeem Shares

Available to share owners in every mode, including while paused or the reference oracle is unavailable.

- Require an amount greater than zero and no greater than the caller's balance.
- Snapshot total supply before burning shares. Collect existing V3 fees into the vault first and account for actual receipts.
- Return floor(idle balance × shares / supply) for each asset, plus actual proceeds from the proportional position withdrawal: floor(registered LP × shares / supply) or floor(registered V3 liquidity × shares / supply).
- V3 withdrawal follows decreaseLiquidity then collect. V2 proceeds attributable to pre-existing pair-held LP beyond the withdrawal's own LP are retained as shared idle balances; see detailed design for the allocation rule.
- Revert if an active position's proportional liquidity rounds to zero or total underlying output is zero. A zero output on one side is allowed only when its user minimum is zero; skip zero transfers. Enforce both final asset minima.
- Full redemption closes the registered position and distributes all core balances, including fees. Burn the V3 NFT only after liquidity and tokens owed are zero. Clear mode, position and range; preserve pause state.
- Redemptions do not require price valuation. Underlying protocol errors and user minimum failures revert the transaction atomically.

### 3. Select the Target and Validate V3 Entry

Admin and Strategy Manager are one immutable role, exposed as admin(). Admin selects the venue and V3 range; users choose whether to participate in the shared ALV vault. There is no per-user strategy or administrative approval for subsequent deposits and redemptions.

Read two cumulative tick observations 1,800 seconds apart from the independent reference pool; divide and round toward negative infinity. Read the 0.30% trading pool spot tick. Invalid data, insufficient history or zero reference liquidity makes oracleState invalid.

| Admin selection | Validation |
|---|---|
| V2 (targetMode=1) | tickLower=0, tickUpper=0 (otherwise InvalidRange); no V3 price range or oracle gate |
| V3 (targetMode=2) | Valid ordered bounds within [-887220,887220], both divisible by 60; valid reference and trading spot; meanTick and spotTick strictly inside the proposed range for mint/recenter |
| Other target | InvalidMode |

The TWAP condition is a vault-specific double-sided entry check. Uniswap V3 itself permits out-of-range positions. Existing positions never change mode automatically when price crosses a boundary. Admin may retain a position, choose V2, recenter V3, or exit to Idle. No preset range width or auto-selection policy.

### 4. Rebalance

Only Admin may rebalance while unpaused, with positive supply and valid deadline.

```mermaid
flowchart LR
    V2[V2 LP] -->|Remove liquidity| I[Idle assets]
    V3[V3 NFT] -->|Decrease, collect, burn| I
    I -->|Admin selects V2| V2
    I -->|Admin selects V3, validated range| V3
```

- Validate target and range structure. Unchanged V2, or V3 with the exact existing bounds, returns NoChange without collecting fees or requiring valid oracle data. Entry minima are unused on this path.
- For a new or recentered V3 position, validate oracle and both ticks against the proposed bounds before removing the old position. Invalid entry reverts, preserving the existing position; it does not silently select V2.
- Close the old registered position, verify actual exit proceeds, and enter the selected venue if both assets are available. Bound spending by available assets and temporary allowances, and require positive minimum entry spends, actual spending and LP/liquidity. Unused assets remain in the vault.
- If only one asset or no assets remain, stop in Idle; no automatic swap or claimed successful entry. If an attempted external operation fails, roll back the transaction. Admin may restore inventory separately and then choose the target again.
- Return 0 NoChange, 1 Switched (including withdrawal to Idle), or 2 Recentered (V3 to a new V3 NFT). Event and state reflect actual mode.

### 5. Restore Inventory and Administration

- restoreInventory is admin-only, unpaused, with positive share supply and exactly one positive idle balance. The administrator specifies a positive exact input smaller than the available side and a positive minimum output. Swap only along the fixed direct V2 USDC/WETH route; verify actual output and clear approvals. Remain Idle and allow a later rebalance. No automatic swap size or arbitrary destination.
- exitToIdle closes a registered position to the vault, even while paused or with an invalid oracle; enforce actual exit minima. Only the administrator may call it.
- pause prevents deposit, rebalance and inventory restoration. It does not itself close positions or prevent user redemption or explicit administrative exit.
- An immutable recovery recipient receives unassigned core balances through clearEmptyAssets only when supply is zero, mode is Idle and no registered position exists. Empty balances revert. Direct core transfers during a live round benefit all holders and mint no shares.
- Admin is the only privileged role, including strategy operation and pause controls. The recovery recipient is a different immutable destination, not a privileged role; neither can take managed assets. ALV transfers to the vault itself revert to avoid unredeemable self-held shares.

## Required Public Interface

```solidity
interface IAdaptiveLiquidityVault {
    function deposit(uint256 maxU,uint256 maxW,uint256 minShares,uint256 deadline)
        external returns (uint256 shares,uint256 usedU,uint256 usedW);
    function redeem(uint256 shares,uint256 minU,uint256 minW,uint256 deadline)
        external returns (uint256 amountU,uint256 amountW);
    function rebalance(uint8 targetMode,int24 tickLower,int24 tickUpper,uint256 minExitU,uint256 minExitW,uint256 minEnterU,uint256 minEnterW,uint256 deadline)
        external returns (uint8 result);
    function exitToIdle(uint256 minU,uint256 minW,uint256 deadline) external;
    function restoreInventory(uint256 amountIn,uint256 minOut,uint256 deadline)
        external returns (uint256 amountOut);
    function pause() external;
    function unpause() external;
    function clearEmptyAssets() external;

    function mode() external view returns (uint8);
    function paused() external view returns (bool);
    function idleBalances() external view returns (uint256 U,uint256 W);
    function positionState() external view returns (uint256 v2LP,uint256 tokenId,uint128 liquidity,int24 tickLower,int24 tickUpper);
    function previewDeposit(uint256 maxU,uint256 maxW)
        external view returns (uint256 shares,uint256 usedU,uint256 usedW);
    function oracleState() external view returns (bool valid,int24 meanTick,int24 spotTick);
    function canEnterV3(int24 tickLower,int24 tickUpper) external view returns (bool);
    function admin() external view returns (address);
    function recoveryRecipient() external view returns (address);
}
```

Constructor: `AdaptiveLiquidityVault(address admin,address recoveryRecipient)`. Both addresses nonzero, distinct and not the vault. Standard ALV ERC-20 balance, supply, transfer and allowance functions are inherited; transferring to the vault itself is disallowed.

Mode: Idle=0, V2=1, V3=2. Only registered LP/NFT count as managed positions. Current V3 liquidity is read from the registered position. Queries do not mutate state. previewDeposit estimates Idle accounting only and ignores caller permission/allowance or pause; it reverts in active modes. Invalid oracleState returns (false,0,0). canEnterV3 returns a boolean for the specified range and current oracle/ticks, not a target mode or execution guarantee.

## Events

```solidity
event Deposited(address indexed user,uint256 amountU,uint256 amountW,uint256 shares);
event Redeemed(address indexed user,uint256 shares,uint256 amountU,uint256 amountW);
event StrategyChanged(address indexed operator,uint8 fromMode,uint8 toMode,uint256 tokenId,uint256 v2LP);
event StrategyEvaluated(address indexed operator,uint8 mode,uint8 result);
event InventoryRestored(address indexed operator,address tokenIn,uint256 amountIn,uint256 amountOut);
event EmptyAssetsCleared(address indexed recipient,uint256 amountU,uint256 amountW);
event Paused(address indexed admin);
event Unpaused(address indexed admin);
```

A real rebalance emits StrategyChanged followed by StrategyEvaluated, even if V3 is recentered in the same mode; NoChange emits only StrategyEvaluated. exitToIdle emits StrategyChanged. A final redemption that closes a position emits StrategyChanged followed by Redeemed. No business events survive failed calls.

## Errors and State Rules

| Operation | Validation order (parameterless errors) |
|---|---|
| constructor | InvalidConfiguration |
| deposit | VaultPaused, Expired, NotIdle, Unauthorized (initial seed), UnclearedAssets, ZeroAssetSide, InvalidAmount, MinSharesNotMet, ReceiptMismatch |
| redeem | Expired, InvalidShares, DustRedemption, MinOutputNotMet, ReceiptMismatch |
| rebalance | Unauthorized, VaultPaused, Expired, EmptyVault, InvalidMode, InvalidRange, OracleUnavailable, PriceOutsideRange, InvalidAmount, MinOutputNotMet, ReceiptMismatch |
| exitToIdle | Unauthorized, Expired, NoPosition, MinOutputNotMet, ReceiptMismatch |
| restoreInventory | Unauthorized, VaultPaused, Expired, EmptyVault, NotIdle, InvalidInventory, InvalidAmount, MinOutputNotMet, ReceiptMismatch |
| pause/unpause | Unauthorized, AlreadyPaused / NotPaused |
| clearEmptyAssets | InvalidState, NoAssetsToClear |
| Share transfer to vault | InvalidShareRecipient |

Rebalance executes validation in stages: caller/pause/deadline/supply, then target, range structure, V3 entry checks when applicable and exit proceeds, then entry minima if both assets are available and entry will actually be attempted. An exit-minimum failure may precede an invalid entry-minimum error. If there is no old position and entry is attempted, exit minima must be zero. External protocol failures propagate. ReentrancyGuard errors take precedence over business validation. Deadlines equal to current block timestamp are valid. Operation behavior is summarized below; caller authorization and input validation still apply.

| Mode / paused | Deposit | Redeem | Rebalance | Exit to Idle | Restore |
|---|---|---|---|---|---|
| Idle / no | Seed or proportional | Allowed | Admin; S>0 | NoPosition | Admin; single side only |
| V2 / no | NotIdle | Allowed | Admin | Admin | NotIdle |
| V3 / no | NotIdle | Allowed | Admin | Admin | NotIdle |
| Idle / yes | VaultPaused | Allowed | VaultPaused | NoPosition | VaultPaused |
| V2 / yes | VaultPaused | Allowed | VaultPaused | Admin | VaultPaused |
| V3 / yes | VaultPaused | Allowed | VaultPaused | Admin | VaultPaused |

## Implementation Constraints

- Solidity ^0.8.28; OpenZeppelin Contracts v5.1.0. Use ABI interfaces to deployed Uniswap contracts, as with V2 Router and V3 Position Manager integrations.
- TWAP uses observe and average ticks, not TickMath, LiquidityAmounts or a legacy OracleLibrary import. Shares use Math.mulDiv with explicit rounding.
- Fixed Ethereum asset and protocol addresses; validate chain ID=1, factory-derived pair/pools, token identity/order, fee, tick spacing and code. Test harnesses must be separate from production configuration.
- All eight business write entry points use ReentrancyGuard. Use exact receipts, bounded spending and clear allowances after successful operation. Entry amountMin means minimum actual spend; amountDesired/allowance is the cap. Exit and user output minima are minimum actual proceeds.
- Managed V2 LP and V3 NFT must be registered. Unrelated LP/NFT transfers are excluded; registered V3 liquidity donations and core asset donations during live supply are shared.
- No arbitrary swap paths, asset recipients, admin asset withdrawals or upgrade.

## Testing Requirements

| ID | Acceptance criteria |
|---|---|
| T01 | Initial deposit, exact receipt, minimum amount, scale conversion, empty-vault clearing |
| T02 | Idle proportional shares, rounding, unused inputs, ALV transfer, active deposit rejection |
| T03 | Idle redeem, single-side output, dust, min output, full redemption |
| T04 | V2 actual LP add/remove, receipts and excess balances, allowances |
| T05 | V3 NFT mint/partial decrease/collect/close, registered liquidity, fee accounting |
| T06 | TWAP validity and signed rounding; both ticks strictly within admin-specified aligned range; edge/outside cases and invalid oracle; V2 remains selectable |
| T07 | Admin-selected migration both ways, recentering, identical target/range NoChange, invalid V3 entry preserves old position, no automatic switch, single-sided fallback and atomic failure |
| T08 | Restricted single-sided recovery and all invalid paths |
| T09 | Mode/pause matrix, admin authorization, restart and error precedence |
| T10 | Share conservation, one registered active position, exact accounting, events and rollback |
| F01–F02 | Actual fixed-block identities and observations; real V2/V3 execution and both migration directions, test-harness scenario separation |

Planned tests must use both controlled scenarios and real mainnet-fork integrations. Market conditions at the fixed block must be recorded rather than presumed. Full definitions and tests are in the [detailed specification](liquidity%20vault产品设计.md).

## Planned Repository Structure

```text
Liquidity_Vault/
├── README.md
├── liquidity vault产品设计.md
├── src/
│   ├── AdaptiveLiquidityVault.sol
│   └── interfaces/
├── test/
└── foundry.toml
```

Once the contract and tests exist:

```bash
forge build
forge test -vvv
forge test --gas-report
forge test --fork-url "$ETH_RPC_URL" --fork-block-number 24000000
```

## Risks and Scope

The vault exposes holders to market prices, impermanent loss, idle capital, rounding, external protocol failures, token restrictions and administrator execution decisions. V1 relies on manual strategy execution and operator-provided minima. A fixed reference-TWAP signal does not guarantee price integrity or returns. Pausing does not automatically close a position. Single-sided recovery may be unavailable under prevailing conditions; holders can attempt redemption in the actual asset composition. Unregistered asset transfers may remain stranded. Implementation, security review and deployment are pending.

## References

- [Uniswap V2 Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol)
- [Uniswap V2 Pair](https://github.com/Uniswap/v2-core/blob/master/contracts/UniswapV2Pair.sol)
- [Uniswap V3 Position Manager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol)
- [Uniswap V3 Migrator](https://github.com/Uniswap/v3-periphery/blob/main/contracts/V3Migrator.sol)
- [OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol)
- [Gamma Hypervisor](https://github.com/GammaStrategies/hypervisor)
- [Arrakis](https://docs.arrakis.finance/arrakis-pro)
- [OpenZeppelin Math v5.1.0](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.1.0/contracts/utils/math/Math.sol)
