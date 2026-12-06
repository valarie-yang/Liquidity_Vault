# Adaptive Liquidity Vault（ALV）｜协议产品设计 V1

2026-12-06 · V1 协议规格 · 开发、验证及部署待完成。

## 1. 产品定位与范围

Adaptive Liquidity Vault 是一个双资产流动性管理金库。用户持有 ALV 代表共享 USDC/WETH 资产的比例权益；金库通过 Uniswap V2 全范围仓位赚取手续费，或在 Uniswap V3 价格区间内提供集中流动性。管理员自主选择目标 V2/V3 及 V3 区间，合约以 TWAP 和现价校验 V3 入仓，参与者可在 Idle 现金模式入金并随时按实际仓位赎回（受底层协议和最小输出限制）。

只管理已有 Uniswap 池，不实现新的 AMM、交易路由或定价曲线。V1 采用 Idle 入金窗口、单仓位、固定协议范围和管理员人工选择；不提供活跃仓位即时入金、主动复投、全资产实时净值估算、自动化执行或多策略管理。该架构通过限制资金部署及计量边界，降低状态与会计的耦合，并确保份额账本与底层资产操作可独立验收。

## 2. 核心业务接口

| 函数 | 调用方 | 职责 |
|---|---|---|
| deposit() | 首笔管理员，后续任意用户，仅 Idle | 收两币、按比例铸 ALV |
| redeem() | ALV 持有人 | 按份额取回闲置和实际 LP/NFT 份额，销毁 ALV |
| rebalance() | 管理员，未暂停 | 管理员选择 V2/V3；若入 V3，合约校验 TWAP 与区间；原币迁移 |
| exitToIdle() | 管理员，不受暂停限制 | 全部撤仓到 Vault，开放正常现金入金窗口或保留闲置 |
| restoreInventory() | 管理员，仅未暂停的单边 Idle | 固定 V2 直连兑换，恢复双边库存 |
| pause() / unpause() | 管理员 | 暂停/恢复入金、迁移与库存恢复，赎回仍可调用 |
| clearEmptyAssets() | 任意地址，仅空库 | 空库误转核心代币转给固定 recoveryRecipient |

各函数的技术依赖与验收对应关系见 §2.2；完整参数与返回值见 §6。

8 个业务写函数（pause 与 unpause 各计一个）。V1 只有一个特权角色 Admin，统一承担策略管理及日常运维职责，构造时固定。普通用户自主参与金库，不持有单独的 V2/V3 仓位，后续存入及赎回无需 Admin 审核；选择某个目标池会影响全部 ALV 份额。ALV 的 transfer、transferFrom、approve 和 balanceOf 等由 OpenZeppelin ERC20 提供，不自行重写账本；接收地址不得为 Vault 自身。

### 2.1 组件

```mermaid
flowchart LR
    U[User] -->|USDC/WETH deposit while Idle| V[ALV Vault]
    V -->|Proportional redeem| U
    O[30-min TWAP reference] --> V
    V <-->|Add/remove LP| P[Uniswap V2 Router / Pair]
    V <-->|Mint/decrease/collect/burn| N[Uniswap V3 Position Manager]
    V --- I[Idle balances]
```

一个 Vault 托管受管的所有资产、V2 LP 和单个 V3 NFT。V1 在同一源码中以内部函数组织 V2/V3 操作，不预设拆分额外文件；没有额外托管账户、外部策略模块或升级入口。

### 2.2 函数与实现依赖

| 函数/组件 | 最小代码能力 | 重点验收 |
|---|---|---|
| constructor / ALV | ERC20 继承、固定管理员与恢复地址、factory 查询与 ABI 身份校验 | 地址、chainId、资产顺序、fee、spacing；份额不得转至自身 |
| deposit / previewDeposit | ERC20 _mint、余额快照、SafeERC20、Math.mulDiv floor/ceil | T01–T02 |
| redeem | ERC20 _burn、按烧毁前 S 比例拆分闲置/登记 LP/L、实际到账、全退清仓 | T03–T05、T10 |
| oracleState / canEnterV3 | V3 observe、slot0、signed mean tick；范围参数检查 | T06、F01 |
| rebalance | 调用内部 V2 add/remove 与 V3 mint/decrease/collect/burn；原子切换，模式登记 | T07、F02 |
| exitToIdle | 复用完整撤仓路径，无价格门禁 | T07、T09 |
| restoreInventory | V2 固定双币路径、精确输入、minOut、临时授权 | T08 |
| pause/unpause/clearEmptyAssets | 独立暂停位、固定权限、空库核心资产恢复 | T01、T09 |
| 状态／事件 | 持仓字段与实际余额、ALV 标准查询、策略结果事件 | T10 |

在 AdaptiveLiquidityVault.sol 顶部同文件声明必要 ABI（无需独立 interfaces 目录或接口文件），V2 包括 Router02、Factory、Pair（查询、add/remove、exact-input swap）；V3 包括 NPM、Factory、Pool（positions、mint、decrease、collect、burn、ownerOf、slot0、observe、liquidity、标识查询）。

不在源码中复刻底层协议。

NPM 将 token0/token1 与 USDC/WETH 顺序明确对应，实收以余额差额为准。

所有仓位由 Vault 统一持有，不创建外部托管适配器。

固定管理员与自定义暂停规则不需要可移交 Ownable。


先实现 Idle 份额及标准 ERC20 行为，再独立验证 V2 和 V3 的进入、部分/全部退出及资产记账，最后组合 TWAP、双向迁移与受限库存恢复。部署验证依赖链上接口；主网分叉测试需 RPC 与固定区块，Mock 仅用于确定性边界。

## 3. 固定参数

| 项目 | V1 |
|---|---|
| 资产 | Ethereum USDC（6 decimals）、WETH（18 decimals）；ALV（名称 Adaptive Liquidity Vault，符号 ALV，18 decimals） |
| V2 | 固定 USDC/WETH Pair 及 Router02 |
| V3 | 固定 USDC/WETH 0.30% 池及 NonfungiblePositionManager、spacing=60、最多一个 NFT |
| TWAP | 独立 USDC/WETH 0.05% V3 池，observe([1800,0]) |
| V3 入仓区间 | 管理员指定 tickLower/tickUpper，两端对齐 spacing=60、合法且有序；参考 meanTick 与交易池现价 tick 均严格在区间内才可新建仓位 |
| 首笔 | 管理员至少存入100 USDC且 WETH>0；1 USDC初始对应1 ALV |
| 交易保护 | 每次操作由用户/管理员提交相应最小输入或输出与 deadline；固定接收地址、支出上限、临时授权清零 |
| 费用 | 无管理费、业绩费；LP手续费及实际资产变化归所有 ALV 持有人 |
| 验证 | Foundry 本地 mock 与 Ethereum 区块 24,000,000 主网分叉 |

策略输入由 Admin 负责，V1 采用明确的单次交易下限与区间校验。管理员自选合法 V3 区间、用户最小份额/赎回下限、管理员提交的协议投入/输出下限和实际资金上限负责 V1 的可预期执行。管理员受信任谨慎设置参数，V1 不提供独立抗操纵价格估值或最优收益保证。

## 4. 资金会计

### 4.1 首笔与后续入金

只接受未暂停且 mode=Idle 的 deposit。S=totalSupply()；A_U、A_W 为调用开始时 Vault 实际 USDC/WETH 余额（均按代币原始单位）。

- 首笔 S=0：仅管理员，要求无登记仓、原有核心余额均为零（否则先 clearEmptyAssets）。输入 maxU≥100e6、maxW>0，实收必须等于输入；铸 maxU×1e12 ALV 最小单位，满足 minShares。首笔两币价格比例由管理员自选，初始份额数量按 USDC 定义，仅代表相对权益，不承诺 1 ALV=1 美元。没有强制价值均衡或 TWAP 门禁。
- 后续 S>0：必须 A_U>0 且 A_W>0，两个输入上限正，按相同快照计算：

  ~~~text
  shares = min(floor(maxU×S/A_U), floor(maxW×S/A_W))
  usedU = ceil(shares×A_U/S)
  usedW = ceil(shares×A_W/S)
  ~~~

  - shares>0 且 ≥minShares，实收均不超过输入上限且精确到账；仅扣 usedU/usedW，未用上限从未转入。
- 铸给 msg.sender；存入后全部资金留在 Idle，等待下一次管理员执行 rebalance。管理员可通过 exitToIdle 明确开启新的入金窗口；持有人不需要等待窗口才能赎回。Idle 期间无 LP 手续费收益。
- 未暂停且 deadline 合规时，活跃 V2/V3 仓位的 deposit 返回 NotIdle；不需要为入金估算 V3 实时仓位资产或未领取费用，也不会出现新资金长期闲置，却分享旧仓位收益的问题。该限制是 V1 明确的流动性接入方式。
- S>0 时直接转入的核心代币计为共有闲置资产，不铸 ALV；S=0 时直接转入的核心代币无份额权益，通过 clearEmptyAssets 转到部署时固定、非零且不等于 administrator 或 Vault 自身的 recoveryRecipient；零余额 NoAssetsToClear。不承诺找回原发送者。

例：Idle 有4000 USDC、2 WETH、4000 ALV，用户上限500 USDC、0.5 WETH，实际收500 USDC、0.25 WETH并铸500 ALV。

### 4.2 持仓记账与赎回

登记 V2 LP 数量 H 及 V3 tokenId；mode=Idle 时 H=0、无登记 tokenId。V3 实际 L 读取登记 NFT positions；同一 NFT 的外部增配赠与归共同资产。未登记 LP/NFT 不入账，可能滞留。不得向任意外部地址移交底层仓位。

redeem(shares,minU,minW,deadline) 在所有状态（含暂停、oracle 无效）允许调用；仅烧 msg.sender 份额，0<shares≤其余额。先记录原总供应 S；若 V3 活跃，先 collect 全部可领费用到 Vault，按实际余额到账入账，不按事件或估算计数。快照闲置 I_U/I_W。

| 模式 | 部分赎回 |
|---|---|
| Idle | floor(I_i×shares/S) |
| V2 | 撤 floor(H×shares/S) 个受管 LP，核验实际移除量；将对应实际赎回资产与 floor(I_i×shares/S) 相加 |
| V3 | 减 floor(L×shares/S) 流动性，随后 collect；实际到账差额与 floor(I_i×shares/S) 相加 |

V2 Pair 如已有额外未登记的 Pair 自持 LP，部分退出仅将实际到账中对应本次 LP 比例的金额归本次赎回者；额外到账留 Vault 共享。具体以调用前 Pair 自持 LP 量 J 为基准，正常 J=0 时全部实际撤仓到账计入；J>0 时本次 LP 量 h 所对应的到账为 floor(实际到账×h/(h+J))。仅基于官方固定 Pair 语义；验收独立覆盖。

若部分赎回存在仓位但比例 LP/L 为零，DustRedemption；V2 burn 任一侧因舍入不足而失败，底层错误传播并整体回滚。

两币最终输出均零亦 DustRedemption；单边实际输出允许，但零侧 min 必须为零，跳过零额 transfer。

最终用户 minU/minW 校验实际总输出（不要求为每一次协议子操作单独估价），不满足 MinOutputNotMet，整笔交易回滚。

所有赎回比例计算使用烧份额前 S，向下取整；销毁 ALV、仓位变化、返还资产原子完成。

用户可合并份额或等待管理员全撤仓后再赎回极小份额。


最后赎回 shares==S：完整撤销登记仓，V3 顺序 collect→decrease全部→collect→确认 L/tokensOwed 清零→burn NFT，将全部实际核心余额返还，清除 mode、H、tokenId、tickLower/Upper。暂停位保留；重新初始化需满足首笔条件。未登记资产仍不进入份额账本，不应影响 S=0 后重启。没有为 V3 资产设计复杂的实时估值、最小可赎回份额查询或提前预测撤仓金额；界面显示持仓数量和闲置余额，用户可自行给出下限。

### 4.3 只读边界

idleBalances：实际 USDC/WETH 余额，包括空库待清理资产。
positionState：登记 LP、NFT ID、当前 L、上下界；无对应仓位为零。
previewDeposit：只在 Idle 做会计估算；使用相同公式，首笔有旧余额 UnclearedAssets，首笔低于最低金额或 WETH=0 为 InvalidAmount，非首笔任一资产余额为零 ZeroAssetSide，零输入或零份额 InvalidAmount；忽略 caller/admin、暂停或授权；不写状态。活跃仓返回 NotIdle。预览成功不保证真实入金成功。
oracleState：参考有效性、meanTick、交易池 spotTick；不强制返回美元价格。参考池有效性或交易池现价检查失败时返回 (false,0,0)。
canEnterV3(tickLower,tickUpper)：只读判断指定区间合法且参考 TWAP 与现价 tick 均严格在内，返回 bool，无效返回 false；不决定目标池，也不保证资金足够或交易成功。

## 5. 策略和迁移

### 5.1 管理员选择目标，合约校验 V3 入仓

固定 Admin 可根据参考 TWAP、现价及持仓情况选择 V2 或 V3；用户可通过公开查询了解当前状态，自主选择存入或赎回。已有共同仓位中每一枚 ALV 的权益均相同；不能由个别用户指定全池目标。合约不根据 tick 自动将 V3 变为 V2，也不需要链下审批。

读取固定 0.05% 参考池过去1800秒累计 tick，对负数余项向下取整；读取0.30%交易池当前 slot0 tick。参考池未初始化、历史不足、观察失败或当前流动性为零，或交易池无有效价格，oracleState 返回 (false,0,0)。

- targetMode=1（V2）：tickLower=tickUpper=0，可选择 V2 全范围流动性；不需要 V3 的区间或 TWAP 有效性约束。V2 仍受实际投入/撤仓下限和资金检查约束。
- targetMode=2（V3）：管理员提供上下界，要求 [-887220,887220] 内、均为60的整数倍、lower<upper。
  实际 V3 新入仓或重锚前必须 oracle 有效，且 lower<meanTick<upper、lower<spotTick<upper；相等也不符合。
  区间非法 InvalidRange，参考无效 OracleUnavailable，任一 tick 不在严格区间内 PriceOutsideRange。
  此校验是本 Vault 的双边新入仓规则，并非 Uniswap V3 协议自身限制。
- 当前 V3 仓位价格出界时仍保持 V3，不自动迁移；管理员可等待价格回归、选择新的合法 V3 区间、切换 V2 或调用 exitToIdle。V2 选择也不要求价格超出任何 V3 区间。TWAP 是新建 V3 仓位的明确校验和管理员决策参考，而非自动选池信号。

没有固定区间宽度、冷却或滞回。管理员应避免无意义的频繁迁移，承担策略选择与执行风险；V1 不承诺最优策略及独立价格安全。参考池与1800秒窗口需在分叉验证。

### 5.2 执行 rebalance

仅 Admin、未暂停、deadline 合规且 S>0。

targetMode 仅允许1或2，其他 InvalidMode；先检查模式、区间结构（V2 必须两个 tick 均0，否则 InvalidRange），再判断是否实际改变。

当前 V2 且目标仍 V2、当前 V3 且目标仍 V3 且上下界完全相同均 NoChange；原模式 Idle 且余额已知为单边或双零时也 NoChange。

上述分支不 collect、不交易，不使用成交下限或要求 TWAP 有效，但仍须通过权限/暂停/期限/份额/目标/区间结构校验。

其余路径若目标 V3（含有旧仓、事后可能撤成单边的情况），在撤出任何旧仓之前执行 §5.1 TWAP 与 spot 校验。

失败回滚并保留原仓，不自行改为 V2。


真正需要切换或重锚时，在一次交易中：
1. 若有 V2 LP，Router02.removeLiquidity 撤出全部登记 LP；若有 V3 NFT，collect、decrease 全量、collect、burn，将实际 USDC/WETH 留 Vault。
2. 校验 Admin 提供的 minExitU/minExitW 对本次撤仓和归集的实收；若无旧仓且实际尝试入仓，要求两值为0；无旧仓且双边不足而 NoChange 或目标/范围相同 NoChange 时，不使用 exit/entry minima。撤仓成功后 mode=Idle。
3. 两币余额均>0 时，要求 minEnterU/minEnterW 均>0，使用当前闲置余额为各侧最大支出，调用所选 Router02.addLiquidity 或 NPM.mint；V3 使用 Admin 提交并校验通过的上下界。核验实际两币支出达到各自最低投入、不超过授权上限，新增 LP/L 为正（底层不回滚但实际入仓支出/凭证不符时 ReceiptMismatch）；仅登记实际新增 LP 余额差额或新铸 NFT，不将未登记资产计入。所有余量留 Vault。
4. 撤仓后实际单边或双零时保持 Idle，不尝试自动兑换；旧仓已撤出则返回真实 Switched 至 Idle，原本就 Idle 则 NoChange。若两币均正且尝试入仓但底层失败或实际未达下限，整笔回滚，包括旧仓撤出。Admin 可先 exitToIdle，再独立恢复库存及重新选择目标。

返回值：0 NoChange、1 Switched（包含撤至 Idle）、2 Recentered（V3→新 V3 NFT 成功）。实际最终模式以 mode()、StrategyChanged 和 StrategyEvaluated 为准。

示例：Admin 选择 V3 及合法区间，若两个 tick 均在区间内即可从 V2→V3；以后即使 V3 超出区间，也可由 Admin 选择 V2→执行原币迁移，或选新 V3 区间。若撤出后只有一种代币，留 Idle，再按 §5.3 恢复双边库存。迁移不转换 LP/NFT 凭证本身，而是撤原币、用原币建立新仓。

### 5.3 受限库存恢复与应急

restoreInventory(amountIn,minOut,deadline) 仅管理员、未暂停、S>0、Idle 且恰好一侧余额为正。

输入币自动为有余额侧，输出币为缺失侧，固定 Router02 的 USDC/WETH 直连；0<amountIn<该余额，minOut>0；按实际输出核验，临时授权不超过 amountIn，清除授权；资金始终归 Vault。

成功后保持 Idle，两侧余额均正；管理员负责选择合理 amountIn/minOut，不能选择其他交易路径或接收方。

没有自动半仓或复杂价格优化。

管理员可选择不提交交易；若已调用且市场无法成交或输出未达下限则整笔失败回滚，用户仍可按实际原币赎回。

禁止空库或双边库存时调用。


exitToIdle(minU,minW,deadline) 仅管理员，有登记仓位即可调用，暂停或 oracle 无效不影响原币退出。完整撤仓复用 rebalance 的撤仓步骤，核验输出下限，成功清除仓位并进入 Idle。无登记仓 NoPosition。管理员可据此安排新入金窗口；暂停中需 unpause 才能接收入金。仅作原币撤仓，不转钱给管理员。

### 5.4 执行保护与权限

空库清理需核对 Vault 核心币全额扣减及固定接收方实收，异常 ReceiptMismatch；所有其他动作对实际资产转移和凭证变动核对相应实收/实付。

所有底层 LP/NFT 接收方和资金归集为 Vault（空库清理仅转固定 recoveryRecipient），赎回仅付款给 msg.sender；所有八个业务入口 nonReentrant，SafeERC20。

增加流动性的 minEnter 是最低实际投入（不是最大支出），amountDesired 及临时 allowance 才是支出上限。

退出的 minExit 是最低实收，赎回的 minU/minW 是最终用户输出下限。

赎回与撤仓的两侧下限可各自为0；入仓必须产生双边正投入，minEnterU 与 minEnterW 各自均须大于0（只在实际入仓时）。

deadline==block.timestamp 合法，过期回滚。

成功后清空临时额度；失败全部回滚。

管理员给定下限并承担策略执行质量；V1 不提供独立价格估值和防操纵保证。


固定 admin 地址（即策略管理员），允许 EOA/多签，无第二管理员角色、不可移交或修改固定协议/接收方。Admin 手工选择目标模式和新 V3 区间并调用；不审核用户存取。暂停只阻止 deposit/rebalance/restoreInventory，不阻止 redeem/exitToIdle/clearEmptyAssets；pause 不自动清仓。无自动执行、治理或管理员提取共同资产的路径。

## 6. 公开接口、状态与事件

构造函数 AdaptiveLiquidityVault(address admin,address recoveryRecipient)。

两个地址非零、不同、非 Vault。

正式集成使用 Ethereum 固定 USDC/WETH、factory、V2 Router02、V3 NPM，池地址由 factory 查找且核对 chainId=1、资产顺序、fee、spacing 及代码；测试 harness 单独构建隔离；本地 Mock 可在测试链设置 chainId=1 并用 vm.etch 在固定地址布置替身和初始化对应状态，或使用独立可配置内部核心与固定生产 wrapper，正式入口不得公开替换策略或协议地址。

Solidity ^0.8.28、OpenZeppelin v5.1.0；只声明必要 Uniswap ABI 接口，不导入 0.5/0.6/0.7 旧实现。

TWAP 直接调用 observe 和整数平均 tick，不需要 TickMath、LiquidityAmounts 或旧 OracleLibrary。

份额乘除用 OZ Math.mulDiv，向上取整用对应 Rounding.Ceil。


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

Mode：Idle=0、V2=1、V3=2。NFT ID 使用独立登记标记或固定 NPM 的有效 tokenId，不把任意 NFT 转入视为入仓。ALV 常规 ERC20 余额/总量/授权查询一并提供。

| 模式/暂停 | deposit | redeem | rebalance | exitToIdle | restoreInventory |
|---|---|---|---|---|---|
| Idle/否 | 首笔或双边比例入金 | 允许 | 管理员、S>0 | NoPosition | 管理员、单边且S>0 |
| V2/否 | NotIdle | 允许 | 管理员 | 管理员 | NotIdle |
| V3/否 | NotIdle | 允许 | 管理员 | 管理员 | NotIdle |
| Idle/是 | VaultPaused | 允许 | VaultPaused | NoPosition | VaultPaused |
| V2/是 | VaultPaused | 允许 | VaultPaused | 管理员 | VaultPaused |
| V3/是 | VaultPaused | 允许 | VaultPaused | 管理员 | VaultPaused |

所有“允许”适用相应余额、调用方、deadline、下限及异常条件；错误检查按 §6.2 顺序；普通用户入金和赎回无需管理员批准。clearEmptyAssets 仅 S=0、Idle、无登记仓、至少一币非零；暂停不影响。管理员 pause/unpause 在所有模式适用，同状态重复调用回滚。

### 6.1 事件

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

首笔及后续入金同发 Deposited；部分赎回 Redeemed，最后赎回若有仓先 StrategyChanged 再 Redeemed。

真正 rebalance 发 StrategyChanged（含 V3重锚的同模式、新tokenId），再 StrategyEvaluated；StrategyChanged.operator 为实际调用者，tokenId/v2LP 为操作后登记值（不适用字段为0，退出Idle均为0）；最后 Idle→Idle 赎回不发 StrategyChanged。

InventoryRestored、EmptyAssetsCleared 金额为实际执行额；NoChange 只发 StrategyEvaluated；exitToIdle 发 StrategyChanged；恢复/清理/暂停各发自身事件。

外部协议和 ERC20 日志另计；失败无业务事件。


### 6.2 错误及检查顺序

**constructor**

- InvalidConfiguration

**deposit**

1. VaultPaused
2. Expired
3. NotIdle
4. Unauthorized（首笔非管理员）
5. UnclearedAssets（首笔有旧余额）
6. ZeroAssetSide（非首笔）
7. InvalidAmount（零输入/低于首笔门槛/零份额）
8. MinSharesNotMet
9. ReceiptMismatch

**previewDeposit（只读）**

1. NotIdle
2. UnclearedAssets（首笔）
3. ZeroAssetSide（非首笔）
4. InvalidAmount（零输入/低于最低首笔金额/零份额）

**redeem**

1. Expired
2. InvalidShares
3. DustRedemption
4. MinOutputNotMet
5. ReceiptMismatch

**rebalance（按执行阶段，非全局错误优先序）**

按实际执行阶段判断，不表示一条全局优先序。

- Unauthorized
- VaultPaused
- Expired
- EmptyVault
- InvalidMode
- InvalidRange
- OracleUnavailable
- PriceOutsideRange
- InvalidAmount（实际需入仓但投入下限非法，或无旧仓却要求非零撤仓下限）
- MinOutputNotMet（撤仓不足）
- ReceiptMismatch（支付/收款或凭证异常）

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
6. InvalidInventory（非恰好单边）
7. InvalidAmount（兑换量/下限非法）
8. MinOutputNotMet
9. ReceiptMismatch

**pause/unpause**

1. Unauthorized
2. AlreadyPaused / NotPaused

**clearEmptyAssets**

1. InvalidState
2. NoAssetsToClear
3. ReceiptMismatch

**ALV transfer/transferFrom 至 Vault**

- InvalidShareRecipient


rebalance 按执行阶段校验：先权限/暂停/期限/份额/目标/区间结构，同范围/同V2或原Idle缺一侧直接 NoChange；其余请求V3先校验 TWAP 与 spot；随后实际撤仓并校验收款；只有在需要入仓且可用双币均正时校验 minEnter 并执行。

因此旧仓撤出阶段的 MinOutputNotMet 可能优先于入仓参数错误。

库重入错误优先于业务检查，底层 SafeERC20/Router/NPM 错误传播，转账不精确或凭证异常 ReceiptMismatch；所有状态及事件整体回滚。

previewDeposit 不校验 caller、权限、暂停、许可，只执行会计检查。


## 7. 最小验收（实现后执行）

**T01**

- 首笔最低100 USDC、WETH>0、6→18位铸造、非管理员、旧余额清理、空清理、minShares、deadline、实收差异

**T02**

- Idle比例铸造、两个上限的较小份额、向上取整、未扣余额、零一侧、活跃模式拒接存款、ALV转让后赎回、禁止份额误转自身

**T03**

- Idle部分/全部赎回，两币向下取整，单边实际输出、min不足、双零及极小份额错误

**T04**

- V2 add/remove、LP实际使用/移除/总供应关系、临时授权清零、未用资产留Vault；
- 部分赎回与最后退出、异常Pair自持LP的共享处理

**T05**

- V3 mint/decrease/collect/burn，使用登记tokenId、手续费按余额归集不重复计、部分比例L、全退两字段归零、单边实际输出；
- 未登记LP/NFT不计入

**T06**

- TWAP 1800窗口、历史不足/零流动性/读取失败、负余项 floor；
- 上下界顺序、60对齐、合法区间；
- meanTick 和 spotTick 分别验证严格区间内/等边界/越界，canEnterV3 正确；
- 无效 oracle 阻止新V3但不影响V2选择

**T07**

- 管理员选择 Idle→V2/V3、V2↔V3、V3新范围重锚；
- 非法目标/区间、V2非零tick参数、无效oracle/区间外拒绝新V3且旧仓不动；
- 价格出界不自动切换；
- 相同目标及范围NoChange；
- 原 Idle 单边/双零且结构等前置校验通过时 NoChange（V2/V3 均不要求 oracle 或 minima）, 只发 StrategyEvaluated；
- 旧仓撤出后单边Idle、真实 Switched；
- 执行失败原子回滚

**T08**

- 单边Idle恢复：管理员限定兑换量、固定路径/接收方、minOut、余额双正；
- 双边/双零/空库/暂停拒绝；
- 失败原子回滚；
- 恢复后可重新迁移

**T09**

- 六态操作矩阵；
- 暂停仍可赎回、管理员仍可exitToIdle；
- 未暂停可开放入金窗口；
- 最后赎回保留暂停位、解暂停后重启；
- 权限及复合错误检查

**T10**

- 账本恒等式：ALV总供应=所有参与地址余额和；
- 最多一个登记活跃仓；
- 实际资产入出与余额一致；
- 失败不改余额/份额/授权/仓位；
- 事件与查询语义

**F01**

- 固定区块24000000核对真实池地址、资产顺序、fee/spacing、observe窗口和独立meanTick；
- 记录具体市场状态，不能预设价格恰好满足策略

**F02**

- 真实 V2 与 V3 增减仓、费用收取、完整双向迁移及资产返还；
- 在正式固定配置上先验证真实 oracle 及合法区间并运行真实执行路径；
- 若该区块不具备有效 oracle 或入仓条件，记录原因并断言生产路径按规格拒绝，未执行的实际路径不得声称通过。
- 测试专用 Harness 可补充真实协议执行与可控 oracle 的集成场景，但不得替代 F01 或正式路径验收


未执行上述测试；只列实现验收要求。

## 8. 协议参考与集成依据

| 功能 | 参考来源 | 本项目新增 |
|---|---|---|
| 代币份额及托管 | OpenZeppelin ERC20、SafeERC20 | 两币比例份额与销毁 |
| V2添加/移除、兑换 | 官方 Router02/Pair | LP凭证和实际余额管理 |
| V3位置管理 | 官方 NonfungiblePositionManager | 共享单仓、按L比例撤回 |
| V2→V3 | 官方 V3Migrator | 双向迁移、统一Vault接收 |
| TWAP | 官方 V3 OracleLibrary/Pool.observe | 只需平均tick并判定区间；避免实时价格换算 |
| 双资产份额/流动性管理 | Gamma Hypervisor | 仅Idle允许入金、简化仓位计量 |
| 策略执行 | Arrakis | 统一 Admin 选择目标并受合约规则校验，不实现自动化或多策略 |

官方资料：[V2 Router02](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router02.sol) · [V2 Pair](https://github.com/Uniswap/v2-core/blob/master/contracts/UniswapV2Pair.sol) · [V3 Position Manager](https://github.com/Uniswap/v3-periphery/blob/main/contracts/NonfungiblePositionManager.sol) · [V3Migrator](https://github.com/Uniswap/v3-periphery/blob/main/contracts/V3Migrator.sol) · [OracleLibrary](https://github.com/Uniswap/v3-periphery/blob/main/contracts/libraries/OracleLibrary.sol) · [Gamma Hypervisor](https://github.com/GammaStrategies/hypervisor) · [Arrakis](https://docs.arrakis.finance/arrakis-pro) · [OpenZeppelin Math v5.1.0](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.1.0/contracts/utils/math/Math.sol)。


## 9. 假设、限制与工程交付

ALV代表市场风险资产，存在无常损失、价格变化、舍入、协议故障、空闲资金收益损失、人工执行延迟及管理员设置下限不当。USDC 可升级且具黑名单，依赖代币行为或底层协议失败可能使赎回回滚；实际零额侧跳过转账，但不提供任选币种赎回。假设标准精确转账 ERC20，不支持重定基、转账税或外部回调；不承诺异常资产救援。未登记 LP/NFT/其他ERC20误转可能永久滞留；空库误转核心币只按固定地址清理。

V1 不实现独立实时V3估值、活跃模式入金、复杂库存优化、滞回/冷却、自动keeper、升级、ERC4626、多池或多仓位。上述功能可作为后续版本扩展。

计划目录：README.md、liquidity vault产品设计.md、src/AdaptiveLiquidityVault.sol、test/AdaptiveLiquidityVault.t.sol、foundry.toml（待配置）。

接口均可同文件声明；本地模拟与主网分叉测试在同一个测试文件的不同测试合约/函数中隔离，不删减 T01–T10、F01–F02。

实现顺序：Idle双币份额→V2存取→V3单仓与费收取→TWAP范围→原币双向迁移及恢复→权限边界与Mock/分叉验收。

先固定功能验收规格，再逐模块实现及编写测试；当前源码和测试文件均为空，Foundry 配置、合约、测试、审计和部署尚未完成。

