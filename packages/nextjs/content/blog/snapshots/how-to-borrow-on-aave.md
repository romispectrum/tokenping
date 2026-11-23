# Data snapshot: how-to-borrow-on-aave

Every on-chain figure, rate, gas cost, label and dated fact in `content/blog/how-to-borrow-on-aave.mdx`, read or opened
on 2026-11-23. All times are UTC. Scripts and raw outputs were kept outside the repo. Individuals are deliberately not
named. Tether on Arbitrum is written USDT0 here; its on-chain symbol uses the tugrik sign. The research notes, with the
source after each fact, follow.

Compiled 2026-11-23, 14:57 to 15:16 UTC. Every fact below was read or opened in that window. Times are UTC.

How to read this note:

- **On-chain reads** name the chain and block. RPCs: `ethereum-rpc.publicnode.com`, `arbitrum-one-rpc.publicnode.com`,
  `base-rpc.publicnode.com` (`cast call --block` or JSON-RPC `eth_call` pinned to the block). Arbitrum logs came from
  `arb1.arbitrum.io/rpc` because publicnode refuses Arbitrum blocks older than a few seconds ("Archive requests require
  a personal token").
- **Web facts** carry the URL right after the fact. Aave help guides and docs were fetched as Markdown (`.md` suffix,
  which https://aave.com/llms.txt documents). Page text is paraphrased; short verbatim strings are in quotes.
- **Interface source**: github.com/aave/interface, branch `main`, commit `1aef62b5cee1d873fe9ff8a723c35073549758f6`
  (committed 2026-11-23 10:07:25). UI strings are reproduced exactly, with file and line.
- **Protocol source**: github.com/aave-dao/aave-v3-origin, branch `main`; last commit touching `ValidationLogic.sol` is
  `73e03ff12b99ca6e530a78f1fdfd258d6fa6485e` (2026-03-17).
- **Not stated** = the page read does not say it. **Unconfirmed** = I could not open or check it today.
- Raw outputs and scripts: kept outside the repo (`reserves.py`, `reserves.txt`, `batch.py`, `reserves_l2.txt`,
  `gas.py`, `gas_eth.txt`, `gas_l2.txt`, `gas_arb.txt`, `gas_*.json`, `web/`, `gov/`, `iface/`, `src/`).

## 0. Read these first (surprises)

1. **USDC, USDT and USDT0 still have base LTV 0 on Aave V3 on all three markets today.** They can be supplied and
   borrowed, but they give no borrowing power as collateral. Source of the state: governance thread 25954, posts 18
   (30 Oct 2026) and 25 (2 Nov 2026); no service-provider update in the thread since 2 Nov (last post 21 Nov). Section A.2.
2. **Borrowing stablecoins against WETH, wstETH, WBTC and cbBTC works normally**: none of those reserves is frozen or
   paused, LTVs are 75% to 81%, and USDC, USDT / USDT0 and GHO have borrowing enabled with room under the borrow caps.
3. **Gas on Ethereum is low today.** Median fee actually paid over the last 7,200 blocks: about $0.19 for a supply and
   $0.42 for a borrow. A first loan (approve, supply, borrow, later approve and repay) cost about $0.78 at those
   medians and about $4.85 at the base fee of 3.7 gwei seen at 15:00 UTC. On Base about $0.06, on Arbitrum about $0.03.
4. **Isolation mode and siloed borrowing no longer exist** in the V3 version deployed on these three markets (removed
   in Aave V3.7; `ValidationLogic.sol` on `main` has no such checks). Aave's own help centre still lists an isolation
   mode article and the interface still has isolation strings.
5. The interface asks for the risk checkbox when the health factor after the borrow would be **below 1.5**.

---

## A. On-chain state today

### A.0 Blocks and contracts

| Market        | Block     | Block time (UTC)    | Base fee at block | Pool                                         | PoolDataProvider                             | AaveOracle                                   | POOL_REVISION | Reserves |
| ------------- | --------- | ------------------- | ----------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | ------------- | -------- |
| Ethereum Core | 26478577  | 2026-11-23 14:57:47 | 3.7336 gwei       | `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2` | `0x0a16f2FCC0D44FaE41cc54e079281D84A363bECD` | `0x54586bE62E3c3580375aE3723C145253060Ca0C2` | 12            | 68       |
| Arbitrum      | 526838710 | 2026-11-23 14:59:49 | 0.02019 gwei      | `0x794a61358D6845594F94dc1DB02A252b5b4814aD` | `0x243Aa95cAC2a25651eda86e80bEe66114413c43b` | `0xb56c2F0B653B2e0b10C9b928C8580Ac5Df02C7C7` | 12            | 20       |
| Base          | 61278104  | 2026-11-23 14:59:56 | 0.02069 gwei      | `0xA238Dd80C259a72e81d7e4664a9801593F98d1c5` | `0x0F43731EB8d45A581f4a36DD74F5f358bc90C73A` | `0x2Cc0Fc26eD4563A5ce5e8bdcfe1A2878676Ae156` | 12            | 15       |

DataProvider and Oracle addresses were read from each Pool's `ADDRESSES_PROVIDER()` (`getPoolDataProvider()`,
`getPriceOracle()`), and match `config/aaveConfig.ts` for the two given in the brief. (On Arbitrum and Base the address
and revision reads ran at head a few seconds before the pinned block: Arbitrum 526838492.)

Calls per asset, all at the block in the table: `getReserveConfigurationData(asset)` (ltv, liquidationThreshold,
liquidationBonus, reserveFactor in bps; flags), `getPaused(asset)`, `getReserveCaps(asset)` (borrowCap, supplyCap in
whole tokens), `getReserveData(asset)` (field 2 totalAToken, field 4 totalVariableDebt, field 5 liquidityRate, field 6
variableBorrowRate; ray ÷ 1e25 = % APR, not compounded), `getSiloedBorrowing`, `getDebtCeiling`, and
`AaveOracle.getAssetPrice(asset)` (USD, 8 decimals). Bonus % = bps − 10000.

For every asset below: `isActive` true, `getPaused` false, `stableBorrowRateEnabled` false, total stable debt 0,
`getSiloedBorrowing` false, `getDebtCeiling` 0.

### A.1 Reserve tables

**Ethereum Core, block 26478577**

| Asset  | LTV / LT / bonus (raw bps)         | usageAsCollateralEnabled | borrowingEnabled | isFrozen | Supply cap    | Supplied (% of cap)      | Borrow cap    | Borrowed (% of cap)    | Supply APR | Variable borrow APR | Oracle price |
| ------ | ---------------------------------- | ------------------------ | ---------------- | -------- | ------------- | ------------------------ | ------------- | ---------------------- | ---------- | ------------------- | ------------ |
| WETH   | 81% / 84% / 5% (8100/8400/10500)   | true                     | true             | false    | 2,500,000     | 2,147,745.68 (85.91%)    | 2,150,000     | 1,834,665.49 (85.33%)  | 1.4516%    | **1.9992%**         | $1,781.15    |
| wstETH | 79% / 82% / 6% (7900/8200/10600)   | true                     | **false**        | false    | 1,300,000     | 1,011,226.90 (77.79%)    | 15,000        | 4,061.26 (27.08%)      | 0.0000%    | 0.0050%             | $2,226.38    |
| WBTC   | 81% / 85% / 5% (8100/8500/10500)   | true                     | true             | false    | 50,000        | 36,165.43 (72.33%)       | 1,500         | 811.19 (54.08%)        | 0.0036%    | 0.3201%             | $63,190.26   |
| cbBTC  | 81% / 85% / 7.5% (8100/8500/10750) | true                     | true             | false    | 40,000        | 25,757.53 (64.39%)       | 500           | 93.77 (18.75%)         | 0.0005%    | 0.2682%             | $63,029.85   |
| USDC   | **0%** / 78% / 4.5% (0/7800/10450) | true (flag)              | true             | false    | 5,000,000,000 | 4,152,299,445 (83.05%)   | 4,000,000,000 | 3,166,827,663 (79.17%) | 2.5618%    | **3.7322%**         | $0.99995     |
| USDT   | **0%** / 78% / 4.5% (0/7800/10450) | true (flag)              | true             | false    | 3,480,000,000 | 2,940,490,996 (84.50%)   | 2,800,000,000 | 2,424,656,363 (86.59%) | 2.9294%    | **3.9474%**         | $0.99854     |
| GHO    | 0 / 0 / 0                          | false                    | true             | false    | 1             | 135,217,695 aToken total | 105,000,000   | 95,238,552 (90.70%)    | 0%         | **4.5000%**         | $1.00000     |

Raw rates (ray): WETH borrow 19991656214086068862380860; USDC borrow 37321963994287262943578622, supply
25617781096721338457117741; USDT borrow 39474233520450684498116639; GHO borrow 45000000000000000000000000. Reserve
factors: WETH 15%, wstETH 35%, WBTC 50%, cbBTC 50%, USDC 10%, USDT 10%, GHO 100%. GHO's supply cap of 1 means it
cannot be supplied in practice; it is borrow-only and not collateral.

**Arbitrum, block 526838710**

| Asset                                               | LTV / LT / bonus (raw bps)         | usageAsCollateralEnabled | borrowingEnabled | isFrozen | Supply cap  | Supplied (% of cap)     | Borrow cap  | Borrowed (% of cap)  | Supply APR | Variable borrow APR | Oracle price |
| --------------------------------------------------- | ---------------------------------- | ------------------------ | ---------------- | -------- | ----------- | ----------------------- | ----------- | -------------------- | ---------- | ------------------- | ------------ |
| WETH                                                | 81% / 84% / 5% (8100/8400/10500)   | true                     | true             | false    | 126,000     | 100,942.10 (80.11%)     | 65,000      | 55,139.37 (84.83%)   | 0.8610%    | **1.8543%**         | $1,779.05    |
| wstETH                                              | 75% / 79% / 7.2% (7500/7900/10720) | true                     | **false**        | false    | 34,000      | 24,392.73 (71.74%)      | 1,300       | 65.96 (5.07%)        | 0.0000%    | 0.0017%             | $2,223.75    |
| WBTC                                                | 78% / 82% / 7% (7800/8200/10700)   | true                     | true             | false    | 4,000       | 3,471.97 (86.80%)       | 250         | 116.57 (46.63%)      | 0.0112%    | 0.6679%             | $62,855.86   |
| USDC (native, `0xaf88…5831`)                        | **0%** / 78% / 5% (0/7800/10500)   | true (flag)              | true             | false    | 250,000,000 | 158,947,546 (63.58%)    | 200,000,000 | 147,614,492 (73.81%) | 4.5863%    | **5.4871%**         | $0.99987     |
| USDC.e (bridged, `0xFF97…5CC8`, symbol also "USDC") | 0% / 78% / 5%                      | true (flag)              | false            | **true** | 1           | 985,652                 | 1           | 935,270              | 7.0444%    | 29.6957%            | $0.99987     |
| USDT0 (`0xFd08…Cbb9`)                               | **0%** / 78% / 5% (0/7800/10500)   | true (flag)              | true             | false    | 58,300,000  | 56,461,310 (**96.85%**) | 52,400,000  | 39,621,649 (75.61%)  | 2.2170%    | **3.5104%**         | $0.99819     |
| GHO                                                 | 0 / 0 / 0                          | false                    | true             | false    | 9,409,000   | 492,296 (5.23%)         | 8,470,000   | 445,627 (5.26%)      | 5.3580%    | **6.5769%**         | $1.00000     |

cbBTC is not in Arbitrum's reserve list (`getAllReservesTokens()`; the 20 symbols are in `work/reserves.txt`). Tether on
Arbitrum is listed under the symbol `USDT0`.

**Base, block 61278104**

| Asset  | LTV / LT / bonus (raw bps)       | usageAsCollateralEnabled | borrowingEnabled | isFrozen | Supply cap  | Supplied (% of cap)  | Borrow cap  | Borrowed (% of cap)  | Supply APR | Variable borrow APR | Oracle price |
| ------ | -------------------------------- | ------------------------ | ---------------- | -------- | ----------- | -------------------- | ----------- | -------------------- | ---------- | ------------------- | ------------ |
| WETH   | 81% / 84% / 5% (8100/8400/10500) | true                     | true             | false    | 125,000     | 99,569.12 (79.66%)   | 90,000      | 78,957.04 (87.73%)   | 1.3363%    | **1.9825%**         | $1,775.13    |
| wstETH | 75% / 79% / 6% (7500/7900/10600) | true                     | **false**        | false    | 15,000      | 8,655.26 (57.70%)    | 1,200       | 89.55 (7.46%)        | 0.0001%    | 0.0063%             | $2,218.71    |
| cbBTC  | 81% / 84% / 6% (8100/8400/10600) | true                     | true             | false    | 4,000       | 3,470.71 (86.77%)    | 150         | 88.84 (59.23%)       | 0.0080%    | 0.6280%             | $62,811.79   |
| USDC   | **0%** / 78% / 5% (0/7800/10500) | true (flag)              | true             | false    | 230,000,000 | 180,164,459 (78.33%) | 195,000,000 | 166,573,005 (85.42%) | 4.5096%    | **5.4195%**         | $0.99986     |
| USDbC  | 0% / 78% / 5%                    | true (flag)              | false            | **true** | 1           | 134,559              | 1           | 106,868              | 1.7521%    | 8.8249%             | $0.99986     |
| GHO    | 0 / 0 / 0                        | false                    | true             | false    | 60,000,000  | 1,248,597 (2.08%)    | 45,000,000  | 1,130,023 (2.51%)    | 5.7121%    | **7.0128%**         | $1.00000     |

WBTC and USDT are not in Base's reserve list (15 symbols in `work/reserves_l2.txt`).

Notes on the tables:

- wstETH has `borrowingEnabled` false at reserve level on all three markets while a small debt exists; the app's market
  list labels wstETH's borrow column "E-Mode only" (app.aave.com markets page, read today). So wstETH is collateral for
  a new user, not something to borrow outside E-Mode.
- `usageAsCollateralEnabled` is returned true for USDC and USDT although LTV is 0. The rule that matters is in code:
  `validateUseAsCollateral` returns `getUserReserveLtv(...) != 0` (ValidationLogic.sol lines 509 to 517), and Aave's
  reserve docs say an asset with an LTV of 0% cannot be enabled as collateral
  (https://aave.com/docs/aave-v3/concepts/reserve). The live app says the same about USDC on Core: "USDC cannot be
  supplied as collateral", with "Max LTV 0%", "Liq. Threshold 78.00%", "Liq. Penalty 4.50%"
  (https://app.aave.com/reserve-overview/ for USDC on `proto_mainnet_v3`, read today without a wallet).
- The app shows rates as APY: USDC "Borrow APY, variable 3.80%", ETH 2.02%, USDT 4.03%, GHO 4.60% on Core
  (https://app.aave.com markets page, read today). On-chain APR 3.7322% compounds to e^0.037322 − 1 = 3.80%.

### A.2 What a new user can supply as collateral and borrow today

Based on A.1 (`validateSupply` needs active, not paused, not frozen, under the supply cap; `validateBorrow` needs
active, not paused, not frozen, borrowing enabled, under the borrow cap; new borrowing power needs LTV > 0):

| Market        | Collateral that gives borrowing power (base LTV) | Listed but LTV 0 today (no borrowing power) | Borrowable stablecoins today (variable APR) |
| ------------- | ------------------------------------------------ | ------------------------------------------- | ------------------------------------------- |
| Ethereum Core | WETH 81%, wstETH 79%, WBTC 81%, cbBTC 81%        | USDC, USDT (GHO is never collateral)        | USDC 3.73%, USDT 3.95%, GHO 4.50%           |
| Arbitrum      | WETH 81%, wstETH 75%, WBTC 78%                   | USDC, USDT0 (USDC.e frozen)                 | USDC 5.49%, USDT0 3.51%, GHO 6.58%          |
| Base          | WETH 81%, wstETH 75%, cbBTC 81%                  | USDC (USDbC frozen)                         | USDC 5.42%, GHO 7.01%                       |

WETH, WBTC and cbBTC are also borrowable where listed (rates in A.1).

Frozen reserves, whole market (`getReserveConfigurationData` over every reserve; Ethereum block 26478623, Arbitrum
526840476, Base 61280282):

- Ethereum Core: 36 of 68 frozen (LUSD, CRV, MKR, SNX, BAL, UNI, ENS, 1INCH, FRAX, RPL, sDAI, STG, KNC, FXS, crvUSD,
  ETHx, tBTC, rsETH, eUSDe, FBTC, ezETH and 15 matured PT reserves). None paused. Not frozen with base LTV > 0: WETH,
  wstETH, WBTC, AAVE 69%, cbETH 75%, rETH 75%, weETH 78%, cbBTC, LBTC 70%, eBTC 67%, syrupUSDT 0.05%, BTC.b 73%,
  cirBTC 73%. Not frozen but LTV 0 with a liquidation threshold: USDC, DAI, LINK, USDT, LDO, PYUSD, osETH, USDe, sUSDe,
  USDS, EURC, tETH, XAUt.
- Arbitrum: 10 of 20 frozen (DAI, bridged USDC, EURS, MAI, rETH, LUSD, FRAX, ezETH, rsETH, tBTC). Not frozen with
  LTV > 0: WBTC, WETH, wstETH, weETH 75%. LTV 0: LINK, USDT0, AAVE, native USDC, ARB.
- Base: 4 of 15 frozen (USDbC, ezETH, wrsETH, tBTC). Not frozen with LTV > 0: WETH, cbETH 75%, wstETH, weETH 75%,
  cbBTC. LTV 0: USDC, LBTC, EURC, AAVE.
- Which of these were frozen or at LTV 0 before 29 Oct 2026, and why LINK, AAVE, ARB, DAI and others are at LTV 0:
  **Unconfirmed** (no historical read, and the thread below names only the stablecoin keep-list).

Governance record (https://governance.aave.com/t/25954, "Binance Hot Wallet Exploit: Aave's Response", created
2026-10-30 00:59, 50 posts, last post 2026-11-21 12:46; read via the forum's JSON today):

- Post 1 (30 Oct, risk service provider): on 29 Oct 2026 an exploiter of a Binance hot wallet supplied 60M USDT on
  Aave V3 Ethereum Core and borrowed 19,762 WETH between 20:58 and 21:01; guardians then froze 175 reserves on Aave V3
  across 16 networks and 117 on Aave V4 between 21:42 and 23:04. A freeze blocks new supply and new borrows; repay,
  withdraw and liquidations keep working. No market was paused.
- Post 18 (30 Oct 13:49): rollback in four waves. All V3 reserves frozen in the incident are unfrozen with LTV kept at
  0; LTV is then restored for most reserves; a keep-list (USDT, USDC, USDT0, POL, WAVAX, sAVAX, XAUt, PAXG, OP and
  their bridged or wrapped versions) stays at LTV 0 on V3 (including E-Mode) and collateral factor 0 on V4. The post
  says LTV 0 only stops these assets from adding new borrowing power; supplying, withdrawing, borrowing and repaying
  them works as normal, and existing positions keep their liquidation thresholds. Borrow caps were cut to about 2%
  above pre-exploit borrow size.
- Post 25 (2 Nov, 18:21): LTV restored for the non-stablecoin keep-list assets (WPOL, WAVAX, sAVAX, XAUt E-Modes).
  USDT, USDC and USDT0, including bridged versions, stay at LTV 0 on V3 and collateral factor 0 on V4; restoring them
  is "the next step we will consider". Slope2 cuts were reverted on 1 Nov.
- Posts 26 to 52 (4 to 21 Nov): users asking for a timeline; **no service-provider post after 2 Nov** in the thread.
- On-chain today this still holds: USDC, USDT, USDT0 at LTV 0 on all three markets (A.1).
- The 10 Nov proposal "[ARFC] Repositioning Aave V3 Core Around Established & Liquid Collateral"
  (https://governance.aave.com/t/26191) now has 10 posts, last on 2026-11-22. On-chain today rsETH and tBTC are frozen
  on Core while osETH, LBTC and rETH are not; whether that comes from this proposal: **Unconfirmed** (post bodies not
  re-read today).

### A.3 Oracle prices, Ethereum block 26478577

`AaveOracle 0x54586bE62E3c3580375aE3723C145253060Ca0C2`, `getAssetPrice`: WETH 178115000000 = **$1,781.15**; WBTC
6319025595552 = **$63,190.26**; cbBTC 6302984500000 = $63,029.85; wstETH 222637543110 = $2,226.38; USDC 99994736;
USDT 99854242; GHO 100000000.

### A.4 Gas

Method: `eth_getLogs` on each Pool for `Supply`, `Borrow`, `Repay`, `Withdraw`, plus `Approval` logs of USDC (and USDT
on Ethereum) with the Pool as spender; then `eth_getTransactionReceipt` and `eth_getTransactionByHash`. Kept only
successful transactions sent directly to the Pool (or the WrappedTokenGateway, or the token for approvals) whose
selector is the plain function, so aggregator and bot bundles are excluded. Fee = gasUsed × effectiveGasPrice (+
`l1Fee` on Base). USD at the Ethereum oracle price $1,781.15 per ETH. Script `work/gas.py`.

**Ethereum**, blocks 26471391 to 26478590 (7,200 blocks, about 24 h), head 15:00:23, head base fee 3.745 gwei:

| Transaction                         | n   | Median gas used (min to max) | Median fee paid | Same gas at 3.745 gwei |
| ----------------------------------- | --- | ---------------------------- | --------------- | ---------------------- |
| ERC-20 `approve` (USDC/USDT → Pool) | 143 | 48,897 (26,420 to 55,906)    | $0.043          | $0.33                  |
| `Pool.supply`                       | 570 | 155,644 (138,282 to 212,659) | $0.19           | $1.04                  |
| `Pool.supplyWithPermit`             | 89  | 185,173                      | $0.20           | $1.24                  |
| Gateway `depositETH` (supply ETH)   | 302 | 158,793 (152,522 to 205,093) | $0.22           | $1.06                  |
| `Pool.borrow`                       | 833 | 314,598 (236,580 to 701,671) | $0.42           | $2.10                  |
| Gateway `borrowETH`                 | 23  | 283,449                      | $0.90           | $1.89                  |
| `Pool.repay`                        | 315 | 157,366 (137,436 to 171,628) | $0.08           | $1.05                  |
| `Pool.repayWithPermit`              | 68  | 181,732                      | $0.10           | $1.21                  |
| `Pool.repayWithATokens`             | 9   | 164,104                      | $0.09           | $1.09                  |
| Gateway `repayETH`                  | 26  | 163,485                      | $0.62           | $1.09                  |
| `Pool.withdraw`                     | 460 | 184,205                      | $0.14           | $1.23                  |
| Gateway `withdrawETH`               | 103 | 300,062                      | $0.28           | $2.00                  |

Median effective gas price in the sample was 0.24 to 2.1 gwei depending on the transaction type (most around 0.7), so
the 3.7 gwei at 15:00 was a busier moment than the day's median. Gateway address seen:
`0xd01607c3c5ecaba394d8be377a08590149325722`.

**Base**, blocks 61259295 to 61279294 (20,000 blocks, 13:57:14 to 15:03:54, about 67 minutes), head 15:03:54, head base fee 0.0178 gwei; fees include `l1Fee`:
approve n=22, 55,449 gas, **$0.0040**; `Pool.supply` n=109, 164,865, **$0.0142**; `depositETH` n=48, 158,902,
$0.0156; `Pool.borrow` n=125, 286,513, **$0.0245**; `borrowETH` n=3, 312,978, $0.0216; `Pool.repay` n=74, 159,950,
**$0.0138**; `Pool.withdraw` n=121, 194,982, $0.0168; `withdrawETH` n=41, 313,353, $0.0249. Median effective gas price
0.042 to 0.048 gwei. Gateway `0xa0d9c1e9e48ca30c8d8c3b5d69ff5dc1f6dffc24`.

**Arbitrum**, blocks 526800207 to 526840206 (40,000 blocks, 12:10:14 to 15:06:04, about 2 h 56 min), head 15:06:04, head base fee 0.0204 gwei; only
the first 240 of 1,230 transactions with Pool events were inspected (public RPC rate limit): approve n=12, 56,008
gas, **$0.0020**; `Pool.supply` n=47, 163,487, **$0.0058**; `depositETH` n=9, 181,320, $0.0065; `Pool.borrow` n=32,
308,848, **$0.0110**; `borrowETH` n=11, 341,259, $0.0128; `Pool.repay` n=12, 165,700, **$0.0062**; `repayETH` n=2;
`Pool.withdraw` n=6, 180,520, $0.0065; `withdrawETH` n=7, 329,947, $0.0119. Gateway
`0x5283beced7adf6d003225c13896e536f2d4264ff`.

A first loan, summing medians (approve collateral, supply, borrow; later approve the stablecoin and repay):

| Market   | ERC-20 collateral (5 transactions)                                                                | ETH collateral (`depositETH`, no approve; 4 transactions)       |
| -------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Ethereum | 0.043 + 0.19 + 0.42 + 0.043 + 0.08 = **$0.78** (fees paid, 24 h medians); **$4.85** at 3.745 gwei | 0.22 + 0.42 + 0.043 + 0.08 = **$0.76**; **$4.54** at 3.745 gwei |
| Base     | 0.0040 + 0.0142 + 0.0245 + 0.0040 + 0.0138 = **$0.061**                                           | 0.0156 + 0.0245 + 0.0040 + 0.0138 = $0.058                      |
| Arbitrum | 0.0020 + 0.0058 + 0.0110 + 0.0020 + 0.0062 = **$0.027**                                           | 0.0065 + 0.0110 + 0.0020 + 0.0062 = $0.026                      |

A signed permit replaces the approve transaction where the token supports it (B.3). Withdrawing the collateral at the
end adds one more transaction ($0.14 Ethereum median, $0.017 Base, $0.0065 Arbitrum). Borrow gas grows with the number
of collateral and debt assets a wallet holds (range above). Whether Arbitrum's `gasUsed` already includes its L1 data
component: not checked today.

### A.5 Minimum amounts and the checks in the contracts

`src/contracts/protocol/libraries/logic/ValidationLogic.sol`
(https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/ValidationLogic.sol,
`main`, fetched today):

- **No minimum supply or borrow amount.** The only amount check is non-zero: `require(scaledAmount != 0,
Errors.InvalidAmount());` in `validateSupply` (line 45) and `require(params.amountScaled != 0,
Errors.InvalidAmount());` in `validateBorrow` (line 108). There is no minimum constant in the file. Aave's FAQ says
  there is no minimum amount to supply (https://aave.com/faq, "Are there limitations to supply?"). A minimum borrow:
  **Not stated** on the pages read.
- Supply (`validateSupply`, lines 39 to 64): `require(isActive, Errors.ReserveInactive());`,
  `require(!isPaused, Errors.ReservePaused());`, `require(!isFrozen, Errors.ReserveFrozen());`, and the cap check
  ending in `Errors.SupplyCapExceeded()` (cap 0 means no cap).
- Borrow (`validateBorrow`, lines 103 to 157): active, not paused, not frozen (lines 118 to 120); in E-Mode the asset
  must be in the category's borrowable bitmap (`Errors.NotBorrowableInEMode()`), otherwise
  `require(vars.borrowingEnabled, Errors.BorrowingNotEnabled());` (line 130); enough liquidity
  (`IERC20(aTokenAddress).totalSupply() >= vars.amount`); `require(params.interestRateMode ==
DataTypes.InterestRateMode.VARIABLE, Errors.InvalidInterestRateModeSelected());`; and
  `require(vars.totalDebt <= vars.borrowCap * vars.assetUnit, Errors.BorrowCapExceeded());` (line 154).
- Health factor and LTV after a borrow (`validateHFAndLtv`, lines 346 to 385): `require(currentLtv != 0,
Errors.LtvValidationFailed());`, `require(healthFactor >= HEALTH_FACTOR_LIQUIDATION_THRESHOLD,
Errors.HealthFactorLowerThanLiquidationThreshold());` with the constant `1e18` (line 32), and
  `require(userCollateralInBaseCurrency >= userDebtInBaseCurrency.percentDivCeil(currentLtv),
Errors.CollateralCannotCoverNewBorrow());`. The NatSpec above it calls the LTV check a measure against accidental
  borrowing close to liquidation.
- Repay (`validateRepay`, lines 167 to 190): amount non-zero, variable mode only,
  `require(amountSent != type(uint256).max || user == onBehalfOf, Errors.NoExplicitAmountToRepayOnBehalf());`, active,
  not paused, `require(debtScaled != 0, Errors.NoDebtOfSelectedType());`. Frozen is not checked, so repaying a frozen
  reserve works.
- **Isolation mode and siloed borrowing: no checks in this file.** Aave's docs say V3.7 removed Isolation Mode
  (debt ceilings, borrowable-in-isolation flag) and Siloed Borrowing, and that isolated E-Mode categories replace them
  (https://aave.com/docs/aave-v3/overview). The changelog dates V3.7 part 2 (Ethereum Core, Arbitrum, Base and others)
  29 May 2026 (https://aave.com/docs/resources/changelog). `getUserReserveLtv` (lines 524 onward) returns the E-Mode
  LTV, or 0 for an asset in the category's LTV-zero bitmap or outside an isolated category.
- The docs page says `POOL_REVISION()` is 10 on V3.6 and 11 on V3.7; on-chain it is **12** on all three markets. What
  revision 12 changed, and whether `main` equals the deployed code: **Unconfirmed**.
- Small positions and liquidation size (not a minimum, but relevant to small loans): up to 100% of the debt can be
  liquidated when the health factor is 0.95 or below, or when collateral or debt is under $2,000; otherwise up to 50%;
  a partial liquidation must leave at least $1,000 of both (https://aave.com/help/borrowing/liquidations).

---

## B. The steps in the Aave app (app.aave.com)

Sources: Aave help guides, all dated 9 Aug 2024 on the page (URLs below); the FAQ (https://aave.com/faq); interface
source at the commit above (path prefix `src/`); and the live app opened today without a wallet.

**Browser check.** https://app.aave.com opens on the markets list with no wallet and no sign-in. It showed the market
header "Core" / "V3", "Supply and borrow the widest range of assets in Aave's deepest market.", and per asset "Total
supplied", "Supply APY", "Total borrowed", "Borrow APY, variable", "View details". `/dashboard/` showed "Net worth",
"Net APY", "No Wallet Connected", "Connect your wallet to see your supplies, borrowings, and open positions." and a
"Connect Wallet" button. A borrow modal cannot be opened without a wallet; **the modal labels below come from source,
not from a live modal**. Nothing was connected, accepted or submitted.

### B.1 Connect wallet

- Help: press "Connect Wallet" and pick the wallet provider (https://aave.com/help/borrowing/borrow-tokens, Step 1).
- Source: button "Connect Wallet" (short form "Connect"), `components/WalletConnection/ConnectWalletButton.tsx` lines
  129 to 131. Without a wallet the action area says "Read-only mode. Connect to a wallet to perform transactions."
  (`components/transactions/TxActionsWrapper.tsx` line 214).

### B.2 Choose market

- Source: the market menu is titled "Select market", with a search box "Search markets..." and groups "Favourites",
  "Ethereum", "L1 Networks", "L2 Networks", "Legacy" (`components/MarketSwitcher.tsx` lines 642 to 773). Core's
  description is the sentence quoted in the browser check (line 212).
- Help lists the Aave Labs interface and the networks (Ethereum Core, Prime, EtherFi, Arbitrum, Base and others) at
  https://aave.com/help/aave-101/accessing-aave. The help guides do not describe the market menu: **Not stated**.

### B.3 Supply

- Help (https://aave.com/help/supplying/supply-tokens): Dashboard → table "Assets To Supply" → select the token →
  approve → enter the amount and confirm. Approval can be a transaction (costs a network fee) or a signature (no fee).
- FAQ (https://aave.com/faq, "Why do I need to approve tokens?"): two methods, "Transaction" and "Signature"; signing
  is free and instant but only for EIP-2612 tokens and private-key wallets.
- Source labels, in order: list title "Assets to supply" (`modules/dashboard/lists/SupplyAssetsList/SupplyAssetsList.tsx`
  line 280), checkbox "Show assets with 0 balance" (line 360); row labels "Supply balance", "Supply APY", "Can be
  collateral", button "Details" (`SupplyAssetsListItem.tsx`). Modal (`components/transactions/Supply/SupplyModalContent.tsx`):
  amount field with "Wallet balance" (line 603), "Supply APY" (line 626), row "Collateralization" with value "Enabled",
  "Disabled" or "Unavailable" (`FlowCommons/TxModalDetails.tsx` lines 217 to 252), row "Health factor" (the component renders nothing when current and future values are both -1, that is, no debt).
- Approval button: "Approve {symbol} to continue", then "Approving {symbol}...", then "Approve Confirmed"
  (`TxActionsWrapper.tsx` lines 124 to 152). The approval-method toggle offers "Signed message" and "Transaction"
  (`store/walletSlice.ts` lines 5 to 8, enum `ApprovalMethod`). With a signed message the supply is sent as
  `supplyWithPermit` (`Supply/SupplyActions.tsx` lines 126, 207 to 242). Tooltip text: permission is given "by signing
  the permission message (gas free), or by submitting an approval transaction (requires gas)"
  (`infoTooltips/ApprovalTooltip.tsx`).
- Main button: "Supply {symbol}", while pending "Supplying {symbol}" (`SupplyActions.tsx` lines 307 to 308); with an
  empty field "Enter amount"; on the wrong chain "Wrong Network". Success screen: "Supplied Successfully".
- **ETH needs no approval**: the protocol only holds ERC-20s, and native ETH goes through the `WrappedTokenGateway`,
  whose `depositETH` is payable and takes the amount as `msg.value`
  (https://aave.com/docs/aave-v3/smart-contracts/wrapped-token-gateway). On-chain today: 302 direct `depositETH`
  transactions on Ethereum in 24 h (A.4). The interface has a native-asset branch (`SupplyActions.tsx` line 176); the
  exact line that skips the approval for ETH was not read: **Unconfirmed in source**, and the supply help guide does
  not state it.
- USDT on Ethereum can need an approval reset first: "USDT on Ethereum requires approval reset before a new approval.
  This will require an additional transaction." (`Repay/RepayModalContent.tsx` line 286; the same reset wording drives
  "Reset {symbol} to continue" in `TxActionsWrapper.tsx`).

### B.4 "Use as collateral"

- On-chain default: on the **first supply** of an asset the Pool enables it as collateral automatically if the asset
  can be collateral for that user, meaning its LTV (base, or in the user's E-Mode) is not 0
  (`SupplyLogic.executeSupply`, lines 72 to 83, calling `ValidationLogic.validateUseAsCollateral`;
  https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/SupplyLogic.sol). So WETH
  supplied today is collateral from the start; USDC supplied today (LTV 0) is not.
- Help (https://aave.com/help/supplying/toggle-collateral-status): Dashboard → "Your Supplies" → toggle the collateral
  switch → confirm the transaction in the wallet. FAQ: the opt-out is the "use as collateral" switch in the supply
  section of the dashboard.
- Source: list "Your supplies" with columns "Balance", "APY", "Collateral" and row buttons "Swap", "Supply", "Withdraw"
  (`modules/dashboard/lists/SuppliedPositionsList/*.tsx`). Tooltip: "Allows you to decide whether to use a supplied
  asset as collateral. An asset used as collateral will affect your borrowing power and health factor."
  (`infoTooltips/CollateralSwitchTooltip.tsx`).

### B.5 Borrow

- Help (https://aave.com/help/borrowing/borrow-tokens): Dashboard → table "Assets to Borrow" (available amount,
  rates, health factor) → select the token → review LTV, liquidation threshold and current health factor → enter the
  amount and confirm in the wallet → tokens arrive in the wallet and interest starts accruing immediately → monitor
  the health factor. Borrowing native ETH first needs an approval of the WrappedTokenGateway (a credit delegation), so
  it borrows and unwraps in one transaction.
- Source: list "Assets to borrow", columns "Asset", "Available", "APY, variable"; buttons "Borrow" and "Details"
  (`modules/dashboard/lists/BorrowAssetsList/*.tsx`). With no collateral the list says "To borrow you need to supply
  any asset to be used as collateral." (line 272). Near liquidation it warns "Be careful - You are very close to
  liquidation. Consider depositing more collateral or paying down some of your borrowed positions" (line 245).
- Modal (`components/transactions/Borrow/BorrowModalContent.tsx`): amount field with "Available to borrow" (line 170);
  for WETH a switch "Unwrap WETH (to borrow ETH)" (label template `Unwrap ${symbol} (to borrow ${baseAssetSymbol})`); row "Health factor" showing the current value, an arrow
  and the value after the borrow, with "Liquidation at <1.0" under it (`FlowCommons/TxModalDetails.tsx` lines 322 to
  352); rewards line if any.
- **Risk checkbox at health factor below 1.5**: `displayRiskCheckbox = newHealthFactor.toNumber() < 1.5 && ...`
  (lines 95 to 96). It shows "Borrowing this amount will reduce your health factor and increase risk of liquidation."
  and the checkbox "I acknowledge the risks involved." (`Borrow/BorrowAmountWarning.tsx` lines 20 to 47); the button
  stays blocked until it is ticked (line 231).
- Button "Borrow {symbol}", pending "Borrowing {symbol}" (`Borrow/BorrowActions.tsx` lines 214 to 215). Success:
  "Borrowed Successfully". Blocking messages: "Borrowing is currently unavailable for {symbol}." and "There are not
  enough funds in the {symbol} reserve to borrow" (lines 113 to 121).
- "Max" is not the full limit: `getMaxAmountAvailableToBorrow` multiplies by 0.99 when the user borrows the maximum
  (`utils/getMaxAmountAvailableToBorrow.ts`, `shouldAddMargin`, `multipliedBy('0.99')`).
- Health factor colours in the app: green at 3 or above, red below 1.1, warning colour in between
  (`components/HealthFactorNumber.tsx` lines 19 to 24).

### B.6 Repay

- Help (https://aave.com/help/borrowing/repay-tokens): Dashboard → "Your Borrowings" → choose the token → approve if
  it is an ERC-20 (transaction or signature) → enter the amount and confirm. Repaying ETH goes through the
  WrappedTokenGateway. Repayment can be full or partial; full repayment releases the collateral.
- FAQ: click "Repay"; you repay in the asset you borrowed (1 GHO borrowed is 1 GHO plus accrued interest); the
  interface also has repay with collateral, built on flash loans and DEX integrations.
- Source: list "Your borrows" with "Balance", "APY" and "Borrow power used" at the top, row labels "Debt", "APY",
  buttons "Swap", "Borrow", "Repay" (`modules/dashboard/lists/BorrowedPositionsList/*.tsx`). Modal: selector "Repay
  with" → "Wallet balance" | "Collateral" (`Repay/RepayTypeSelector.tsx` lines 28 to 53; shown only where the market
  has the `collateralRepay` feature, line 24); amount field "Wallet balance"; row "Remaining debt"; button "Repay
  {symbol}" / "Repaying {symbol}" (`Repay/RepayActions.tsx`); success "Repaid Successfully".
- **Max repay leaves no dust on V3**: when Max is selected and the wallet covers the debt, the interface sends `-1`
  (`type(uint256).max`), comment in source: "-1 can always be used for v3" (`Repay/RepayModalContent.tsx` lines 104 to
  133). The Pool docs say to use `type(uint256).max` to repay the whole debt, only for your own debt
  (https://aave.com/docs/aave-v3/smart-contracts/pool, `repay`). For native ETH the interface cannot send -1 and uses
  a "safe amount to repay all" instead (lines 118 to 120; its formula not read).
- If the wallet holds less than the debt: "You don’t have enough funds in your wallet to repay the full amount. If you
  proceed to repay with your current amount of funds, you will still have a small borrowing position in your
  dashboard." (line 254).
- Repay with collateral, contract side: `ParaSwapRepayAdapter` uses a flash loan and a swap to repay debt with supplied
  collateral in one transaction; the user gives the adapter an aToken allowance
  (https://aave.com/docs/aave-v3/smart-contracts/swap-features). The Pool also has `repayWithATokens` for the same
  asset (pool docs; 9 such transactions in A.4).

### B.7 Withdraw

- Help (https://aave.com/help/supplying/withdraw-tokens): Dashboard → "Your Supplies" → choose the token → enter the
  amount and confirm. Needs unborrowed liquidity in the pool. No approval for the same token; ETH is unwrapped by the
  WrappedTokenGateway in one transaction. Collateral backing a loan may need a repayment first.
- Source (`Withdraw/WithdrawModalContent.tsx`): "Supply balance" / "Available", "Remaining supply", switch "Unwrap
  WETH (to withdraw ETH)", success "Withdrawn Successfully". Risk checkbox when the health factor after the withdrawal
  is from 1 to below 1.5 and the asset is collateral (lines 92 to 95): "Withdrawing this amount will reduce your health
  factor and increase risk of liquidation." / "I acknowledge the risks involved."
- Contract: `withdraw` with `type(uint256).max` withdraws the entire balance (pool docs).

### B.8 Loan term, schedule, credit check, rate type

- **No term**: "There is no fixed time period to pay back the borrow position." As long as the position stays
  collateralised it can run indefinitely, while accrued interest lowers the health factor over time
  (https://aave.com/faq, "When do I need to pay back the borrow position?"). Docs: borrowers can repay at any time
  (https://aave.com/docs/aave-v3/overview).
- **Repayment schedule**: none is described; full or partial repayment at any time (repay help guide). The word
  "schedule": **Not stated**.
- **Credit check**: Aave 101 contrasts DeFi with traditional finance "which relies on credit scores"; Aave uses
  over-collateralisation instead (https://aave.com/docs/aave-101). The FAQ calls the protocol "completely
  permissionless, meaning anyone can access it".
- **Variable rate only**: `borrow`'s `interestRateMode` "Should always be passed a value of `2` (variable rate mode)"
  and for repay "Only available option is `2`" (https://aave.com/docs/aave-v3/smart-contracts/pool). The changelog
  entry for Aave V3.2 (2024-10-08) records "the removal of legacy stable rate logic"
  (https://aave.com/docs/resources/changelog). Code: `InvalidInterestRateModeSelected` unless VARIABLE (A.5). On-chain:
  stable debt 0 and `stableBorrowRateEnabled` false on every reserve read.

### B.9 Dashboard terms

- **Net worth**, **Net APY**, **Health factor** (with a "Risk details" button), **Available rewards** ("Claim"):
  `modules/dashboard/DashboardTopPanel.tsx` lines 183 to 257, `HealthFactorNumber.tsx` line 50.
- **Net APY**: "Net APY is the combined effect of all supply and borrow positions on net worth, Merkl incentives are
  not included. It is possible to have a negative net APY if debt APY is higher than supply APY."
  (`infoTooltips/NetAPYTooltip.tsx`).
- **Borrow power used**: "The % of your total borrowing power used. This is based on the amount of your collateral
  supplied and the total amount that you can borrow." (`infoTooltips/BorrowPowerTooltip.tsx`).
- **Available to borrow** / "Available": "This is the total amount available for you to borrow. You can borrow based on
  your collateral and until the borrow cap is reached." (`infoTooltips/AvailableTooltip.tsx` line 18).
- **Collateral** (top of "Your supplies"): "The total amount of your assets denominated in USD that can be used as
  collateral for borrowing assets." (`infoTooltips/CollateralTooltip.tsx`).
- "Risk details" modal: title "Liquidation risk parameters"; "If the health factor goes below 1, the liquidation of
  your collateral might be triggered."; "Current LTV" with "If your loan to value goes above the liquidation threshold
  your collateral supplied may be liquidated." (`modules/dashboard/LiquidationRiskParametresModal/*.tsx`).

---

## C. "Aave loan without collateral"

- **Flash loans.** They let a contract borrow without collateral provided the amount and a fee are returned before the
  end of the same transaction, otherwise the transaction reverts; the page notes they need a good understanding of the
  EVM and smart contracts (https://aave.com/docs/aave-v3/guides/flash-loans). The FAQ calls them "a feature designed for
  developers" and says you must build a contract to request one (https://aave.com/faq, "What is a Flash Loan?"). Fee:
  0.05% at deployment, changeable by governance (docs page); on-chain `FLASHLOAN_PREMIUM_TOTAL()` on Ethereum Core = 5
  (bps) at block 26478577. The FAQ's supply answer says suppliers get flash loan fees of 0.09% of volume while its
  flash loan answer says 0.05% in V3: the FAQ contradicts itself; the docs and chain say 0.05%. Uses named by the docs:
  arbitrage, liquidations, Aave's own liquidity switch; the FAQ adds that interfaces use them in the background for
  repay with collateral and collateral swap.
- **Credit delegation.** A supplier (delegator) keeps collateral in Aave and approves another address (delegatee) to
  borrow against it with `approveDelegation` on the variable debt token; the terms between them are agreed off-chain or
  in a contract; the delegatee gets "uncollateralized liquidity" but the delegator's collateral backs the debt, and a
  borrow that would take the delegator's health factor below 1 reverts
  (https://aave.com/docs/aave-v3/guides/credit-delegation). So the loan is uncollateralised only from the borrower's
  side.
- **An undercollateralised consumer loan from Aave itself: Not stated** on any page read (help guides, FAQ, Aave 101,
  V3 overview; none contains "undercollateral", "unsecured" or "credit check"). The V3 overview says positions are
  always over-collateralised (https://aave.com/docs/aave-v3/overview).

---

## D. Worked example: 1 WETH on Ethereum Core, borrowing USDC

Inputs, all at Ethereum block 26478577 (2026-11-23 14:57:47): WETH price $1,781.15, LTV 81%, liquidation threshold
84%, liquidation bonus 5%; USDC price $0.99994736, variable borrow APR 3.7322% (APY 3.80% when compounded). USDC is
borrowable today (A.1). Health factor formula from https://aave.com/help/borrowing/liquidations: collateral value ×
liquidation threshold ÷ borrow value.

- Collateral value: 1 × 1,781.15 = **$1,781.15**.
- Maximum borrow: 1,781.15 × 0.81 = $1,442.73 → 1,442.73 ÷ 0.99994736 = **1,442.81 USDC**. (The app's Max button would
  offer 99% of that, about 1,428.38 USDC, B.5.)
- Liquidation line: 1,781.15 × 0.84 = $1,496.17 of debt.

| Borrow             | Debt                      | Health factor                | ETH price at which HF = 1               | Interest for one year at today's rate                        |
| ------------------ | ------------------------- | ---------------------------- | --------------------------------------- | ------------------------------------------------------------ |
| 50% of the maximum | 721.40 USDC ($721.37)     | 1,496.17 ÷ 721.37 = **2.07** | 721.37 ÷ 0.84 = **$858.77** (−51.8%)    | 721.40 × 3.7322% = **26.92 USDC** (27.43 with compounding)   |
| The maximum        | 1,442.81 USDC ($1,442.73) | 0.84 ÷ 0.81 = **1.037**      | 1,442.73 ÷ 0.84 = **$1,717.54** (−3.6%) | 1,442.81 × 3.7322% = **53.85 USDC** (54.87 with compounding) |

Caveats to print with it: the rate is variable and changes with utilisation; interest adds to the debt, so the
liquidation price creeps up over time; the liquidation price assumes USDC stays at its current oracle price. At the
maximum, a liquidation of the whole debt (allowed here because collateral is under $2,000, A.5) would take $1,442.73 ×
1.05 = $1,514.87 of WETH, a penalty of about $72.

Same arithmetic for 1 WBTC ($63,190.26, LTV 81%, LT 85%): maximum 51,186.80 USDC; health factor at the maximum 0.85 ÷
0.81 = 1.049; liquidation at $60,216.60 at the maximum and $30,108.30 at 50%.

"Aave loan calculator": Aave's help page links a third-party simulator (https://defisim.xyz) "at your own risk"
(https://aave.com/help/borrowing/liquidations). An official Aave calculator: **Not stated**.

---

## E. Borrowing on Aave V4 through Aave Pro

1. V4 uses a Hub and Spoke model: a Liquidity Hub holds liquidity and accounting; Spokes are the modules users
   interact with, each with its own risk parameters (https://aave.com/docs/aave-v4).
2. Borrowing happens at Spoke level, and a user can only borrow against collateral supplied to that same Spoke
   (https://aave.com/docs/aave-v4/positions/borrow).
3. Positions are per Spoke, not per market as in V3; each position has its own health factor
   (https://aave.com/docs/aave-v4/positions). The Aave Pro page says "Each market maintains its own health factor"
   (https://aave.com/pro).
4. Health factor must stay above 1; new borrows and collateral withdrawals that would take it below 1 are blocked
   (https://aave.com/docs/aave-v4/positions).
5. User Risk Premium: an extra interest charge on top of the asset's base borrow rate that depends on the quality of
   the user's collateral; the docs example is a 50% premium on a 5% base rate. It is recalculated when the position
   changes (https://aave.com/docs/aave-v4 and https://aave.com/docs/aave-v4/positions/conditions). Aave Pro's wording:
   "Your borrow rate adapts to your collateral quality" (https://aave.com/pro).
6. V4 docs speak of one Collateral Factor per reserve (the pages read do not mention a separate LTV), and a position
   snapshots its risk parameters ("Dynamic Risk Configuration") when it first borrows; borrowing, withdrawing collateral or toggling
   collateral refreshes the snapshot (https://aave.com/docs/aave-v4/positions/conditions).
7. Liquidations: no fixed close factor; liquidators repay only enough to bring the position back to a Target Health
   Factor set per Spoke, and the bonus grows as the health factor falls (https://aave.com/docs/aave-v4).
8. Aave Pro markets: "eleven markets, grouped under three Hubs" on the page, with examples Main (general purpose),
   Bluechip (collateral is not lent out), Ethena Correlated (https://aave.com/pro). Changelog: V4 launched on Ethereum
   on 2026-03-30, Avalanche 2026-07-15, Arc 2026-09-16, Base 2026-10-07 (https://aave.com/docs/resources/changelog).
9. Today's catch for a V4 borrower: the keep-list stablecoins (USDT, USDC, USDT0) have a collateral factor of 0 on V4
   too (governance thread 25954, posts 18 and 25). Not re-read on-chain for V4 today: **Unconfirmed** as of 23 Nov.

The click-by-click flow on pro.aave.com (button names): **Unconfirmed**; the user guide's Markdown URL
(https://aave.com/blog/aave-pro-user-guide.md) returned 404 and the app was not driven.

---

## F. Costs besides interest and gas

- **No fee line on supply, borrow or repay in the docs read.** The Pool docs' borrow example: borrowing 100 USDC
  delivers 100 USDC to the wallet and mints 100 variable debt tokens (https://aave.com/docs/aave-v3/smart-contracts/pool).
  The FAQ's cost answer names only network gas fees (https://aave.com/faq, "What is the cost of interacting with
  Aave?"). The words "origination fee": **Not stated** on any page read. `ValidationLogic.sol` has no fee in its
  supply, borrow or repay checks; `BorrowLogic.sol` was not read.
- **Reserve factor comes out of the interest, not on top**: it is "the percentage of borrow interest accumulated to
  the treasury" (https://aave.com/faq, "What is the Aave Treasury?"), and supplier yield is borrower interest net of
  the reserve factor (https://aave.com/docs/aave-v3/overview). On-chain today: USDC 10%, USDT 10%, WETH 15%, GHO 100%
  (A.1); the app shows "Reserve factor 10.00%" for USDC.
- **Swap fees** (repay with collateral, collateral swap, withdraw and swap): for swaps routed through CoW Protocol,
  15 bps between correlated assets (the docs' example is ETH/wstETH) and 25 bps for other pairs; debt swap 0 bps
  (https://aave.com/docs/aave-v3/smart-contracts/swap-features; same figures in the FAQ and in interface constants
  `DEFAULT_PARTNER_FEE_SAME_GROUP_BPS = 15`, `DEFAULT_PARTNER_FEE_CROSS_GROUP_BPS = 25`,
  `components/transactions/Swap/constants/cow.constants.ts` lines 151 to 152). The same file has
  `FLASH_LOAN_FEE_BPS = 5`, waived for whitelisted adapters (`Swap/hooks/useFlashLoanFeeBps.ts`). Plus price impact and
  slippage of the swap itself. Whether a given market routes through CoW or ParaSwap, and ParaSwap's fee: **Not
  stated** / not read.
- V4 through the Aave Labs API: partner fee 0.15% correlated, 0.25% other, 0% for Swap Borrow Asset; plus provider and
  flash loan fees (https://aave.com/docs/aave-v4/tools/swaps, "Fees").
- **Liquidation**: the liquidator repays debt and takes collateral worth the repaid amount plus the bonus
  (https://aave.com/help/borrowing/liquidations). Bonus today by collateral: WETH 5% on all three markets; WBTC 5%
  Ethereum, 7% Arbitrum; cbBTC 7.5% Ethereum, 6% Base; wstETH 6% Ethereum and Base, 7.2% Arbitrum (A.1). The app calls
  it "Liq. Penalty". `getLiquidationProtocolFee(WETH)` on Ethereum returns 2000 (unit and effect not read today).

---

## G. What Aave's pages tell a first borrower about risk

- A health factor above 1 means the collateral is sufficient; below 1 the position can be liquidated
  (https://aave.com/help/supplying/toggle-collateral-status, https://aave.com/help/borrowing/liquidations).
- "There is no universally 'safe' health factor"; it depends on the volatility and correlation of the assets, and lower
  values may be acceptable for correlated assets (https://aave.com/help/borrowing/liquidations).
- The FAQ's example figure: keeping the health factor over 2 gives more margin (https://aave.com/faq, "How can I avoid
  getting liquidated?"). It also says that, by default, repayments increase the health factor more than supplies do.
- Monitor regularly: the borrow guide's step 5 is to regularly monitor the health factor from the Dashboard and to
  supply more or repay part if it drops (https://aave.com/help/borrowing/borrow-tokens). The V4 borrow page has a
  warning box: borrowing lowers the health factor, watch it in volatile markets
  (https://aave.com/docs/aave-v4/positions/borrow).
- Interest alone lowers the health factor over time (https://aave.com/faq, "When do I need to pay back...").
- Stablecoin prices move too: the FAQ's example is USDC at $0.95 affecting the health factor.
- Parameters can change by governance; the collateral guide tells users to keep an eye on governance proposals
  (https://aave.com/help/supplying/toggle-collateral-status). Today's LTV 0 on stablecoins is a live example.
- Liquidation price is not one number when a position has several assets (https://aave.com/faq, "What is my
  liquidation price?").
- Third-party tools the help page links, "Use at your own risk": DeFi Simulator and DeFi Saver
  (https://aave.com/help/borrowing/liquidations).
- **Notifications or alerts from Aave: Not stated.** The strings "notif", "alert" and "email" do not occur in the FAQ,
  the six help guides, Aave 101 or the V3 overview fetched today. The interface source was not searched for a
  notification feature: **Unconfirmed** for the app itself.
- App thresholds worth quoting: risk checkbox below 1.5; health factor shown red below 1.1 and green from 3 (B.5).

---

## Gaps

1. No live borrow, supply or repay modal was seen: the app needs a connected wallet for those. Modal labels are from
   the interface source at today's `main` commit; whether app.aave.com serves exactly that commit is **Unconfirmed**.
2. The exact source line showing that native ETH skips the approval step was not read (docs and on-chain `depositETH`
   transactions support it).
3. `POOL_REVISION` 12 is not documented on the docs page read (it names 10 and 11). Whether aave-v3-origin `main`
   equals the deployed code is **Unconfirmed**.
4. Why LINK, AAVE, ARB, DAI, LDO, PYUSD, USDS, EURC and others are at LTV 0, and which reserves were frozen before
   29 Oct 2026: **Unconfirmed**. Only the stablecoin keep-list is explained by thread 25954.
5. No service-provider update on restoring stablecoin LTV since 2 Nov 2026; no date given. Other governance channels
   (Snapshot, on-chain proposals) were not checked.
6. Thread 26191 (Core repositioning): only its title, post count and last-post date were re-read today.
7. Aave Pro click path and labels: not read (user guide `.md` returned 404; pro.aave.com not opened). V4 collateral
   factors were not read on-chain today.
8. Gas: Arbitrum sample is partial (first 240 of 1,230 transactions in about 3 hours, different RPC); Base sample
   covers only about 67 minutes; Ethereum 24 hours. Fee medians mix transactions sent at different gas prices. Arbitrum L1
   data component not separated. USD conversion uses one ETH price ($1,781.15).
9. A minimum borrow amount: no Aave page read states one way or the other; the contract has only the non-zero check.
10. "No origination fee" is my reading of the docs' borrow example and of the validation code; no Aave page read says
    it in those words. `BorrowLogic.sol` was not read.
11. The interface's "safe amount to repay all" formula (used for ETH) and the unit of `getLiquidationProtocolFee` were
    not read.
12. The help guides are dated 9 Aug 2024 and call the list "Your Borrowings"; the current source says "Your borrows".
    The help centre still links isolation mode and E-Mode articles whose Markdown URLs returned 404 (not read).
13. FAQ inconsistency to avoid quoting: flash loan fee to suppliers "0.09%" in one answer, "0.05% in Aave V3" in
    another.
