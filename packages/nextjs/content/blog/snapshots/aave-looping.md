# Data snapshot: aave-looping

Every on-chain figure, rate, date and tool fact in `content/blog/aave-looping.mdx`, read or opened on 2026-11-15. All
times are UTC. Scripts and raw outputs were kept outside the repo. Individuals are deliberately not named. The research
notes, with the source after each fact, follow.

Compiled 2026-11-15, 08:47 to 09:40 UTC. Every figure below was read or opened in that window. Times are UTC.

How to read this note:

- **On-chain reads** name the chain, block and block time. Ethereum, Base and Arbitrum reads went through
  `ethereum-rpc.publicnode.com`, `base-rpc.publicnode.com` and `arbitrum-one-rpc.publicnode.com` (JSON-RPC `eth_call`
  pinned to the block, or `cast call --block`). Historical reads (2022, 2025) went through the archive endpoint
  `eth.drpc.org`.
- **Web facts** carry the URL opened today right after the fact.
- **Wording.** Prose from docs, forum posts and news is paraphrased, with the post number, heading or line number so the
  exact words can be pulled from the source. Contract constants, function names, on-chain strings and API field values
  are reproduced as they are. One short verbatim quote is used (section 3.3).
- **Unconfirmed** marks anything I could not open or could not verify today. Section 10 collects them.
- Scripts and raw outputs: `.../scratchpad/audit/guides/work/` (`emode.py`, `rates.sh`, `oracles.sh`, `sample.py`,
  `eth_emode.txt`, `base_emode.txt`, `arb_emode.txt`, `rates.txt`, `oracles.txt`, `morpho_markets.json`,
  `v4_reserves.json`, `steth2022*.txt`, `weth2025.txt`, `usde_oct2025.txt`, `gov_*.json`, `web/`, `src/`).

## 0. Things that changed since our 28 Oct 2026 snapshot (read these first)

1. **Every Pendle PT listed on Aave V3 Ethereum Core has matured.** All 16 PT reserves return `isExpired() = true`
   (Ethereum block 26419304). The newest, PT-srUSDe-22OCT2026, matured 2026-10-22 00:00:00. The three PT reserves on
   Aave V4 Ethereum Spokes have matured too (section 1.5). There is no unexpired PT collateral on Aave V3 Core or V4
   Ethereum today.
2. **USDC and USDT have a base LTV of 0 on Ethereum Core today** (they were 7500 on 28 Oct). After the Binance hot wallet
   exploit of 29 Oct 2026 Aave froze 175 V3 reserves; the unfreeze kept LTV at 0, and on 2 Nov LTV was restored for the
   non-stablecoin keep-list assets only. https://governance.aave.com/t/25954 (posts 1, 18 and 25). On-chain today:
   section 2.2. The E-Mode categories for USDe and sUSDe still carry their own LTV (section 1.1).
3. **POOL_REVISION is 12** on Ethereum Core, Base and Arbitrum (it was 11 on 28 Oct). Ethereum Core has 68 reserves
   (cirBTC added at index 67).
4. **Two open governance proposals would change loop categories:** "Ethena E-Mode Consolidation on Aave V3" (13 Nov
   2026, https://governance.aave.com/t/26304) and "Repositioning Aave V3 Core Around Established & Liquid Collateral"
   (10 Nov 2026, https://governance.aave.com/t/26191), which proposes freezing rsETH, osETH, LBTC, tBTC and rETH on
   Core. Neither is executed as of the reads below. Details in section 1.6.
5. **Aave has a native one-order leverage flow, on V4 only, through the API / MCP.** The Aave Pro page config fetched
   today lists `leverageChains: []` (no chain enabled in the interface). Section 4.5.

## 1. Aave V3 E-Mode categories that loops use (on-chain, pinned)

Method (same as `snapshots/aave-e-mode.md` §2, re-run today): for each category id,
`getEModeCategoryCollateralConfig(uint8)` (ltv, liquidationThreshold, liquidationBonus in bps),
`getEModeCategoryLabel(uint8)`, `getEModeCategoryCollateralBitmap(uint8)`, `getEModeCategoryBorrowableBitmap(uint8)`,
`getEModeCategoryLtvzeroBitmap(uint8)`, `getIsEModeCategoryIsolated(uint8)`; bit i = reserve index i of
`getReservesList()`. Bonus in percent = bps − 10000.

| Market        | Pool                                         | Block     | Block time (UTC)    | POOL_REVISION | Reserves | Ids scanned | Categories |
| ------------- | -------------------------------------------- | --------- | ------------------- | ------------- | -------- | ----------- | ---------- |
| Ethereum Core | `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2` | 26419304  | 2026-11-15 08:47:59 | 12            | 68       | 1 to 75     | 1 to 48    |
| Base          | `0xA238Dd80C259a72e81d7e4664a9801593F98d1c5` | 57710620  | 2026-11-15 08:48:19 | 12            | 15       | 1 to 35     | 1 to 15    |
| Arbitrum      | `0x794a61358D6845594F94dc1DB02A252b5b4814aD` | 524413213 | 2026-11-15 08:48:24 | 12            | 20       | 1 to 30     | 1 to 10    |

All calls were pinned to the block shown (the Arbitrum pin worked this time). Pool addresses from
`config/aaveConfig.ts`.

### 1.1 Ethereum Core, block 26419304: the loop categories

| Id  | Label                       | LTV | LT  | Bonus | Raw (bps)           | Collateral set                                | Borrowable         | LTV-0 set | Isolated |
| --- | --------------------------- | --- | --- | ----- | ------------------- | --------------------------------------------- | ------------------ | --------- | -------- |
| 1   | ETH correlated              | 93% | 95% | 1%    | 9300 / 9500 / 10100 | WETH, wstETH, cbETH, rETH, weETH, osETH, ETHx | WETH               | ETHx      | false    |
| 26  | weETH/wstETH ETH Correlated | 93% | 95% | 1%    | 9300 / 9500 / 10100 | weETH                                         | WETH, wstETH       |           | false    |
| 3   | rsETH\_\_ETH_wstETH_ETHx    | 93% | 95% | 1%    | 9300 / 9500 / 10100 | rsETH                                         | WETH, wstETH, ETHx | rsETH     | false    |
| 22  | ezETH/wstETH                | 93% | 95% | 1%    | 9300 / 9500 / 10100 | ezETH                                         | wstETH             | ezETH     | false    |
| 2   | sUSDe Stablecoins           | 90% | 92% | 4%    | 9000 / 9200 / 10400 | USDe, sUSDe                                   | USDC, USDT         |           | false    |
| 11  | USDe Stablecoin             | 90% | 93% | 2%    | 9000 / 9300 / 10200 | USDe                                          | USDC, USDT         |           | false    |
| 4   | LBTC_WBTC                   | 84% | 86% | 3%    | 8400 / 8600 / 10300 | LBTC                                          | WBTC               |           | false    |
| 5   | LBTC_cbBTC                  | 84% | 86% | 3%    | 8400 / 8600 / 10300 | LBTC                                          | cbBTC              |           | false    |
| 6   | LBTC_tBTC                   | 84% | 86% | 3%    | 8400 / 8600 / 10300 | LBTC                                          | tBTC               |           | false    |
| 7   | eBTC/WBTC                   | 83% | 85% | 3%    | 8300 / 8500 / 10300 | eBTC                                          | WBTC               |           | false    |

Notes from the same block:

- Category 1: only WETH is borrowable; ETHx is in the LTV-0 set (it counts toward the liquidation threshold but cannot
  back new borrowing).
- Categories 3 and 22: the collateral (rsETH, ezETH) is in the LTV-0 set, so no new borrowing against it there.
- LBTC reserve: supply cap 2,400 LBTC, borrow cap 1, total supplied 2,411.14 LBTC (`getReserveCaps`,
  `getReserveData` at 26419304), so the LBTC supply cap is full today. LBTC is also in scope of the Core repositioning
  proposal (section 1.6).
- weETH reserve: borrow cap 1; wstETH reserve: borrow cap 15,000, supply cap 850,000.

### 1.2 Ethereum Core: PT (Pendle) categories. All PTs have matured

`expiry()` and `isExpired()` on each PT token, Ethereum block 26419304:

| PT reserve (index)       | Token                                        | expiry (UTC)        | isExpired |
| ------------------------ | -------------------------------------------- | ------------------- | --------- |
| PT-eUSDE-29MAY2025 (40)  | `0x50d2c7992b802eef16c04feadab310f31866a545` | 2025-05-29 00:00:00 | true      |
| PT-sUSDE-31JUL2025 (41)  | `0x3b3fb9c57858ef816833dc91565efcd85d96f634` | 2025-07-31 00:00:00 | true      |
| PT-USDe-31JUL2025 (43)   | `0x917459337caac939d41d7493b3999f571d20d667` | 2025-07-31 00:00:00 | true      |
| PT-eUSDE-14AUG2025 (44)  | `0x14bdc3a3ae09f5518b923b69489cbcafb238e617` | 2025-08-14 00:00:00 | true      |
| PT-sUSDE-25SEP2025 (48)  | `0x9f56094c450763769ba0ea9fe2876070c0fd5f77` | 2025-09-25 00:00:00 | true      |
| PT-USDe-25SEP2025 (49)   | `0xbc6736d346a5ebc0debc997397912cd9b8fae10a` | 2025-09-25 00:00:00 | true      |
| PT-sUSDE-27NOV2025 (53)  | `0xe6a934089bbee34f832060ce98848359883749b3` | 2025-11-27 00:00:00 | true      |
| PT-USDe-27NOV2025 (54)   | `0x62c6e813b9589c3631ba0cdb013acdb8544038b7` | 2025-11-27 00:00:00 | true      |
| PT-USDe-5FEB2026 (55)    | `0x1f84a51296691320478c98b8d77f2bbd17d34350` | 2026-02-05 00:00:00 | true      |
| PT-sUSDE-5FEB2026 (56)   | `0xe8483517077afa11a9b07f849cee2552f040d7b2` | 2026-02-05 00:00:00 | true      |
| PT-srUSDe-2APR2026 (62)  | `0x9bf45ab47747f4b4dd09b3c2c73953484b4eb375` | 2026-04-02 00:00:00 | true      |
| PT-USDe-7MAY2026 (60)    | `0xaebf0bb9f57e89260d57f31af34eb58657d96ce0` | 2026-05-07 00:00:00 | true      |
| PT-sUSDE-7MAY2026 (61)   | `0x3de0ff76e8b528c092d47b9dac775931cef80f49` | 2026-05-07 00:00:00 | true      |
| PT-USDG-28MAY2026 (65)   | `0x9db38d74a0d29380899ad354121dfb521adb0548` | 2026-05-28 00:00:00 | true      |
| PT-srUSDe-25JUN2026 (64) | `0x619d75e3b790ebc21c289f2805bb7177a7d732e2` | 2026-06-25 00:00:00 | true      |
| PT-srUSDe-22OCT2026 (66) | `0x59bc9fae5d62b19d4f8d07d758047acb9ee19d34` | 2026-10-22 00:00:00 | true      |

The PT categories still exist on-chain. The most recent ones, for the record (all at block 26419304):

| Id  | Label                              | LTV / LT / bonus      | Raw (bps)           | Collateral set                                 | Borrowable              | LTV-0 set   | Isolated |
| --- | ---------------------------------- | --------------------- | ------------------- | ---------------------------------------------- | ----------------------- | ----------- | -------- |
| 47  | PT-srUSDe Stablecoins              | 90% / 92% / 4.03%     | 9000 / 9200 / 10403 | sUSDe, PT-srUSDe-22OCT2026                     | USDC, USDT, USDe        | (none)      | **true** |
| 48  | PT-srUSDe USDe                     | 92% / 94% / 1.03%     | 9200 / 9400 / 10103 | sUSDe, PT-srUSDe-22OCT2026                     | USDe                    | (none)      | **true** |
| 44  | PT_srUSDe_25JUN2026\_\_Stablecoins | 90% / 92% / 4.10%     | 9000 / 9200 / 10410 | sUSDe, PT-srUSDe-2APR2026, PT-srUSDe-25JUN2026 | USDC, USDT, USDe        | the two PTs | false    |
| 45  | PT_srUSDe_25JUN2026\_\_USDe        | 91.6% / 93.6% / 1.30% | 9160 / 9360 / 10130 | same as 44                                     | USDe                    | the two PTs | false    |
| 46  | PT_USDG_28MAY2026\_\_Stablecoins   | 93.8% / 95.8% / 1.50% | 9380 / 9580 / 10150 | PT-USDG-28MAY2026                              | USDC, USDT, USDe, USDG  | the PT      | false    |
| 36  | PT_sUSDe_7MAY2026\_\_Stablecoins   | 90% / 92% / 4.20%     | 9000 / 9200 / 10420 | sUSDe, PT-sUSDE-5FEB2026, PT-sUSDE-7MAY2026    | USDC, USDT, USDe, USDtb | the two PTs | false    |
| 34  | PT_USDe_7MAY2026\_\_Stablecoins    | 91% / 93% / 2.70%     | 9100 / 9300 / 10270 | USDe, PT-USDe-5FEB2026, PT-USDe-7MAY2026       | USDC, USDT, USDe, USDtb | the two PTs | false    |
| 35  | PT_USDe_7MAY2026\_\_USDe           | 94% / 96% / 1.70%     | 9400 / 9600 / 10170 | same as 34                                     | USDe                    | the two PTs | false    |

State of the newest PT reserve, PT-srUSDe-22OCT2026, at block 26419304 (`PoolDataProvider`):
reserve LTV / LT / bonus 0 / 0 / 0, `usageAsCollateralEnabled` false at reserve level, not frozen, supply cap 1 and
borrow cap 1, 15,174.9 PT still supplied. Its oracle `0xBD1bc41479D0b58167584980fE57fDA913d4fB73`
(`description()` = "PT Capped srUSDe USDT/USD linear discount 22OCT2026") returns `getCurrentDiscount() = 0` and
`latestAnswer() = 99914463`, the same value as the USDT feed. PT-srUSDe-25JUN2026, PT-USDG-28MAY2026 and
PT-sUSDE-7MAY2026 are frozen (`isFrozen = true`).

Categories 47 and 48 have an empty LTV-0 set, so a matured PT-srUSDe-22OCT2026 still carries E-Mode LTV there. The
Ethena consolidation proposal (section 1.6) says the two October PTs matured on 22 October and proposes LTV-zero flags.
https://governance.aave.com/t/26304

All 48 Ethereum category rows are in `work/eth_emode.txt`. Ids 8 to 10, 12 to 14, 17 to 20, 24, 25, 27 to 32 and 37 to
39 are older PT categories with the same shape (PT and its underlying as collateral, stablecoins or USDe borrowable,
the PTs in the LTV-0 set); their parameters are unchanged from the 28 Oct snapshot table.

### 1.3 Base, block 57710620

| Id  | Label          | LTV | LT  | Bonus | Raw (bps)           | Collateral set             | Borrowable   | LTV-0 set |
| --- | -------------- | --- | --- | ----- | ------------------- | -------------------------- | ------------ | --------- |
| 1   | ETH correlated | 90% | 93% | 2%    | 9000 / 9300 / 10200 | WETH, cbETH, wstETH, weETH | WETH         |           |
| 8   | wstETH/WETH    | 93% | 95% | 1%    | 9300 / 9500 / 10100 | wstETH                     | WETH         |           |
| 7   | weETH/WETH     | 93% | 95% | 1.25% | 9300 / 9500 / 10125 | weETH                      | WETH         |           |
| 9   | cbETH/WETH     | 93% | 95% | 2%    | 9300 / 9500 / 10200 | cbETH                      | WETH         |           |
| 2   | ezETH wstETH   | 93% | 95% | 1%    | 9300 / 9500 / 10100 | ezETH                      | wstETH       | ezETH     |
| 5   | rsETH/wstETH   | 93% | 95% | 1%    | 9300 / 9500 / 10100 | wrsETH                     | WETH, wstETH | wrsETH    |
| 4   | LBTC_cbBTC     | 82% | 84% | 3%    | 8200 / 8400 / 10300 | LBTC                       | cbBTC        |           |

15 categories in total, none isolated; unchanged from 28 Oct. No USDe, sUSDe or PT reserve on Base (reserve list in
`work/base_emode.txt`).

### 1.4 Arbitrum, block 524413213

| Id  | Label                            | LTV | LT  | Bonus | Raw (bps)           | Collateral set      | Borrowable   | LTV-0 set |
| --- | -------------------------------- | --- | --- | ----- | ------------------- | ------------------- | ------------ | --------- |
| 2   | ETH correlated                   | 93% | 95% | 1%    | 9300 / 9500 / 10100 | WETH, wstETH, weETH | WETH         |           |
| 7   | wstETH/WETH ETH Correlated       | 94% | 96% | 1%    | 9400 / 9600 / 10100 | wstETH              | WETH         |           |
| 3   | ezETH/wstETH/WETH ETH Correlated | 93% | 95% | 1%    | 9300 / 9500 / 10100 | ezETH               | WETH, wstETH | ezETH     |
| 5   | rsETH/wstETH/WETH ETH Correlated | 93% | 95% | 1%    | 9300 / 9500 / 10100 | rsETH               | WETH, wstETH | rsETH     |

10 categories, none isolated. One change from 28 Oct: category 1 "Stablecoins" (9300 / 9500 / 10100, nothing
borrowable) now has all five of its collaterals (DAI, both USDC reserves, USD₮0, EURS) in the LTV-0 set; on 28 Oct only
DAI, bridged USDC and EURS were. No USDe, sUSDe or PT reserve on Arbitrum.

### 1.5 Aave V4 Ethereum Spokes that serve the same loops (API read)

`https://api.v4.aave.com/graphql`, `reserves(request: { query: { chainIds: [1] }, filter: ALL, ... })`, fetched
2026-11-15 09:16:05. Collateral factor (CF) and max liquidation bonus as the API returns them. Raw: `work/v4_reserves.json`.

| Spoke (address)                                                | Collateral: CF / max bonus                                                      | Borrowable                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------- |
| Lido `0xe1900480ac69f0B296841Cd01cC37546d92F35Cd`              | wstETH 0.955 / 0.01                                                             | WETH                                  |
| Etherfi `0xbF10BDfE177dE0336aFD7fcCF80A904E15386219`           | weETH 0.955 / 0.01                                                              | WETH                                  |
| Lombard `0x7EC68b5695e803e98a21a9A05d744F28b0a7753D`           | LBTC 0.86 / 0.03                                                                | WBTC, cbBTC                           |
| Ethena Correlated `0x58131E79531caB1d52301228d1f7b842F26B9649` | USDe 0.93 / 0.02; sUSDe 0.92 / 0.03; PT USDe 0.958 / 0.02; PT sUSDe 0.94 / 0.03 | USDe                                  |
| Ethena Ecosystem `0xba1B3D55D249692b669A164024A838309B7508AF`  | USDe 0.93 / 0.02; sUSDe 0.92 / 0.03; PT USDe 0.93 / 0.03; PT sUSDe 0.92 / 0.04  | USDC, USDt, GHO, frxUSD, USDe         |
| USDG Pendle `0x956d8e0A89cfa3744428C4641b5a53B56167a7f9`       | PT USDG 0.94 / 0.032                                                            | USDC, USDG, USDt                      |
| Main `0x94e7A5dCbE816e498b89aB752661904E2F56c485`              | WETH 0.84 / 0.0555; wstETH 0.82 / 0.0666; weETH 0.81 / 0.0777                   | (WETH borrowable; others not checked) |
| Kelp `0x3131FE68C4722e726fe6B2819ED68e514395B9a4`              | WETH reserve frozen = true                                                      |                                       |

The PT tokens behind the V4 reserves (`symbol()`, `expiry()`, `isExpired()` on Ethereum, latest block 26419444):
PT-USDe-7MAY2026 `0xAeBf0Bb9f57E89260d57f31AF34eB58657d96Ce0` (expired), PT-sUSDE-7MAY2026
`0x3de0ff76E8b528C092d47b9DaC775931cef80F49` (expired), PT-USDG-24SEP2026
`0xc1906aeCf868749a2DeE203F59b904c0cf212140` (expiry 2026-09-24, expired). So V4 Ethereum has no unexpired PT either.
None of these reserves is flagged frozen or paused by the API.

### 1.6 Open proposals that touch these categories (not executed at the blocks above)

- **Ethena E-Mode Consolidation on Aave V3** (TokenLogic, Direct-to-AIP, posted 2026-11-13, 1 post). Proposes reference
  E-Modes of 91% LTV / 93% LT for USDe against stablecoins and 90% / 92% for sUSDe against stablecoins on Core, Plasma,
  Mantle, Monad and Avalanche; retires legacy collateral through per-asset LTV-zero flags while keeping LTs; says legacy
  USDe E-Modes on Core #10, #29, #34 and Plasma #13, #21 hold about $709M of collateral and $637M of debt (snapshot of
  10 Nov 2026, Core block 26,387,055); the retirement list includes Core categories that allow USDe borrowing with LTs
  up to 96%. https://governance.aave.com/t/26304
  On-chain today Core #11 is 90% / 93% and Core #2 is 90% / 92% (section 1.1), so the USDe change (90% to 91% LTV) has
  not happened yet.
- **Repositioning Aave V3 Core Around Established & Liquid Collateral** (LlamaRisk ARFC, posted 2026-11-10, 6 posts).
  Covers rsETH, osETH, LBTC, tBTC and rETH on Core plus lower-exposure reserves; says these held $1.33B of collateral
  backing $1.03B of debt on 9 Nov 2026; the first measure is to freeze each reserve in scope (no new supply, LTV to
  zero, existing positions untouched), with later stepwise LT reductions possible. https://governance.aave.com/t/26191
  Relevance: categories 1 (osETH, rETH), 3 (rsETH) and 4 to 6 (LBTC) on Core.

## 2. Rates and yields today

### 2.1 Aave V3 Ethereum Core, block 26419304 (2026-11-15 08:47:59)

`PoolDataProvider 0x0a16f2FCC0D44FaE41cc54e079281D84A363bECD`, `getReserveData(asset)`: field 6 `liquidityRate`,
field 7 `variableBorrowRate` (ray; ÷ 1e25 = % APR, not compounded).

| Asset  | variableBorrowRate (ray)   | Variable borrow APR | liquidityRate (ray)        | Supply APR    | Total supplied  | Total variable debt |
| ------ | -------------------------- | ------------------- | -------------------------- | ------------- | --------------- | ------------------- |
| WETH   | 20308094556232253458575679 | **2.031%**          | 14293772530861705336594095 | 1.429%        | 2,122,357 WETH  | 1,757,426 WETH      |
| USDC   | 54889640675687324915729428 | **5.489%**          | 46729768946819914689405097 | 4.673%        | 2,787.98M USDC  | 2,637.24M USDC      |
| USDT   | 42722295217429202667037804 | **4.272%**          | 34313656750639765478033130 | 3.431%        | 2,668.41M USDT  | 2,381.35M USDT      |
| wstETH | 148545016630059827484660   | 0.0149%             | 1147412332786919987501     | **0.000115%** | 843,813 wstETH  | 10,027.5 wstETH     |
| weETH  | 10008267588885534194999233 | 1.001%              | 195039998720259373713      | 0.00002%      | 1,364,838 weETH | 48.36 weETH         |
| USDe   | 70068277603825139780747251 | 7.007%              | 1291705381013273027569563  | 0.129%        | 573.50M USDe    | 14.10M USDe         |
| sUSDe  | 0                          | not borrowable      | 0                          | 0%            | 186.62M sUSDe   | 0                   |
| WBTC   | 3124667537234887907085625  | 0.312%              | 31230052683133140285130    | 0.003%        | 34,675.9 WBTC   | 693.1 WBTC          |
| cbBTC  | 2724763351995762504227871  | 0.272%              | 6124269443894904725742     | 0.0006%       | 21,352.0 cbBTC  | 96.0 cbBTC          |
| LBTC   | 625907709988617483211      | 0.00006%            | 2203652595505474           | ~0%           | 2,411.14 LBTC   | 0.017 LBTC          |

WETH utilisation from the same read: 1,757,426 ÷ 2,122,357 = 82.8%.

### 2.2 Reserve risk parameters and oracle prices, same block

`getReserveConfigurationData` (ltv, liquidationThreshold, liquidationBonus in bps), `AaveOracle
0x54586bE62E3c3580375aE3723C145253060Ca0C2` `getAssetPrice` (USD, 8 decimals).

| Asset  | LTV / LT / bonus (bps), outside E-Mode | Reserve factor | Frozen | Oracle price               |
| ------ | -------------------------------------- | -------------- | ------ | -------------------------- |
| WETH   | 8100 / 8400 / 10500                    | 15%            | false  | 179608654691 = $1,796.09   |
| wstETH | 7900 / 8200 / 10600                    | 35%            | false  | 224371559443 = $2,243.72   |
| weETH  | 7800 / 8100 / 10700                    | 45%            | false  | 199043359360 = $1,990.43   |
| USDC   | **0** / 7800 / 10450                   | 10%            | false  | 99976312 = $0.99976        |
| USDT   | **0** / 7800 / 10450                   | 10%            | false  | 99914463 = $0.99914        |
| USDe   | 0 / 7500 / 10850                       | 25%            | false  | 99914463 = $0.99914        |
| sUSDe  | 0 / 7500 / 10850                       | 20%            | false  | 125728138 = $1.25728       |
| LBTC   | 7000 / 7500 / 10850                    | 50%            | false  | 6519292484136 = $65,192.92 |
| WBTC   | 8100 / 8500 / 10500                    | 50%            | false  | 6481025207930 = $64,810.25 |
| cbBTC  | 8100 / 8500 / 10750                    | 50%            | false  | 6481058974248 = $64,810.59 |

USDC and USDT base LTV were 7500 in our 28 Oct snapshot; see section 0 item 2 for the reason. Whether USDe and sUSDe
had a base LTV of 0 before 29 Oct: **Unconfirmed** (not in our earlier snapshots).

### 2.3 wstETH/stETH exchange rate

`wstETH.stEthPerToken()` at Ethereum block 26419304 = 1249224653621022377 = **1.249225 stETH per wstETH**. The Aave
wstETH adapter's `getRatio()` returns the same value at that block, and wstETH price ÷ ETH price = 2,243.71559443 ÷
1,796.08654691 = 1.2492247. (28 Oct value: 1.247404.) weETH: `getRate()` = 1108205836199328132 = 1.108206 eETH per
weETH. sUSDe: `convertToAssets(1e18)` = 1258357749565497855 = 1.258358 USDe per sUSDe.

### 2.4 Lido stETH APR

- `https://eth-api.lido.fi/v1/protocol/steth/apr/last` (fetched 2026-11-15 08:52:48): `apr` **2.265**, `timeUnix`
  1794658883 = 2026-11-14 12:21:23.
- `https://eth-api.lido.fi/v1/protocol/steth/apr/sma` (same time): `smaApr` **2.3261** over the 7 daily values 2.248,
  2.264, 2.252, 2.332, 2.249, 2.673, 2.265.
- So today: WETH variable borrow APR 2.031% on Core against a stETH APR of 2.265% (7-day mean 2.326%). The spread is
  about +0.23 to +0.30 percentage points before the wstETH supply rate (about 0) and any fees.
- validatorqueue.com shows a network staking APR of 2.42% (section 8).

### 2.5 sUSDe yield (Ethena)

`https://ethena.fi/api/yields/protocol-and-staking-yield` (fetched 2026-11-15 08:55:20; `app.ethena.fi` returns the
same body). All values carry `lastUpdated: "11 Nov 26"`:

| Field                        | Value   |
| ---------------------------- | ------- |
| `stakingYield`               | 5.2514% |
| `protocolYield`              | 5.5086% |
| `avg30dSusdeYield`           | 5.1304% |
| `avg90dSusdeYield`           | 4.8844% |
| `avgSusdeYieldFromInception` | 10.200% |

Against it today: USDC variable borrow APR 5.489%, USDT 4.272% on Core. sUSDe (5.25%) borrowed against USDC is a
negative spread today; against USDT it is about +0.98 points. Whether Ethena's figure is an APY or an APR is not stated
in the API response: **Unconfirmed**.

## 3. How Aave prices each loop collateral

Sources: on-chain reads at Ethereum block 26419304 (`AaveOracle.getSourceOfAsset`, then the adapter's getters), the
adapter source in `aave-dao/aave-price-feeds` (main, fetched 2026-11-15 08:54 to 08:55), and governance posts.

### 3.1 Adapter reads, block 26419304

| Asset  | Source adapter                               | `description()`                    | Base feed (`BASE_TO_USD_AGGREGATOR`)                                      | Ratio provider                                     | `getRatio()`        | `getSnapshotRatio()` at `getSnapshotTimestamp()`        | Max yearly growth | `MINIMUM_SNAPSHOT_DELAY` | `isCapped()` | `latestAnswer()` |
| ------ | -------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------- | ------------------- | ------------------------------------------------------- | ----------------- | ------------------------ | ------------ | ---------------- |
| wstETH | `0xe1D97bF61901B075E9626c8A2340a7De385861Ef` | "Capped wstETH / stETH(ETH) / USD" | `0x5424384B256154046E9667dDFaaa5e550145215e` "ETH / USD" = 179608654691   | stETH `0xae7ab96520DE3A18E5e111B5EaAb095312D7fE84` | 1249224653621022377 | 1228282498700325540 at 1772535659 (2026-03-03 11:00:59) | 880 bps (8.8%)    | 604800 s (7 days)        | false        | 224371559443     |
| weETH  | `0x87625393534d5C102cADB66D37201dF24cc26d4C` | "Capped weETH / eETH(ETH) / USD"   | same "ETH / USD" feed                                                     | weETH `0xCd5fE23C85820F7B72D0926FC9b05b43E359b7ee` | 1108205836199328132 | 1092511275951548029 at 1776098051 (2026-04-13 16:34:11) | 875 bps (8.75%)   | 604800 s                 | false        | 199043359360     |
| sUSDe  | `0x42bc86f2f08419280a99d8fbEa4672e7c30a86ec` | "Capped sUSDe / USDT / USD"        | `0xC26D4a1c46d884cfF6dE9800B6aE7A8Cf48B4Ff8` "Capped USDT/USD" = 99914463 | sUSDe `0x9D39A5DE30e57443BfF2A8307A4256c8797A3497` | 1258357749565497855 | 1227131992751411096 at 1776098039 (2026-04-13 16:33:59) | 1117 bps (11.17%) | 1209600 s (14 days)      | false        | 125728138        |
| LBTC   | `0xf8c04B50499872A5B5137219DEc0F791f7f620D0` | "Capped LBTC / BTC / USD"          | `0xb41E773f507F7a7EA890b1afB7d2b660c30C8B0A` "BTC / USD" = 6481058974248  | `0x1De9fcfeDF3E51266c188ee422fbA1c7860DA0eF`       | 1005899268937451696 | 1000000000000000000 at 1750023287 (2025-06-15 21:34:47) | 200 bps (2%)      | 604800 s                 | false        | 6519292484136    |

| Asset | Source adapter                               | `description()`   | `ASSET_TO_USD_AGGREGATOR`                                            | `isCapped()` | `latestAnswer()` |
| ----- | -------------------------------------------- | ----------------- | -------------------------------------------------------------------- | ------------ | ---------------- |
| USDe  | `0xC26D4a1c46d884cfF6dE9800B6aE7A8Cf48B4Ff8` | "Capped USDT/USD" | `0x3E7d1eAB13ad0104d2750B8863b489D65364e32D` "USDT / USD" = 99914463 | false        | 99914463         |
| USDT  | `0x260326c220E469358846b187eE53328303Efe19C` | "Capped USDT/USD" | `0x3E7d1eAB13ad0104d2750B8863b489D65364e32D` "USDT / USD" = 99914463 | false        | 99914463         |
| WETH  | `0x5424384B256154046E9667dDFaaa5e550145215e` | "ETH / USD"       | (direct feed)                                                        |              | 179608654691     |
| WBTC  | `0xDaa4B74C6bAc4e25188e64ebc68DB5050b690cAc` | "wBTC/BTC/USD"    | not read                                                             |              | 6481025207930    |
| cbBTC | `0xb41E773f507F7a7EA890b1afB7d2b660c30C8B0A` | "BTC / USD"       | (direct feed)                                                        |              | 6481058974248    |

| PT                  | Source adapter                               | `description()`                                       | `ASSET_TO_USD_AGGREGATOR`                                      | `MATURITY()`                     | `discountRatePerYear()` | `MAX_DISCOUNT_RATE_PER_YEAR()` | `getCurrentDiscount()` | `latestAnswer()` |
| ------------------- | -------------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------- | -------------------------------- | ----------------------- | ------------------------------ | ---------------------- | ---------------- |
| PT-srUSDe-22OCT2026 | `0xBD1bc41479D0b58167584980fE57fDA913d4fB73` | "PT Capped srUSDe USDT/USD linear discount 22OCT2026" | `0x260326c220E469358846b187eE53328303Efe19C` "Capped USDT/USD" | 1792627200 (2026-10-22 00:00:00) | 3.77e16 (3.77%)         | 1.022e17 (10.22%)              | 0                      | 99914463         |
| PT-srUSDe-25JUN2026 | `0x9f336eB940730596548C342A8BF1fC530B10cc96` | "PT Capped srUSDe USDT/USD linear discount 25JUN2026" | same                                                           | 1782345600 (2026-06-25)          | 4.6061e16 (4.6061%)     | 1.66634e17 (16.6634%)          | 0                      | 99914463         |
| PT-sUSDE-7MAY2026   | `0xa0dc0249c32fa79e8B9b17c735908a60b1141B40` | "PT Capped sUSDe USDT/USD linear discount 07MAY2026"  | same                                                           | 1778112000 (2026-05-07)          | 4.02e16 (4.02%)         | 2.567e17 (25.67%)              | 0                      | 99914463         |

Note that a PT-sUSDe and PT-srUSDe are priced off the USDT feed with a time discount, not off sUSDe's exchange rate.

### 3.2 What the code says (aave-dao/aave-price-feeds, `main`)

- `src/contracts/README.md` ("PriceCapAdapterBase (LSTs)"): the adapter stores a snapshot ratio and timestamp, derives a
  maximum ratio = snapshot ratio + (max growth per second × seconds since the snapshot), and returns the capped ratio
  when the live ratio is above it. Parameters listed: `snapshotRatio`, `snapshotTimestamp`,
  `maxYearlyRatioGrowthPercent` (bps), `minimumSnapshotDelay` (the README says typically 7 to 14 days); snapshots cannot
  be older than 180 days (`MAXIMUM_SNAPSHOT_TERM`).
  https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/README.md
- `PriceCapAdapterBase.latestAnswer()` (lines 136 to 157): reads `getRatio()` and
  `BASE_TO_USD_AGGREGATOR.latestAnswer()`, replaces the ratio by `_getMaxRatio()` when the maximum is lower, and returns
  `basePrice * ratio / 10 ** RATIO_DECIMALS`.
  https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/PriceCapAdapterBase.sol
- wstETH: `WstETHPriceCapAdapter.getRatio()` returns `IStETH(RATIO_PROVIDER).getPooledEthByShares(10 ** RATIO_DECIMALS)`
  (line 37); the contract's NatSpec (lines 12 to 13) describes it as the (wstETH / USD) price from the Chainlink
  (ETH / USD) feed and the (wstETH / stETH) ratio. So wstETH = Lido's on-chain exchange rate × ETH/USD, with no stETH
  market price in it. https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/lst-adapters/WstETHPriceCapAdapter.sol
- weETH: `WeETHPriceCapAdapter.getRatio()` returns `IWeEth(RATIO_PROVIDER).getRate()` (line 37); NatSpec: (ETH / USD)
  feed and (weETH / eETH) ratio. https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/lst-adapters/WeETHPriceCapAdapter.sol
- sUSDe: `SUSDePriceCapAdapter.getRatio()` returns `IERC4626(RATIO_PROVIDER).convertToAssets(10 ** RATIO_DECIMALS)`
  (line 37); NatSpec: capped adapter for (USDe / USD) and the (sUSDe / USDe) ratio. On-chain its base feed is the
  "Capped USDT/USD" adapter (table above), so sUSDe = vault exchange rate × USDT/USD.
  https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/lst-adapters/SUSDePriceCapAdapter.sol
- Stablecoins: `PriceCapAdapterStable` returns the feed price, or the fixed cap when the feed is above it (README,
  "PriceCapAdapterStable (Stablecoins)"; example cap 1.04e8). The cap only limits the upside; a fall in the feed passes
  through. https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/PriceCapAdapterStable.sol
- PT: README "PendlePriceCapAdapter (PT Tokens)": current discount = (maturity − now) × discountRatePerYear ÷ seconds per
  year; PT price = asset price × (1 − current discount); the discount falls linearly to zero at maturity.
  `PendlePriceCapAdapter.latestAnswer()` (lines 92 to 106) computes
  `currentAssetPrice * (PERCENTAGE_FACTOR - getCurrentDiscount()) / PERCENTAGE_FACTOR`.
  https://github.com/aave-dao/aave-price-feeds/blob/main/src/contracts/PendlePriceCapAdapter.sol
  The PT price therefore does not follow the PT's market price on Pendle; the discount rate is a parameter
  (`discountRatePerYear`, bounded by `MAX_DISCOUNT_RATE_PER_YEAR`) that can be changed.
- The repository README lists the adapter families (rate-capped LSTs, fixed-cap stablecoins, Pendle PT with a
  time-decaying discount) and says the repo was previously "Aave Capo".
  https://github.com/aave-dao/aave-price-feeds/blob/main/README.md

### 3.3 USDe and sUSDe pegged to USDT: governance record

- ARFC "sUSDe and USDe Price Feed Update" (Chaos Labs with LlamaRisk, posted 2025-01-02): the proposal is, in its own
  words, "hardcoding the USDe price to match the USDT price" in Aave's feeds. Its motivation section says the previous
  sUSDe oracle used Chainlink's USDe/USD market feed, which exposed sUSDe-backed positions to USDe's secondary-market
  deviations, and that a 5% USDe deviation was modelled to put about $300M of positions at risk.
  https://governance.aave.com/t/arfc-susde-and-usde-price-feed-update/20495 (post 1)
- ARFC "Ethena USDe Risk Oracle and Automated Freeze Guardian" (LlamaRisk, posted 2025-10-24), Motivation: Aave prices
  USDe on par with the USDT feed (Chainlink USDT/USD), chosen to avoid unnecessary liquidations; the post adds that this
  makes Aave carry Ethena's solvency risk. https://governance.aave.com/t/arfc-ethena-usde-risk-oracle-and-automated-freeze-guardian/23303 (post 1)
- On-chain today (section 3.1): USDe source `description()` = "Capped USDT/USD" reading the "USDT / USD" feed
  `0x3E7d1eAB13ad0104d2750B8863b489D65364e32D`; USDe price = USDT price = 99914463.
- Consequence for a loop: a USDe or sUSDe position borrowing USDT has the same feed on both sides; one borrowing USDC is
  exposed to USDT/USD against USDC/USD (today 0.99914 against 0.99976).

## 4. Tools that build or unwind a loop in one transaction

### 4.1 DeFi Saver (https://defisaver.com, help pages fetched 2026-11-15 08:56)

- **Boost / Repay.** Boost raises leverage in one transaction: flash-loan the debt asset, swap to collateral, supply,
  borrow to repay the flash loan. Repay does the reverse with collateral. Both have automated versions triggered by a
  safety ratio or a price. https://help.defisaver.com/features/boost-and-repay
- **Leveraged Create / Close.** Create with the "Leverage" tab opens a leveraged position in one transaction (supply,
  flash loan of the full debt, swap, supply, borrow, repay flash loan). Close flash-loans the debt, repays, withdraws
  collateral, swaps and returns the rest. https://help.defisaver.com/features/leveraged-create-and-close
- **Fees** (service fee only on transactions that contain a swap): 0.01% stablecoin pairs, 0.10% correlated pairs (the
  page's example is ETH to wstETH), 0.25% uncorrelated pairs. Supply, borrow, repay and withdraw are free, and holding a
  position costs nothing. Automated adjustments add 0.05% of the transaction size. No DeFi Saver fee on PT positions on
  Aave at the moment. A leveraged wstETH/ETH position defaults to getting wstETH through Lido, so no swap fee and no
  slippage. Flash loans: free sources first, otherwise Aave's at 0.09%.
  https://help.defisaver.com/general/what-is-defi-saver/defi-saver-fees and https://help.defisaver.com/features/boost-and-repay/fees
- **Protocols and networks.** 6 chains: Ethereum, Arbitrum, Optimism, Base, Linea, Plasma. Aave v3 on all six; Morpho on
  Ethereum, Arbitrum and Base per this table; also Compound v3, Fluid, Liquity v2, Maker, CurveUSD, Sky, Compound v2,
  Spark, Euler v2, LlamaLend. https://help.defisaver.com/general/compatibility/supported-chains-and-protocols
  The table has no Aave V4 row. Aave V4 is covered on its own page: one-transaction Create and Leveraged Create, Close
  (Smart Wallet positions), Boost, Repay, collateral and debt switch, automations (Smart Wallet positions), Loan Shifter
  from V3 to V4. https://help.defisaver.com/protocols/aave-v4/what-defi-saver-features-are-not-yet-available-on-aave-v4
- **Smart wallet.** Advanced features need the position in a Safe smart wallet. Exception: Boost and Repay work for EOA
  positions on Aave, Spark, Morpho and Compound V3, through a Safe created as an operator while the position stays on
  the EOA. Create, Leveraged Create and Close are not available to EOA positions.
  https://help.defisaver.com/general/compatibility/wallet-compatibility/what-features-do-eoa-wallets-have-access-to and
  https://help.defisaver.com/features/boost-and-repay/compatibility
- **Pages that disagree (flag in the guide or avoid the detail):** the Morpho page says Morpho is on Ethereum and Base
  only (Arbitrum ❌) and that automations and Boost / Repay need a Smart Wallet
  (https://help.defisaver.com/protocols/morpho/compatibility-and-automations), while the two pages above list Morpho on
  Arbitrum and allow Boost / Repay for Morpho EOA positions.
- PT looping on Aave in one transaction and unwinding matured PTs are documented at
  https://help.defisaver.com/protocols/aave-v3/pendle-principal-tokens-pts-on-aave (the page says Aave started
  onboarding PTs in May 2025).

### 4.2 Instadapp Pro and Fluid

- **Fluid Multiply.** Fluid's own guide describes Multiply: deposit, the protocol borrows the paired asset, swaps it
  back to the collateral and redeposits until the chosen leverage is reached; example pairs sUSDe/GHO, rsETH-ETH/wstETH,
  ezETH-ETH/wstETH. https://fluid.guides.instadapp.io/user-guides/multiply-on-fluid
  This runs on **Fluid's own vaults**, not on Aave or Morpho. Fluid's vault page claims up to 95% LTV and liquidation
  penalties as low as 0.1%. https://fluid.guides.instadapp.io/vault-protocol/vaults-on-fluid
  fluid.io's navigation shows Lend, Borrow, Multiply, Lite (https://fluid.io, fetched 09:00).
  Fee for Multiply, networks: **Unconfirmed** (not stated on the pages opened).
- **Smart wallet on Fluid.** Fluid can be used with Instadapp DSAs or the Avocado wallet; the guide presents them as an
  option, connected from a normal wallet. Whether Multiply requires one: **Unconfirmed**.
  https://fluid.guides.instadapp.io/user-guides/instadapp-smart-wallets-on-fluid
- **Instadapp Pro strategies on Aave.** The Instadapp guides describe a "Leverage / Max Mining" strategy (borrow, swap,
  resupply in one transaction; example on Aave) and "Save / Unwind" (withdraw collateral, swap, pay down debt), run from
  a DSA; flash-loan strategies charge a minimum of 0.05% of the amount used, avoidable with Avocado.
  https://guides.instadapp.io/strategies/leverage-max-mining , https://guides.instadapp.io/strategies/save-unwind-mining ,
  https://guides.instadapp.io/strategies/using-strategies
  The guides are undated and list Morpho Blue and Aave pages. https://guides.instadapp.io/llms.txt
  Whether Instadapp Pro is still live and which Aave versions and networks it covers today: **Unconfirmed**
  (instadapp.io lists Instadapp Pro, Lite, Avocado and Fluid without saying). https://instadapp.io

### 4.3 Summer.fi

Multiply is not live. summer.fi today says the Summer.fi app has been deactivated and that the Lazy Summer Protocol is
in withdraw-only mode; the page does not mention Multiply or Summer Pro. https://summer.fi (fetched 08:57). Our
`defi-saver-alternatives` snapshot records that Summer Pro moved to DeFi Saver on 12 Feb 2026; DeFi Saver still has a
migration page: https://help.defisaver.com/general/compatibility/migrating-positions-from-an-eoa-to-a-smart-wallet/migrating-your-position-from-summer.fi-to-defi-saver
(listed in https://help.defisaver.com/llms.txt today; page body not re-read).

### 4.4 Contango (https://contango.xyz, https://docs.contango.xyz)

- Home page: looping with one click, built in one transaction from flash loans, spot swaps and money-market lending;
  money markets named: Compound, Aave, Morpho, Spark, Silo, Dolomite. https://contango.xyz (fetched 08:57)
- Docs: 6 chains, 13 money markets, more than 200 pairs (https://docs.contango.xyz/basics/what-is-contango). Which six
  chains: **Unconfirmed** (not named on the pages opened).
- Mechanism: flash loan, swap, lend on the money market, borrow to repay the flash loan.
  https://docs.contango.xyz/basics/how-does-it-work
- Fees: free when using the contracts directly; through the app 0.05% on correlated pairs (stable pairs, wstETH/ETH, PT
  against its underlying) and 0.25% on non-correlated pairs, on any change of position size; flash-loan fee depends on
  the source (Balancer, Morpho and Aave named as free); liquidations happen on the underlying money market.
  https://docs.contango.xyz/basics/key-features/fees
- Wallet: the FAQ says no smart account has to be created by the user; Contango handles it under the hood. A position
  is represented by an NFT that can be moved to another address. https://docs.contango.xyz/resources/faq and the fees
  page above. Consequence: the Aave or Morpho position is not held by the user's own address. Whether a Tokenping
  address lookup would find it: not tested.

### 4.5 Official Aave interfaces

- **Aave V3 (app.aave.com).** Aave's docs list the swap features of the Aave Labs interface: Swap Tokens, Repay With
  Collateral (`ParaSwapRepayAdapter`, flash loan plus swap), Collateral Swap (`ParaSwapLiquiditySwapAdapter`), Debt Swap
  (`ParaSwapDebtSwapAdapterV3`, and a GHO variant using flash mint), Withdraw & Swap. No leverage, loop or multiply
  feature is described. https://aave.com/docs/aave-v3/smart-contracts/swap-features
  So on V3 the official app can **unwind** in one transaction (repay with collateral) but has no one-click loop.
- **Aave V4 API / MCP: leverage exists.** The Aave MCP tools page describes a leverage order, V4 only, that opens or
  increases a leveraged position in one atomic order: flash-loan the debt reserve, swap into the collateral reserve,
  supply, draw the debt to repay the flash loan; `get_leverage_quote` returns a `maxSafeMultiplier` that the page calls
  the multiplier at which the position becomes liquidatable. The same page notes that V3 has no atomic equivalent and no
  leverage route. Both sides must be on the same Spoke. https://aave.com/docs/mcp/tools
  The MCP server was announced on 8 Sep 2026 (https://aave.com/blog/introducing-aave-mcp-server, title and date from
  https://aave.com/blog/rss.xml; post body not read).
- **Aave V4 swaps and fees.** "Repay with Supply", "Swap Supply Asset" and "Swap Borrow Asset" each combine the steps
  into one, executed through CoW Protocol intents. https://aave.com/docs/aave-v4/positions/swaps/repay
  Fees on swaps through the Aave Labs API: partner fee 0% for Swap Borrow Asset, otherwise 0.15% between correlated
  assets and 0.25% for other pairs; CoW provider fee 0.02% (0.003% for its reduced-fee tokens); flash-loan fee 0.05% of
  the flash-loaned amount where a flash loan is needed. The page's correlated groups include USDe and sUSDe among
  stablecoins and weETH, wstETH, cbETH, ezETH, osETH, rETH, ETHx with ETH. https://aave.com/docs/aave-v4/tools/swaps (section "Fees")
- **Aave Pro interface (pro.aave.com).** The HTML served today embeds `initialFlags` with
  `"repayWithCollateralChains":[1,8453,43114,5042]`, `"supplySwapChains":[1,8453,5042,43114]`,
  `"debtSwapChains":[1,8453,43114,5042]`, `"tokenSwapChains":[1,8453,43114]`, `"withdrawAndSwapChains":[]` and
  **`"leverageChains":[]`**. https://pro.aave.com (fetched 09:00). Reading: the interface has a leverage flag and it is
  enabled on no chain in the config served today. Whether a leverage screen is otherwise reachable in the interface:
  **Unconfirmed** (the app was not driven in a browser). The Aave Pro user guide (29 Mar 2026) mentions a Swap button
  and no leverage feature. https://aave.com/blog/aave-pro-user-guide
- Smart wallet: none needed for any of the above (orders are signed by the user's wallet; V4 uses position-manager
  approvals, per the MCP page).

### 4.6 Morpho app (app.morpho.org)

- No Multiply or leverage feature found. The Morpho help centre's "Morpho App Features" collection has four articles:
  Vault V1 to V2 migration, Rewards, the on-chain / off-chain signatures toggle, and Refinance.
  https://help.morpho.org/en/collections/14730095-morpho-app-features (fetched 09:01)
- The app's HTML served today carries feature flags (`positionManagerRefinance`, `positionManagerBorrow`,
  `positionManagerRepay`, `autoDeleverage`, `marketSupplyBorrow`, `marketRepayWithdraw`, ...) and none named multiply,
  leverage or loop. https://app.morpho.org (fetched 09:00). Our earlier snapshot records that Auto-deleverage is being
  sunset (https://help.morpho.org/en/articles/12048871-sunsetting-auto-deleverage, not re-read today).
- Contract level: the Bundles reference says the flows Bundler3 enabled by arbitrary call composition, including DEX
  swaps and leverage through `ParaswapAdapter`, have no equivalent in the newer protocol-specific Bundles today.
  https://docs.morpho.org/developers/contracts/bundles
- So a one-transaction loop on Morpho Blue goes through third parties (DeFi Saver, Contango, Instadapp guides list
  Morpho Blue).

## 5. Morpho Blue markets people loop in

Source: `https://api.morpho.org/graphql`, `markets(first: 300, orderBy: BorrowAssetsUsd, orderDirection: Desc, where:
{ chainId_in: [1, 8453], listed: true })`, fetched 2026-11-15 08:53:37. Raw: `work/morpho_markets.json`. `borrowApy` is
the API's current value; each market's state carries its own block. Oracle feed descriptions were read on-chain
(`description()` on the feed address the API returns; latest block, about 08:55).

| #   | Chain    | Market (collateral / loan) | Market id                                                            | LLTV  | Borrow APY now | 7-day avg borrow APY | Total borrow (USD) | Utilisation | API state block | Oracle                                                                                                                                                                                                     |
| --- | -------- | -------------------------- | -------------------------------------------------------------------- | ----- | -------------- | -------------------- | ------------------ | ----------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Ethereum | wstETH / WETH              | `0xb8fc70e82bc5bb53e773626fcc6a23f7eefa036918d7ef216ecfb1950a94a85e` | 96.5% | 2.198%         | 2.309%               | $51,079,293        | 90.2%       | 26419112        | `0xbD60A6770b27E084E8617335ddE769241B0e71D8` (ChainlinkOracleV2); single base feed `0x905b7dAbCD3Ce6B792D874e303D336424Cdb1421` "wstETH/stETH exchange rate"                                               |
| 2   | Ethereum | wstETH / WETH              | `0xd0e50cdac92fe2172043f5e0c36532c6369d24947e40968f34a5e8819ca9ec5d` | 94.5% | 2.201%         | 2.329%               | $13,352,385        | 90.1%       | 26419092        | same oracle and feed as #1                                                                                                                                                                                 |
| 3   | Ethereum | weETH / WETH               | `0x37e7484d642d90f14451f1910ba4b7b8e4c3ccdd0ec28f8b2bdb35479e472ba7` | 94.5% | 2.195%         | 2.384%               | $6,405,677         | 90.0%       | 26419089        | `0xbDd2F2D473E8D63d1BFb0185B5bDB8046ca48a72`; base feed `0x4270E1817576bbA4b640466bE79A408Ef128F828` "weETH/ETH exchange rate"                                                                             |
| 4   | Base     | wstETH / WETH              | `0x3a4048c64ba1b375330d376b1ce40e4047d03b47ab4d48af484edec9fec801ba` | 94.5% | 1.710%         | 1.723%               | $4,075,985         | 89.6%       | 57706977        | `0x4A11590e5326138B514E08A9B52202D42077Ca65`; base feed `0xB88BAc61a4Ca37C43a3725912B1f472c9A5bc061` "wstETH-stETH Exchange Rate"                                                                          |
| 5   | Base     | cbETH / WETH               | `0x84662b4f95b85d6b082b68d32cf71bb565b3f22f216a65509cc2ede7dccdfe8c` | 94.5% | 1.757%         | 1.787%               | $5,349,367         | 89.8%       | 57707052        | `0xB03855Ad5AFD6B8db8091DD5551CAC4ed621d9E6`; base feed `0x868a501e68F3D1E89CfC0D22F6b22E8dabce5F04` "cbETH-ETH Exchange Rate"                                                                             |
| 6   | Ethereum | sUSDe / PYUSD              | `0x90ef0c5a0dc7c4de4ad4585002d44e9d411d212d2f6258e94948beecf8b4c0d5` | 91.5% | 4.223%         | 4.216%               | $103,582,132       | 90.0%       | 26419091        | `0xE6212D05cB5aF3C821Fef1C1A233a678724F9E7E`; base vault sUSDe, base feed `0xa569d910839Ae8865Da8F8e70FfFb0cBA869F961` "USDe / USD", quote feed `0x8f1dF6D7F2db73eECE86a18b4381F4707b918FB1` "PYUSD / USD" |
| 7   | Ethereum | PT-sUSDE-26NOV2026 / USDC  | `0x5613b170ded221c588b6e9637b910f49e5508680ceede207f44aa72e5c46cb05` | 91.5% | 4.283%         | 4.128%               | $4,448,007         | 90.2%       | 26419090        | `0xF8b29e7E9c00CE531434775f7923CC9fbCa01b08`; API type "Unknown", no feed data. On-chain `price()` = 998252737823439879000000, i.e. 0.998253 USDC per PT (36 + 6 − 18 decimals)                            |
| 8   | Base     | USDe / USDC                | `0x54cf9be57fdfa6457a660991907434ff9d295c465a603a50126ff647d50b7354` | 91.5% | 4.713%         | 4.736%               | $339,930,889       | 89.9%       | 57711458        | `0xF4b17C79492d68775e22e8Dd0a2Bb22854A39A47`; API type "Unknown". On-chain `price()` = 1000000000000000000000000 exactly, i.e. 1.000000 USDC per USDe at the read                                          |

What the ranking shows:

- **LST/WETH:** the largest listed is wstETH/WETH 96.5% on Ethereum ($51.1M borrowed). All three Ethereum ETH markets
  and both Base ones use an exchange-rate feed only (no market price of the LST), like Aave's adapters but without a
  growth cap visible in the feed description.
- **sUSDe against USDC, USDT or DAI is small on Morpho today.** Listed sUSDe markets with those loan assets: sUSDe/DAI
  86% $1,299,527 borrowed at 13.69%; sUSDe/DAI 91.5% $567,143 at 13.84%; sUSDe/USDT 91.5% $21,157 at 3.66% (base feed
  `0xb99D174ED06c83588Af997c8859F93E83dD4733f` "RedStone Price Feed for sUSDe", quote feed Chainlink "USDT / USD");
  sUSDe/USDC 91.5% $8,724. The large sUSDe market is against PYUSD (row 6).
- **PT:** the largest listed PT market on Ethereum is PT-reUSD-10DEC2026 / USDC, 91.5%, $126,859,989 borrowed at
  11.66% (`0x1e9d614631a7df0ec07fb05b2c8cb2491575fd1a63a33bf187a6afb295a4fc64`, feed `description()` "Ojo PT Feed
  Pendle Chainlink-compatible Oracle"). Not an Ethena PT. The largest Ethena PT market is row 7. PT-sUSDE-26NOV2026
  matures in 11 days.
- Row 8's oracle returns exactly 1 USDC per USDe. Whether it is a fixed-price oracle by design: **Unconfirmed** (contract
  not inspected; the API labels the type "Unknown"). If fixed, a USDe market-price drop would not liquidate positions
  there, and lenders carry that risk.
- Row 6 uses the Chainlink USDe / USD market feed, unlike Aave (section 3.3): a USDe feed move changes health there.
- Morpho's oracle docs say curators, not Morpho, choose a market's oracle and it cannot be changed after deployment
  (`snapshots/stablecoin-depeg-aave.md`, https://docs.morpho.org/learn/concepts/oracle; not re-read today).

## 6. Past events that hit loops

### 6.1 stETH/ETH discount, June 2022

- **On-chain read (archive).** Curve stETH/ETH pool `0xDC24316b9AE028F1497c275EB9192a3Ea0f67022`,
  `get_dy(1, 0, 1e18)` = ETH received for 1 stETH (pool fee included), Ethereum mainnet via `eth.drpc.org`.
  Sampled every 400 blocks from block 14900000 (2022-06-03 23:36:32) to 15120000 (2022-07-11 07:26:06), 551 samples,
  then every 15 blocks around the two lowest points.

  | Block    | Time (UTC)          | `get_dy` result    | ETH per stETH                 |
  | -------- | ------------------- | ------------------ | ----------------------------- |
  | 14986810 | 2022-06-18 19:57:38 | 931064923766656213 | **0.931065** (lowest sampled) |
  | 14986795 | 2022-06-18 19:53:25 | 931075853192862681 | 0.931076                      |
  | 14971200 | 2022-06-16 03:37:57 | 931666122424740471 | 0.931666                      |
  | 14992800 | 2022-06-19 20:48:15 | 933380463903293943 | 0.933380                      |
  | 14961200 | 2022-06-14 10:10:27 | 934038668351824868 | 0.934039                      |
  | 14980000 | 2022-06-17 15:48:33 | 939096042046765716 | 0.939096                      |

  So the lowest sampled ratio in that pool was **about 0.931 on 18 June 2022** (a discount of about 6.9%). It is a
  sample minimum, not a proven tick-level minimum, and other venues may have printed lower. Raw: `work/steth2022.txt`,
  `work/steth2022_fine1.txt`.

- The Block, 10 June 2022: stETH at about a 5% discount (95% of ETH), for the second time in a month (the first was 13
  May), the Curve pool at 22% ETH / 78% stETH; a researcher is cited as warning that leveraged positions would start to
  be liquidated if stETH fell to 85%. https://www.theblock.co/post/151380/lido-staked-ether-steth-discount-drops-to-5-for-second-time-in-one-month
- What happened to stETH loops on Aave (liquidations, which oracle Aave V2 used for stETH then): **Unconfirmed**. The
  Nansen report URL returned 404 today (https://nansen.ai/research/on-chain-forensics-demystifying-steth-depeg).
- Why it matters for the guide: staked ETH could not be withdrawn in June 2022 (withdrawals came later), so the market
  price was the only exit. Today Aave prices wstETH from the Lido exchange rate (section 3.2), so the same market
  discount would not move an Aave health factor, but it would raise the cost of unwinding by selling.

### 6.2 ezETH, 24 April 2024

- **Primary: Gauntlet on the Morpho forum** (posted 2024-04-25). On 24 April 2024 the ezETH/WETH oracle first went below
  1.0 at 02:25 UTC; first liquidation 02:29:47 UTC (block 19722269); by 02:52:35 UTC 145 of the 146 ezETH liquidations
  had happened; last one 13:00:47 UTC. ezETH/WETH 86% LLTV market: 138 liquidations, 5,035 WETH of debt repaid, 6,236.72
  ezETH seized, 10.96 WETH of insolvencies socialised (7.12 WETH of it to the Gauntlet LRT Core vault). ezETH/WETH 77%
  market: 8 liquidations, 804 WETH repaid, 1,000.25 ezETH seized, no insolvency. WETH liquidity in the ezETH/WETH
  Balancer pool fell from 4K to as low as 500 WETH; the market's oracle relied on DEX pools (Balancer, Curve, Uniswap
  V3), so thinner pools pushed the oracle down and triggered more liquidations.
  https://forum.morpho.org/t/gauntlet-lrt-core-vault-market-update-4-24-2024-ezeth-price-volatility/578
- Price low: Cointelegraph (24 Apr 2024) reports $688 on Uniswap per Dexscreener
  (https://cointelegraph.com/news/renzo-ezeth-depegs-688-airdrop); CoinDesk (24 Apr 2024, 13:48 UTC) reports as low as
  $750 on Uniswap at around 02:45 UTC, and liquidations on Gearbox and Morpho
  (https://www.coindesk.com/markets/2024/04/24/renzo-restaked-eth-suffers-a-brief-crash-on-uniswap). The two lows differ.
  Both link it to the end of Renzo's season 1 airdrop.
- Total liquidations across Gearbox and Morpho in dollars ($60M+ in secondary coverage): **Unconfirmed** (seen only in
  search summaries, articles not opened). Whether ezETH was listed on Aave V3 at the time: **Unconfirmed**.
- Lesson for the guide: this was a market-price oracle on a thin asset. The Morpho LST/WETH markets in section 5 use
  exchange-rate feeds instead.

### 6.3 USDe on Binance, 10 October 2025

- LlamaRisk (Aave forum, 2025-10-24): during the 10 October volatility on centralised exchanges, most notably Binance,
  USDe's secondary-market price fell to $0.65 at the lowest point; Ethena's redemptions kept working; the Chainlink
  USDe/USD feed deviated by about 70 basis points; Aave prices USDe on par with USDT.
  https://governance.aave.com/t/arfc-ethena-usde-risk-oracle-and-automated-freeze-guardian/23303 (post 1)
- 21Shares (2025-10-20): USDe briefly fell to $0.65 on Binance's spot market on 10 October, stayed close to $1 on
  decentralised venues, and the dislocation lasted about 40 minutes; USDe's market cap went from $14.8B on 10 Oct to
  $12.6B on 12 Oct. https://www.21shares.com/research/why-did-ethenas-stablecoin-remain-stable-onchain-but-depegged-on-binance
- Decrypt (2025-10-13): Binance paid about $283M to users liquidated while holding USDe, BNSOL or wBETH as collateral
  in its Margin, Futures and Loan products; the crash was between 20:50 and 22:00 UTC on 10 October.
  https://decrypt.co/344026/binance-reimburses-283m-after-market-crash-and-asset-depegging-issues
- **What Aave's oracle showed (on-chain, archive).** `AaveOracle.getAssetPrice(USDe)` on Ethereum, sampled every 10
  blocks from block 23549569 (2025-10-10 19:59:59) to 23550759 (2025-10-10 23:59:11), 120 samples: minimum 100025400
  ($1.000254), maximum $1.005670. The price never went below $1.00 in the window. Raw: `work/usde_oct2025.txt`.
  So Aave positions backed by USDe or sUSDe were not marked down by the Binance price, because Aave's USDe price is the
  USDT feed (section 3.3).
- Chainlink "USDe / USD" feed `0xa569d910839Ae8865Da8F8e70FfFb0cBA869F961` (the feed Morpho's sUSDe/PYUSD market uses
  today), `latestAnswer()` sampled every 6 blocks from 23549869 (20:59:59) to 23550463 (22:59:47): constant 100021067
  ($1.000211) in all 100 samples. That does not match the 70 bp deviation LlamaRisk mentions; the deviation may sit
  outside this two-hour window or on another feed: **Unconfirmed**. Raw: `work/usde_cl_oct2025.txt`.
- Binance's own announcement, its 21:36 to 22:16 UTC compensation window and its index changes: **Unconfirmed** (seen
  only in search summaries; no Binance page opened). A count of USDe-related liquidations on Aave that day: none found
  (same as our `stablecoin-depeg-aave` snapshot).

### 6.4 Aave wstETH CAPO incident, 10 March 2026 (reuse of our aave-e-mode snapshot, re-read today)

Chaos Labs post-mortem, governance.aave.com topic 24269, posted 2026-03-10 19:50:36, last edited 2026-03-11 19:39:45,
18 posts. https://governance.aave.com/t/post-mortem-exchange-rate-misallignment-on-wsteth-core-and-prime-instances/24269
Re-read today (JSON); the figures match our snapshot:

- About 2.85% decrease in the effective wstETH/stETH rate used on Ethereum Core and Prime (2.855% in the detail).
- Positions with a health factor below 1.0288 were affected.
- Roughly 10,938 wstETH of E-Mode liquidations across 34 accounts; the closing section gives $26M of liquidation volume.
- No bad debt.
- Summary: liquidators captured about 512 ETH (bonuses plus value from the rate deviation); 141 ETH recaptured through
  BuilderNet refunds plus about 13 ETH of liquidation fees; DAO treasury to cover the rest.
- Impact section splits it as about 116 ETH of bonuses and protocol fees and about 382 ETH from the under-pricing; the
  recovery section says 141.5 ETH and at most 358 ETH to be compensated by the DAO. (Use one set consistently.)
- Cause: the snapshot ratio can rise by at most 3% every 3 days, so it was set to about 1.1919 instead of about 1.2282,
  while the snapshot timestamp (1772535647) already pointed 7 days back; the computed maximum rate was about 1.1939,
  below the live rate.
- Response: wstETH borrow cap cut to 1 on Core and Prime, then proposed back to 180K (Core) and 70K (Prime).
- **Date, now confirmed:** LlamaRisk's reply (post 18, 2026-03-16) dates the incident to 10 March 2026 and gives about
  $26.6M of liquidation volume across Core and Prime. Our snapshot had the date as unverified.
- On-chain today the wstETH adapter still has snapshot ratio 1228282498700325540 at 1772535659 (2026-03-03 11:00:59),
  8.8% yearly growth, `isCapped() = false` (section 3.1).

### 6.5 WETH borrow rate above the staking yield, July 2025

- **On-chain read (archive).** `PoolDataProvider.getReserveData(WETH)` field `variableBorrowRate` on Ethereum Core via
  `eth.drpc.org`, every 150 blocks (about 30 minutes) from block 22880000 (2025-07-09 07:00:23) to 23050000 (2025-08-02
  00:58:23), 1,134 samples. Raw: `work/weth2025.txt`.

  | Block    | Time (UTC)          | variableBorrowRate (ray)    | APR                           |
  | -------- | ------------------- | --------------------------- | ----------------------------- |
  | 22968350 | 2025-07-21 15:05:47 | 180304625691811570234318980 | **18.030%** (highest sampled) |
  | 22976000 | 2025-07-22 16:46:47 | 178775825363593744971926147 | 17.878%                       |
  | 22931150 | 2025-07-16 10:27:47 | 175414364207584864778593352 | 17.541%                       |
  | 22930700 | 2025-07-16 08:57:23 | 166838572945871528702526832 | 16.684%                       |
  | 22947950 | 2025-07-18 18:42:11 | 158223694521565206710620843 | 15.822%                       |
  | 22940000 | 2025-07-17 16:04:35 | 58911339539449402379070377  | 5.891%                        |

  Over the whole window the median sample was 2.945%; 31.7% of samples were above 3%, 13.4% above 5% and 3.1% above 10%.
  First sample above 3%: block 22916750. Samples are half-hourly, so short peaks between samples can be higher.

- Galaxy Research (2025-07-23): Aave ETH borrow rates, normally 2% to 3%, began to spike on 14 July and
  reached as high as 18% on 16, 18 and 21 July; the cause given is a sharp drop in ETH supplied on Aave after a wallet
  tagged to HTX withdrew more than 167,000 ETH (the article dates the start of those withdrawals to 18 June; possibly a typo for July, not
  verified); the spread between staking yield and borrow cost fell to −2.25% by 21 July, making loops unprofitable; the
  validator exit queue rose from 1,920 to over 475,000 (the article's unit) by 22 July, with waits going from under an
  hour to more than eight days. https://www.galaxy.com/insights/research/why-eth-unstaking-queue-swelled
- The Block (2025-07-29): about 167,000 ETH (over $630M) left Aave's pool, the wETH borrow APR went from about 3% to
  double digits, stETH slipped about 0.3% to 0.6% below par, and the exit queue reached 744,000 on 26 July (the
  article's unit; Galaxy's figures suggest ETH rather than validators: **Unconfirmed**).
  https://www.theblock.co/post/364436/ethereum-validator-exit-queue-reaches-highest-point-ever
- Aave governance, September 2025: TokenLogic's WETH borrow-rate post says that with utilisation at or near the optimal
  point, the leveraged LST / WETH strategy earns a negative return, and proposes cutting WETH Slope1 from 2.70% to
  2.50%; Chaos Labs' reply cites an Ethereum withdrawal queue of roughly 45 days (Kiln exiting about 1.6M ETH) and
  LST / LRT depegs since early July. https://governance.aave.com/t/risk-stewards-weth-borrow-rate-update/23129 (posts 1, 2)
- Blockworks' article on the same event returned HTTP 403 (not used).

### 6.6 Two 2026 episodes that also hit ETH loops (found while searching; already in other Tokenping posts)

- **February 2026.** Chaos Labs (2026-02-07) proposed a temporary change to the WETH curve on Core (optimal utilisation
  92% to 94%, Slope1 2.35% to 2.45%) during a stress period: a large position with over 600k WETH of collateral was
  unwound, WETH supply shrank, utilisation rose, and LST / LRT depegs raised the cost of unwinding loops.
  https://governance.aave.com/t/chaos-labs-risk-stewards-adjust-weth-interest-rate-curve-on-aave-v3-07-02-26/24018
- **Kelp rsETH bridge exploit, 18 April 2026.** Incident report by Aave service providers (posted 2026-04-20): at 17:35
  UTC on 18 April (Ethereum block 24,908,285) an attacker released 116,500 rsETH through Kelp's LayerZero route; 89,567
  rsETH were supplied to Aave V3 and 82,650 WETH ($190.86M) plus 821 wstETH borrowed; rsETH and wrsETH were frozen from
  about 19:00 UTC; WETH was frozen on Core, Prime, Arbitrum, Base, Mantle and Linea at about 02:00 UTC on 20 April; the
  WETH rate curve was flattened (borrow rate at 100% utilisation cut from 8.5 to 10.5% down to 3.0% on four networks;
  on Core Slope1 2%, Slope2 3%, optimal 94%). https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580
  TokenLogic (2026-08-27) says utilisation across the ETH markets has stayed below optimal since the incident, with
  Core averaging 82.5% since June and an effective borrow rate of about 2.11% to 2.18%, and recommends WETH Slope1 of
  2.20%. https://governance.aave.com/t/risk-stewards-august-2026-weth-interest-rate-adjustment/25535
  (Bad-debt figures and recovery are in `snapshots/is-defi-lending-safe.md`; not re-verified here.)
- **Binance hot wallet exploit, 29 October 2026** (section 0 item 2): a freeze means no new supply, so while it lasts a
  looper can raise a health factor only by repaying. https://governance.aave.com/t/25954 (post 1)

## 7. Liquidation rules that matter for a loop

### 7.1 Aave V3 (aave-v3-origin `main`, fetched 2026-11-15 08:54:46)

File: `src/contracts/protocol/libraries/logic/LiquidationLogic.sol`
https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/LiquidationLogic.sol

| Rule                                | Code                                                                                                                                                                                                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Default close factor 50%            | line 43: `DEFAULT_LIQUIDATION_CLOSE_FACTOR = 0.5e4`                                                                                                                                                                                                                 |
| 100% at health factor ≤ 0.95        | line 49: `CLOSE_FACTOR_HF_THRESHOLD = 0.95e18`; the 50% limit applies only when `vars.healthFactor > CLOSE_FACTOR_HF_THRESHOLD` (line 265)                                                                                                                          |
| Small-position rule                 | line 56: `MIN_BASE_MAX_CLOSE_FACTOR_THRESHOLD = 2000e8` ($2,000 in the 8-decimal USD base). The 50% limit applies only when the borrower's collateral in the seized reserve **and** debt in the repaid reserve are both ≥ $2,000 (lines 263 to 264); otherwise 100% |
| 50% is of the whole position's debt | lines 267 to 277: the limit is `totalDebtInBaseCurrency.percentMul(DEFAULT_LIQUIDATION_CLOSE_FACTOR)`; a single debt reserve can be repaid in full if it is not more than half of total debt                                                                        |
| No dust left behind                 | line 64: `MIN_LEFTOVER_BASE = MIN_BASE_MAX_CLOSE_FACTOR_THRESHOLD / 2` ($1,000); a partial liquidation must leave at least that much collateral and debt or revert with `MustNotLeaveDust` (lines 299 to 323)                                                       |
| E-Mode bonus                        | lines 227 to 238: if the borrower is in an E-Mode category and the seized collateral is in that category's collateral bitmap, `liquidationBonus` is the category's; otherwise the reserve's own                                                                     |

- A loop usually has one collateral and one debt asset, so the debt reserve is 100% of total debt and the 50% limit
  binds while HF is above 0.95 and both sides are at least $2,000.
- Design notes for the two rules: `docs/3.3/Aave-v3.3-features.md`, sections 2.1 (close factor applied to the whole
  position) and 2.2 (100% close factor below the threshold).
  https://github.com/aave-dao/aave-v3-origin/blob/main/docs/3.3/Aave-v3.3-features.md
- Bonus in the ETH-correlated categories today (section 1): 1% on Ethereum Core #1 and #26, Arbitrum #2 and #7, Base
  #8; 1.25% on Base #7 (weETH); 2% on Base #1 and #9. Outside E-Mode the wstETH reserve bonus on Core is 6%, weETH 7%,
  WETH 5% (section 2.2). sUSDe Stablecoins #2: 4%; USDe Stablecoin #11: 2%; LBTC categories: 3%.
- Distance to liquidation at the borrow limit (arithmetic): entering at max LTV gives HF = LT ÷ LTV. Core #1: 95 ÷ 93 =
  1.0215, so a 2.11% fall of collateral value against debt reaches HF 1. Core #2: 92 ÷ 90 = 1.0222 (2.17%). Core #11:
  93 ÷ 90 = 1.0333 (3.23%). Maximum leverage 1 ÷ (1 − LTV): 14.3× at 93%, 10× at 90%.

### 7.2 Morpho Blue (morpho-org/morpho-blue `main`, fetched 2026-11-15 08:54:46)

- `src/libraries/ConstantsLib.sol`: `LIQUIDATION_CURSOR = 0.3e18` (line 11), `MAX_LIQUIDATION_INCENTIVE_FACTOR =
1.15e18` (line 14). https://github.com/morpho-org/morpho-blue/blob/main/src/libraries/ConstantsLib.sol
- `src/Morpho.sol`, `liquidate` (from line 347): requires the position to be unhealthy at the oracle price; LIF =
  `min(MAX_LIQUIDATION_INCENTIVE_FACTOR, WAD / (WAD - LIQUIDATION_CURSOR * (WAD - lltv)))` (lines 366 to 369); the
  liquidator passes either `seizedAssets` or `repaidShares`, and nothing in the function caps the repaid share of the
  debt, so the whole debt can be repaid in one call. If the borrower's collateral reaches zero, the remaining debt is
  written off as bad debt against suppliers (lines 390 to 400).
  https://github.com/morpho-org/morpho-blue/blob/main/src/Morpho.sol
- Docs: LIF = min(M, 1 ÷ (β × LLTV + (1 − β))) with β = 0.3 and M = 1.15; the whole LIF goes to the liquidator and
  Morpho takes no fee; liquidators can repay up to 100% of the debt in one transaction; about 1.05 at 86% LLTV.
  https://docs.morpho.org/learn/concepts/liquidation (section "Liquidation Incentive Factor (LIF)")

  | LLTV  | LIF (computed from the formula) | Bonus | Max leverage 1 ÷ (1 − LLTV) |
  | ----- | ------------------------------- | ----- | --------------------------- |
  | 96.5% | 1 ÷ 0.9895 = 1.010611           | 1.06% | 28.6×                       |
  | 94.5% | 1 ÷ 0.9835 = 1.016777           | 1.68% | 18.2×                       |
  | 91.5% | 1 ÷ 0.9745 = 1.026167           | 2.62% | 11.8×                       |
  | 86%   | 1 ÷ 0.9580 = 1.043841           | 4.38% | 7.1×                        |

- Difference worth stating in the guide: Morpho has one threshold (LLTV) and no separate lower borrow limit, so a
  position can be opened right at the liquidation line, and there is no 50% step: the first liquidation can close it.

## 8. Unwinding without selling: queues today

- **Lido withdrawal queue, estimate.** `https://wq-api.lido.fi/v2/request-time/calculate?amount=N` (fetched 2026-11-15
  08:52:48 to 08:53:03):

  | Amount (stETH) | `finalizationAt`         | `finalizationIn` (ms) | About      | `type`              |
  | -------------- | ------------------------ | --------------------- | ---------- | ------------------- |
  | 1              | 2026-11-16T12:30:22.551Z | 99,492,000            | 27.6 hours | `validatorBalances` |
  | 1,000          | 2026-11-16T12:30:23.239Z | 99,467,000            | 27.6 hours | `validatorBalances` |
  | 50,000         | 2026-11-19T12:30:23.057Z | 358,654,000           | 4.15 days  | `validatorBalances` |
  | 200,000        | 2026-11-26T12:30:22.576Z | 963,453,000           | 11.15 days | `exitValidators`    |

- **Lido withdrawal queue, on-chain.** `WithdrawalQueueERC721 0x889edC2eDab5f40e902b864aD4d7AdE8E412F9B1` at Ethereum
  block 26419304: `unfinalizedStETH()` = 32113966667725096819619 (32,113.97 stETH waiting), `getLastRequestId()` =
  141789, `getLastFinalizedRequestId()` = 141520 (269 requests not yet finalised).
- Lido's help page gives 1 to 5 days as the normal range for a stETH or wstETH withdrawal and says it lengthens with the
  size of the queue, validator exits and bunker mode.
  https://help.lido.fi/en/articles/7858315-how-long-does-an-ethereum-withdrawal-take (read through a fetch summary;
  check the wording before quoting).
- **Ethereum validator queues** (validatorqueue.com, fetched 2026-11-15 08:56:45; the page credits pectrified.com for
  the data and shows no timestamp):

  | Queue         | ETH     | Wait             | Churn     |
  | ------------- | ------- | ---------------- | --------- |
  | Exit          | 218,979 | 4 days, 17 hours | 256/epoch |
  | Entry         | 931,735 | 16 days, 7 hours | 256/epoch |
  | Consolidation | 194,368 | 2 days, 1 hour   | 348/epoch |

  Sweep delay 6.9 days; active validators 793,537; staked ETH 44.7M (36.54%); network APR 2.42%.
  https://validatorqueue.com . beaconcha.in's queue API now requires a key (not used).

- For comparison, July 2025: exit waits of more than eight days by 22 July (Galaxy, section 6.5); September 2025: about
  45 days (Chaos Labs, section 6.5).
- Unwinding inside Aave without a DEX sale: "repay with collateral" on V3 and "Repay with Supply" on V4 both swap
  (section 4.5), so they sell at the market rate. Only a Lido withdrawal redeems at the exchange rate, and it needs the
  wstETH out of the position first, which a looped position cannot do without repaying.

## 9. Arithmetic used above (so the writer can re-check)

- ray ÷ 1e25 = % APR. WETH 20308094556232253458575679 ÷ 1e25 = 2.0308. USDC 5.4890. USDT 4.2722. wstETH supply
  1147412332786919987501 ÷ 1e25 = 0.000114741.
- sUSDe price check: 1.258357749565497855 × 0.99914463 = 1.25728139 (oracle: 1.25728138).
- wstETH check: 1.249224653621022377 × 1,796.08654691 = 2,243.7156 (oracle: 2,243.71559443).
- wstETH cap headroom today: 1.2282825 × (1 + 0.088 × (1794732479 − 1772535659) ÷ 31,536,000) = 1.3044 maximum ratio
  against a live 1.2492 (my arithmetic from the README's formula; `isCapped()` = false confirms the cap is not binding).
- Lido estimates: 99,492,000 ms ÷ 3.6e6 = 27.64 h; 358,654,000 ms = 4.151 days; 963,453,000 ms = 11.151 days.
- HF at max LTV = LT ÷ LTV; fall to HF 1 = 1 − LTV ÷ LT. 93/95: 2.105%. 90/92: 2.174%. 90/93: 3.226%.
- LIF = 1 ÷ (1 − 0.3 × (1 − LLTV)).

## 10. Unconfirmed, and things to be careful with

| Item                                                                                                | Status                                                                                                     |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| A live (unexpired) PT E-Mode on Aave V3 Core                                                        | None exists today (all 16 PTs expired). Do not present PT loops on Aave as currently available.            |
| Whether USDe / sUSDe base LTV was 0 before 29 Oct 2026                                              | Unconfirmed                                                                                                |
| When, or whether, stablecoin base LTV returns on Aave V3                                            | Unconfirmed; last service-provider update found is 2 Nov 2026 (topic 25954 post 25)                        |
| Outcome of the Ethena E-Mode consolidation and Core repositioning proposals                         | Not executed at the blocks read; votes not checked                                                         |
| Leverage in the Aave Pro interface                                                                  | Config flag `leverageChains` is empty; interface not driven in a browser. API / MCP leverage is documented |
| Ethena `stakingYield`: APY or APR, and its exact averaging window                                   | Unconfirmed                                                                                                |
| Contango's six chains; which Aave versions it supports                                              | Unconfirmed                                                                                                |
| Instadapp Pro still live; Fluid Multiply fee and networks; whether Multiply needs a DSA             | Unconfirmed                                                                                                |
| DeFi Saver: Morpho on Arbitrum, and Boost / Repay for Morpho EOA positions                          | Its own help pages disagree (section 4.1)                                                                  |
| Base USDe/USDC Morpho oracle being fixed-price by design                                            | Unconfirmed; `price()` returned exactly 1e24 once                                                          |
| Lowest stETH/ETH ratio of June 2022 across all venues                                               | 0.931065 is the lowest **sampled** Curve pool quote; tick-level and other venues not checked               |
| stETH loop liquidations on Aave in June 2022; Aave's stETH oracle then                              | Unconfirmed                                                                                                |
| ezETH low ($688 vs $750) and total liquidations in dollars across lenders                           | Sources differ on the low; the dollar total is unconfirmed                                                 |
| Binance's own statement on 10 Oct 2025 (window 21:36 to 22:16 UTC, index changes)                   | Unconfirmed (no Binance page opened)                                                                       |
| The 70 bp move on the Chainlink USDe/USD feed on 10 Oct 2025                                        | Not reproduced in my two-hour sample of feed `0xa569…F961`                                                 |
| Galaxy's 18 June start date for the HTX-tagged withdrawals; exit-queue units in The Block (744,000) | Reported as published; not verified                                                                        |
| Kelp bad debt and recovery                                                                          | Not re-verified today; see `snapshots/is-defi-lending-safe.md`                                             |
| Lido help-page wording (1 to 5 days)                                                                | Read through a fetch summary, not raw HTML                                                                 |
| validatorqueue.com data time                                                                        | The page shows no timestamp                                                                                |
| Pages that failed today                                                                             | Blockworks (403), Nansen stETH report (404), CoinDesk Kelp article (timeout), Lido blog URL tried (404)    |
