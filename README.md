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
| Share token | Adaptive Liquidity Vault (ALV, 18 decimals) |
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

One contract owns all registered assets and positions. Declare the minimal local ABI interfaces at the top of AdaptiveLiquidityVault.sol (no separate interfaces directory is required) to call existing protocol deployments and OpenZeppelin ERC20, SafeERC20, ReentrancyGuard and Math. No custom AMM, external strategy custody, real-time V3 valuation or upgrade infrastructure is required.

## Function-to-Module Map

**Configuration / shares**

- **Contract responsibilities：** Fixed admin and recovery address, deployed protocol identity checks, inherited ALV ERC20
- **Acceptance：** T01–T02, F01

**Cash accounting**

- **Contract responsibilities：** deposit, previewDeposit, Idle redemption; precise proportional mint/burn
- **Acceptance：** T01–T03

**V2 custody**

- **Contract responsibilities：** ABI integration: add/remove liquidity, registered LP, balance deltas
- **Acceptance：** T04, F02

**V3 custody**

- **Contract responsibilities：** Mint, read, decrease, collect and burn the single registered NFT
- **Acceptance：** T05, F02

**Oracle and range**

- **Contract responsibilities：** oracleState, canEnterV3; signed mean tick and strict range checks
- **Acceptance：** T06, F01

**Strategy execution**

- **Contract responsibilities：** rebalance, exitToIdle; reuse full exits and entry paths in one transaction
- **Acceptance：** T07, T09, F02

**Inventory**

- **Contract responsibilities：** restoreInventory; bounded exact input via fixed V2 path
- **Acceptance：** T08

**Administration and observability**

- **Contract responsibilities：** pause, unpause, clearEmptyAssets, state queries and events
- **Acceptance：** T01, T09–T10


Implement cash accounting first, then the V2 and V3 custody operations within the same contract, oracle/range validation and finally strategy transitions. Keep all assets inside the vault; use minimal local ABI interfaces for V2 and V3, not legacy implementation or math imports. Fixed administrator permissions and explicit pause behavior must not introduce ownership transfer or additional privileged asset withdrawals.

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
- Snapshot total supply before burning shares. Collect existing V3 fees into the vault first and account for actual receipts; snapshot idle asset balances after fee collection, before proportional withdrawal.
- Return floor(idle balance × shares / supply) for each asset, plus actual proceeds from the proportional position withdrawal: floor(registered LP × shares / supply) or floor(registered V3 liquidity × shares / supply).
- V3 withdrawal follows decreaseLiquidity then collect. V2 proceeds attributable to pre-existing pair-held LP beyond the withdrawal’s own LP are retained as shared idle balances. For J = Pair-held LP immediately before the removal, h = registered LP being withdrawn, the withdrawing user receives floor(actual withdrawal proceeds × h/(h+J)) for each asset, plus their proportional pre-withdrawal idle balances. If J=0, all withdrawal proceeds are attributable to h.
- Revert if an active position's proportional liquidity rounds to zero or total underlying output is zero. A zero output on one side is allowed only when its user minimum is zero; skip zero transfers. Enforce both final asset minima.
- Full redemption (shares equal pre-burn total supply) closes the registered position and distributes all actual core balances, including fees. Burn the V3 NFT only after liquidity and tokens owed are zero. Clear mode, position and range; preserve pause state.
- Redemptions do not require price valuation. Underlying protocol errors and user minimum failures revert the transaction atomically.

### 3. Select the Target and Validate V3 Entry

Admin and Strategy Manager are one immutable role, exposed as admin(). Admin selects the venue and V3 range; users choose whether to participate in the shared ALV vault. There is no per-user strategy or administrative approval for subsequent deposits and redemptions.

Read two cumulative tick observations 1,800 seconds apart from the independent reference pool; divide and round toward negative infinity. Read the 0.30% trading pool spot tick. Invalid data, insufficient history or zero reference liquidity makes oracleState invalid.

**V2 (targetMode=1)**

- **Validation：** tickLower=0, tickUpper=0 (otherwise InvalidRange); no V3 price range or oracle gate

**V3 (targetMode=2)**

- **Validation：** Valid ordered bounds within [-887220,887220], both divisible by 60; valid reference and trading spot; meanTick and spotTick strictly inside the proposed range for mint/recenter

**Other target**

- **Validation：** InvalidMode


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

- Validate target and range structure. Unchanged V2, V3 with the exact existing bounds, or an already-Idle vault with a missing asset side (including two zero balances) returns NoChange after target and range structure validation, without collecting fees or requiring valid oracle data. Exit and entry minima are unused on this path.
- Otherwise, for a requested V3 entry or recenter, validate oracle and both ticks against the proposed bounds before removing any old position, even if that exit may later leave only one asset. Invalid entry reverts, preserving the existing position; it does not silently select V2.
- Close the old registered position, verify actual exit proceeds, and enter the selected venue if both assets are available. Bound spending by available assets and temporary allowances, and require positive minimum entry spends on both sides, actual spending and LP/liquidity. If the external call succeeds but actual entry spends or credentials violate postconditions, revert ReceiptMismatch. Unused assets remain in the vault.
- If only one asset or no assets remain, stop in Idle; no automatic swap or claimed successful entry. An existing position closed to Idle returns Switched; if already Idle, return NoChange and emit StrategyEvaluated only. For an actual entry from Idle, both exit minima must be zero; if already Idle and entry is skipped due to insufficient sides, exit/entry minima are unused. If an attempted external operation fails, roll back the transaction. Admin may restore inventory separately and then choose the target again.
- Return 0 NoChange, 1 Switched (including withdrawal to Idle), or 2 Recentered (V3 to a new V3 NFT). Event and state reflect actual mode.

### 5. Restore Inventory and Administration

- restoreInventory is admin-only, unpaused, in Idle mode, with positive share supply and exactly one positive idle balance. The administrator specifies a positive exact input smaller than the available side and a positive minimum output. Swap only along the fixed direct V2 USDC/WETH route; verify actual output and clear approvals. Remain Idle and allow a later rebalance. No automatic swap size or arbitrary destination.
- exitToIdle closes a registered position to the vault, even while paused or with an invalid oracle; enforce actual exit minima. Only the administrator may call it.
- pause prevents deposit, rebalance and inventory restoration. It does not itself close positions or prevent user redemption or explicit administrative exit.
- Anyone may call clearEmptyAssets; an immutable recovery recipient receives unassigned core balances only when supply is zero, mode is Idle and no registered position exists. Empty balances revert. Verify exact clearance and recipient receipt (ReceiptMismatch otherwise). Direct core transfers during a live round benefit all holders and mint no shares.
- Admin is the only privileged role, including strategy operation and pause controls. The recovery recipient is a different immutable destination, not a privileged role; neither can take managed assets. ALV transfers to the vault itself revert to avoid unredeemable self-held shares.

## Required Public Interface

```solidity
interface IAdaptiveLiquidityVault {
    function deposit(
        uint256 maxU,
        uint256 maxW,
        uint256 minShares,
        uint256 deadline
    )
        external
        returns (
            uint256 shares,
            uint256 usedU,
            uint256 usedW
        );
    function redeem(
        uint256 shares,
        uint256 minU,
        uint256 minW,
        uint256 deadline
    )
        external
        returns (
            uint256 amountU,
            uint256 amountW
        );
    function rebalance(
        uint8 targetMode,
        int24 tickLower,
        int24 tickUpper,
        uint256 minExitU,
        uint256 minExitW,
        uint256 minEnterU,
        uint256 minEnterW,
        uint256 deadline
    )
        external
        returns (uint8 result);
    function exitToIdle(uint256 minU,uint256 minW,uint256 deadline) external;
    function restoreInventory(
        uint256 amountIn,
        uint256 minOut,
        uint256 deadline
    )
        external
        returns (uint256 amountOut);
    function pause() external;
    function unpause() external;
    function clearEmptyAssets() external;

    function mode() external view returns (uint8);
    function paused() external view returns (bool);
    function idleBalances() external view returns (uint256 U,uint256 W);
    function positionState()
        external view
        returns (
            uint256 v2LP,
            uint256 tokenId,
            uint128 liquidity,
            int24 tickLower,
            int24 tickUpper
        );
    function previewDeposit(
        uint256 maxU,
        uint256 maxW
    )
        external view
        returns (
            uint256 shares,
            uint256 usedU,
            uint256 usedW
        );
    function oracleState()
        external view
        returns (
            bool valid,
            int24 meanTick,
            int24 spotTick
        );
    function canEnterV3(int24 tickLower,int24 tickUpper) external view returns (bool);
    function admin() external view returns (address);
    function recoveryRecipient() external view returns (address);
}
```

Constructor: `AdaptiveLiquidityVault(address admin,address recoveryRecipient)`. Both addresses nonzero, distinct and not the vault. Standard ALV ERC-20 balance, supply, transfer and allowance functions are inherited; transferring to the vault itself is disallowed.

Mode: Idle=0, V2=1, V3=2. Only registered LP/NFT count as managed positions. Current V3 liquidity is read from the registered position. Queries do not mutate state. previewDeposit estimates Idle accounting only and ignores caller permission/allowance or pause; it reverts in active modes (NotIdle). Initial preview rejects existing core balances (UnclearedAssets), input below seed minimum or zero WETH (InvalidAmount); a later preview rejects zero underlying sides (ZeroAssetSide), zero inputs or zero shares (InvalidAmount). A successful preview does not guarantee deposit. Invalid oracleState returns (false,0,0) when the reference checks or trading spot checks fail. canEnterV3 returns a boolean for the specified range and current oracle/ticks, not a target mode or execution guarantee.

## Events

```solidity
event Deposited(address indexed user,uint256 amountU,uint256 amountW,uint256 shares);
event Redeemed(address indexed user,uint256 shares,uint256 amountU,uint256 amountW);
event StrategyChanged(
    address indexed operator,
    uint8 fromMode,
    uint8 toMode,
    uint256 tokenId,
    uint256 v2LP
);
event StrategyEvaluated(address indexed operator,uint8 mode,uint8 result);
event InventoryRestored(
    address indexed operator,
    address tokenIn,
    uint256 amountIn,
    uint256 amountOut
);
event EmptyAssetsCleared(address indexed recipient,uint256 amountU,uint256 amountW);
event Paused(address indexed admin);
event Unpaused(address indexed admin);
```

A real rebalance emits StrategyChanged followed by StrategyEvaluated, even if V3 is recentered in the same mode; NoChange emits only StrategyEvaluated. exitToIdle emits StrategyChanged. A final redemption that closes a position emits StrategyChanged followed by Redeemed; an already-Idle final redemption emits only Redeemed. StrategyChanged.operator is the caller, and tokenId/v2LP are post-operation registered values (zero for unused fields; both zero in Idle). InventoryRestored and EmptyAssetsCleared report actual executed amounts. No business events survive failed calls.

## Errors and State Rules

**constructor**

- InvalidConfiguration

**deposit**

1. VaultPaused
2. Expired
3. NotIdle
4. Unauthorized (initial seed)
5. UnclearedAssets
6. ZeroAssetSide (noninitial deposit)
7. InvalidAmount (including seed WETH=0)
8. MinSharesNotMet
9. ReceiptMismatch

**previewDeposit (view)**

1. NotIdle
2. UnclearedAssets (initial)
3. ZeroAssetSide (noninitial)
4. InvalidAmount (zero input, below seed minimum or zero shares)

**redeem**

1. Expired
2. InvalidShares
3. DustRedemption
4. MinOutputNotMet
5. ReceiptMismatch

**rebalance (stage order, not a global error precedence)**

Validation follows execution stages, not a single precedence list.

- Unauthorized
- VaultPaused
- Expired
- EmptyVault
- InvalidMode
- InvalidRange
- OracleUnavailable
- PriceOutsideRange
- InvalidAmount
- MinOutputNotMet
- ReceiptMismatch

**exitToIdle**

1. Unauthorized
2. Expired
3. NoPosition
4. MinOutputNotMet
5. ReceiptMismatch

**restoreInventory**

1. Unauthorized
2. VaultPaused
3. Expired
4. EmptyVault
5. NotIdle
6. InvalidInventory
7. InvalidAmount
8. MinOutputNotMet
9. ReceiptMismatch

**pause/unpause**

1. Unauthorized
2. AlreadyPaused / NotPaused

**clearEmptyAssets**

1. InvalidState
2. NoAssetsToClear
3. ReceiptMismatch

**Share transfer to vault**

- InvalidShareRecipient


Rebalance executes validation in stages: caller/pause/deadline/supply, then target and range structure, the applicable NoChange check, V3 entry checks when applicable and exit proceeds, then entry minima if both assets are available and entry will actually be attempted. An exit-minimum failure may precede an invalid entry-minimum error. If there is no old position and entry is attempted, exit minima must be zero. External protocol failures propagate. ReentrancyGuard errors take precedence over business validation. Deadlines equal to current block timestamp are valid. Operation behavior is summarized below; caller authorization and input validation still apply.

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
- Fixed Ethereum asset and protocol addresses; validate chain ID=1, factory-derived pair/pools, token identity/order, fee, tick spacing and code. Test harnesses must be separate from production configuration; use test-only fixed-address mocks (chain ID and vm.etch with initialized state) or a separately configured internal core with a fixed production wrapper. No publicly replaceable protocol or strategy.
- All eight business write entry points use ReentrancyGuard. Use exact receipts, bounded spending and clear allowances after successful operation. Entry amountMin means minimum actual spend; both are strictly positive for actual entry; amountDesired/allowance is the cap. Exit and user output minima are minimum actual proceeds.
- Managed V2 LP and V3 NFT must be registered by actual newly minted LP balance delta or new NFT ID. Unrelated LP/NFT transfers are excluded; registered V3 liquidity donations and core asset donations during live supply are shared.
- No arbitrary swap paths, asset recipients, admin asset withdrawals or upgrade.

## Testing Requirements

**T01**

- Initial deposit, exact receipt, minimum amount, scale conversion, empty-vault clearing

**T02**

- Idle proportional shares, rounding, unused inputs, ALV transfer, active deposit rejection

**T03**

- Idle redeem, single-side output, dust, min output, full redemption

**T04**

- V2 actual LP add/remove, receipts and excess balances, allowances

**T05**

- V3 NFT mint/partial decrease/collect/close, registered liquidity, fee accounting

**T06**

- TWAP validity and signed rounding;
- both ticks strictly within admin-specified aligned range;
- edge/outside cases and invalid oracle;
- V2 remains selectable

**T07**

- Admin-selected migration both ways, recentering, identical target/range NoChange, invalid V3 entry preserves old position, no automatic switch, already-Idle single-sided/double-zero NoChange (including invalid oracle and ignored minima after structural validation) vs active-to-Idle Switched, and atomic failure

**T08**

- Restricted single-sided recovery and all invalid paths

**T09**

- Mode/pause matrix, admin authorization, restart and error precedence

**T10**

- Share conservation, one registered active position, exact accounting, events and rollback

**F01–F02**

- Actual fixed-block identities and observations;
- real V2/V3 execution and both migration directions, test-harness scenario separation


Planned tests must use both controlled scenarios and real mainnet-fork integrations in the same test file, using separate test contracts or test functions. Market conditions at the fixed block must be recorded rather than presumed. F01 uses the actual fixed pools and oracle. F02 validates real production configuration when conditions permit; if unavailable, assert the specified rejection and report the unexecuted path. A test-only harness may supplement but cannot substitute for production-path verification. The [product design (中文)](liquidity%20vault产品设计.md) defines user-facing behavior. Detailed technical acceptance follows.

### Detailed acceptance cases

**T01 – T03: cash accounting**

- Initial seed Admin only; empty registered position and zero prior core balances, at least 100e6 USDC, WETH>0, 6→18 scale ×1e12. Verify asset receipts, allowance, minShares, deadline equality and expiry. Clear empty core balances permissionlessly with fixed recipient exact receipt; reject empty clear; no noncore/LP/NFT recovery.
- Later Idle deposit both underlying sides positive and caps positive; min floored proportional shares, actual used inputs rounded up, unused input never transferred. Preview ignores caller/pause/approval, rejects active mode, old initial balance, zero underlying side or invalid amount; test exact errors. Paused check precedes deadline and mode. ALV transfer changes owner entitlement; cannot transfer to vault itself.
- Redeem using pre-burn S, idle output floors, V3 fees collected before idle snapshot. Test both single-sided outcomes, zero-side min zero, both output zero or active proportional LP/L zero, min failure and full redeem. Actual outputs only; skip zero transfers. Atomically reconcile burn, assets, holdings and events.

**T04 – T05: position accounting**

- V2 register actual LP delta, verify precise add/remove, desired amounts cap and both entry minima, clear approvals, preserve unused amounts. For Pair-held LP J before partial removal h, allocate floor(actual returned × h/(h+J)) plus pre-withdrawal idle share; excess shared. Test J=0/J>0 and INSUFFICIENT_LIQUIDITY_BURNED rollback.
- V3 check fixed NFPM/factory/pool identity, token order, fee/spacing, tokenId and L. Collect all existing fees first; partial floor L, decrease and collect. Last exit collect→decrease-all→collect, verify L/tokensOwed zero, burn; fees counted once. Unregistered assets excluded; additions to registered NFT shared. Final redeem returns all actual core balances, clears position/range and retains pause.

**T06 – T09: migration and authority**

- Observe [1800,0] on 0.05% reference pool; history, positive liquidity, round negative mean tick toward negative infinity, valid trading spot, failed checks (false,0,0). Bounds [-887220,887220] aligned to 60, ordered; both ticks strictly inside, equality rejected. No V3 oracle gate in V2.
- Same V2, same V3 range, original Idle one/both sides missing: NoChange after structural checks, no oracle, trade, minima. Otherwise requested V3 precheck before old position closes. Old active exit leaves one/both sides missing: Switched to Idle. Entry from Idle demands zero exit minima; both entry minima >0, enforce actual amount desired/allowance; check ReceiptMismatch if successful external call produces wrong amounts or credentials. Actual entry failure rolls back old exit; test V2↔V3, Recentered, out-of-range still V3.
- Restore exactly one side only in positive-supply, unpaused Idle; admin input greater than zero and strictly less than available, positive minOut, fixed direct V2 route/output to vault; test invalid input/mode, pause, user authority, exact receipts and approvals, failure atomic. Explicit exit available while paused/invalid oracle; no user assets to admin.
- Mode/pause matrix, Admin/owner permission and duplicate status errors; last share while paused retains pause; reseed only after resume and empty cleanup. Test read APIs and all event params. NoChange only StrategyEvaluated. Changed event reports caller and post-operation registered tokenId/LP (both zero for Idle); true rebalance emits Changed followed by Evaluated, active last redemption Changed then Redeemed, Idle last only Redeemed.

**T10 – F02: invariant and integrations**

- ALV supply equals known holder balance sum; at most one registered venue; assets reconcile with actual transfer deltas, no hidden double counting. Verify failure rollback (including approvals and events), explicit error selectors in stage order.
- Fork at block 24,000,000 verify actual chain IDs, asset/pool addresses, fee, spacing, token order, historical observations and independent signed mean tick. Real V2/V3 interactions, both directions when conditions permit; harness cannot substitute for actual oracle validation and production path. If actual path unavailable record it and expected rejection.
- Minimal V2 Router/Factory/Pair and V3 NPM/Factory/Pool ABI in same file; V3Migrator only design reference, not a dependency. Fixed recipient exclusively for empty vault core assets.

## Planned Repository Structure

```text
Liquidity_Vault/
├── README.md
├── liquidity vault产品设计.md
├── src/
│   └── AdaptiveLiquidityVault.sol
├── test/
│   └── AdaptiveLiquidityVault.t.sol
└── foundry.toml (pending)
```

The source and single test file are initialized as empty files. Local ABI declarations and mock/fork tests will live in those two respective files. Foundry configuration and dependencies are pending. Once implementation and tests exist:

```bash
forge build
forge test -vvv
forge test --gas-report
forge test --fork-url "$ETH_RPC_URL" --fork-block-number 24000000
```

## Risks and Scope

The vault exposes holders to market prices, impermanent loss, idle capital, rounding, external protocol failures, token restrictions and administrator execution decisions. V1 relies on manual strategy execution and operator-provided minima. A fixed reference-TWAP signal does not guarantee price integrity or returns. Pausing does not automatically close a position. Single-sided recovery may be unavailable under prevailing conditions; holders can attempt redemption in the actual asset composition. USDC blacklist or token restrictions can block a redemption involving that token; an actual zero output side is skipped, but users cannot elect a single-asset payout. Unregistered LP/NFT or noncore token transfers may remain stranded; the empty-vault clearance handles only USDC/WETH. Implementation, security review and deployment are pending.

## References

- [Uniswap V2 Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol)
- [Uniswap V2 Pair](https://github.com/Uniswap/v2-core/blob/master/contracts/UniswapV2Pair.sol)
- [Uniswap V3 Position Manager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol)
- [Uniswap V3 Migrator](https://github.com/Uniswap/v3-periphery/blob/main/contracts/V3Migrator.sol) — migration reference only; no direct dependency
- [OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol)
- [Gamma Hypervisor](https://github.com/GammaStrategies/hypervisor)
- [Arrakis](https://docs.arrakis.finance/arrakis-pro)
- [OpenZeppelin Math v5.1.0](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.1.0/contracts/utils/math/Math.sol)
