# Data snapshot: liquidation-cascade

The figures and facts in `content/blog/liquidation-cascade.mdx`. All times are UTC. Scripts and raw outputs were kept outside the repo. Individuals and borrower addresses are
deliberately left out.

## 1. ETH price on Aave

Aave's WETH source on Ethereum Core is `0x5424384B256154046E9667dDFaaa5e550145215e` (Chainlink ETH/USD, the SVR feed);
its aggregator is `0x7c7FdFCa295a787ded12Bb5c1A49A8D2cC20E3F8`. Read from `AnswerUpdated` events, and for daily values from
`AaveOracle.getAssetPrice` at the block nearest 00:00.

| Time               | Price     | Fall to the low | Price ÷ low |
| ------------------ | --------- | --------------- | ----------- |
| 14 Nov 01:00       | $1,933.50 | 35.4%           | 1.547       |
| 3 Dec 00:00        | $1,645.64 | 24.0%           | 1.317       |
| 4 Dec 00:00        | $1,617.86 | 22.7%           | 1.294       |
| 4 Dec 22:39:35     | $1,493.71 | 16.3%           | 1.195       |
| 4 Dec 23:10:11     | $1,329.65 | 6.0%            | 1.064       |
| 5 Dec 11:33:47     | $1,405.85 | 11.1%           | 1.125       |
| 5 Dec 13:09:23 low | $1,249.99 | 0               | 1           |

The guide's "health factor you needed" is price ÷ low, rounded up to two decimals. It ignores interest and assumes the
stablecoin debt stayed at its price.

- First wave: 22:39:35 to 23:10:11, 11.0% in 30 min 36 s, 20 updates, largest step 3.23% (23:06:23 $1,377.37 to 23:07:59
  $1,332.85).
- Health factor 1.1 at 22:40:59 ($1,475.48) reaches 1 at $1,341.35, passed at 23:07:59.
- Second wave: 5 Dec 11:33:47 to 13:09:23, 11.1%, low at block 26564179.

## 2. Base fee, Ethereum

From `eth_feeHistory`, gwei.

| Period               | Median | Highest |
| -------------------- | ------ | ------- |
| 27 Nov (calm day)    | 0.11   | 2.86    |
| 4 Dec 22:30 to 22:39 | 1.0    | 1.1     |
| 4 Dec 22:51 to 22:59 | 153    | 191.5   |
| 4 Dec 23:00 to 23:59 | 188.2  | 367.5   |
| 5 Dec 03:00 to 03:59 | 3.2    | 6.5     |
| 5 Dec 11:00 to 11:59 | 1.0    | 2.7     |
| 5 Dec 12:00 to 12:59 | 6.9    | 102.7   |
| 5 Dec 13:00 to 13:59 | 26.6   | 133.3   |

Cost of a repayment: 157,366 gas (median `Pool.repay`, measured 23 Nov 2026) × base fee × ETH price, no priority fee. 0.11
gwei: about $0.03. 188.2 gwei at $1,400: about $41. 367.5 gwei at $1,350: about $78. 3.2 gwei at $1,390: about $0.71.

## 3. Liquidations

Aave V3 Ethereum Core, 3 to 5 Dec: see `aave-liquidations-tracker.md`. Bad debt: 14 `DeficitCreated` events from 3 to 11
Dec, $0.21 in all. Largest event: 5 Dec 01:00:59, $46.84M of USDT repaid for 35,001.83 WETH.

USDC and USDT on Ethereum Core, PoolDataProvider `0x0a16f2FCC0D44FaE41cc54e079281D84A363bECD`, 11 Dec: LTV 0, liquidation
threshold 7800 (78%), borrowing enabled, not frozen.

## 4. LlamaRisk's report

https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674 (LlamaRisk, Aave risk service
provider), published 5 Dec 2026 12:36, before the second wave. Window 4 Dec 18:00 to 5 Dec 06:00.

- $399.1M of debt liquidated on Aave ($388.5M on V3, $10.6M on V4), the largest event in Aave's history; $700.5M across
  Aave, Morpho, Spark and Compound v3; $3.4B to $3.8B on derivatives venues (CoinGlass and press figures).
- Bad debt under $1. Median time to liquidation 12 seconds. By debt, 61% liquidated within a minute and another third
  recovered above 1 first.
- Every liquidation of $10M or more went to a market maker; on-chain prices about 5% below centralized exchanges at the
  low; Chainlink prices within 0.5% of Binance most of the time in the two fastest hours.
- Largest WETH/USDT loan left open at a health factor of 1.05.
- Trigger as reported there: an NSA advisory on 3 Dec, and on the evening of 4 Dec an unverified claim about a quantum
  computing breakthrough that was denied.

## 5. Other sources

- Definitions: https://chain.link/article/liquidation-cascade-crypto-lending and
  https://coinmarketcap.com/academy/glossary/cascading-liquidations (5 Dec).
- Bank of Canada staff analytical paper 2026-13 (staff views): ten largest waves about 80% of liquidated volume in its
  sample; no statistically significant evidence of a persistent effect on market prices (5 Dec).
- Decrypt, https://decrypt.co/384492/bitcoin-price-crashes-two-year-low-ai-quantum-fears: the reported trigger (5 Dec).
- Aave help (close factor, $2,000 and 0.95 rules), Aave V4 overview (target health factor, variable bonus), Morpho docs
  (up to the whole debt; incentive about 4.4% at 86% LLTV) (5 Dec).
