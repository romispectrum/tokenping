# Data snapshot: aave-liquidations-tracker

The figures and tool facts in `content/blog/aave-liquidations-tracker.mdx`. All times are UTC. Scripts and raw outputs were kept outside the repo. Individuals and borrower addresses are
deliberately left out.

## 1. Aave V3 liquidations, Ethereum Core

- Event: `LiquidationCall(address,address,address,uint256,uint256,address,bool)`, topic0
  `0xe413a321e8681d831f4dbccbca790d2952b56f977908e45be37335533e005286`, on the Pool
  `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2`. Definition: aave-dao/aave-v3-origin `IPool.sol`.
- Range: block 26409493 (14 Nov 2026 00:00) to 26605500 (11 Dec 2026 07:33). Logs from public RPCs.
- Valuation: `AaveOracle.getAssetsPrices` (`0x54586bE62E3c3580375aE3723C145253060Ca0C2`) at the block of each event, for
  the debt repaid and the collateral seized. No event was left unpriced.

| Day        | Events | Distinct borrowers | Debt repaid (USD) | Collateral seized (USD) |
| ---------- | ------ | ------------------ | ----------------- | ----------------------- |
| 2026-11-14 | 265    | 262                | 14,787,879        | 15,402,943              |
| 2026-11-15 | 48     | 46                 | 1,560,238         | 1,631,683               |
| 2026-11-16 | 11     | 11                 | 304               | 316                     |
| 2026-11-17 | 7      | 7                  | 3,856             | 4,011                   |
| 2026-11-18 | 11     | 11                 | 4,749             | 4,976                   |
| 2026-11-19 | 30     | 27                 | 405,816           | 428,512                 |
| 2026-11-20 | 352    | 311                | 18,004,555        | 18,770,821              |
| 2026-11-21 | 195    | 180                | 22,969,408        | 23,998,063              |
| 2026-11-22 | 2      | 2                  | 1,407,023         | 1,463,304               |
| 2026-11-23 | 3      | 3                  | 81                | 87                      |
| 2026-11-24 | 7      | 7                  | 161,063           | 171,289                 |
| 2026-11-25 | 17     | 17                 | 3,066,906         | 3,191,017               |
| 2026-11-26 | 2      | 2                  | 354               | 367                     |
| 2026-11-27 | 3      | 3                  | 5,374             | 5,589                   |
| 2026-11-28 | 2      | 2                  | 542               | 564                     |
| 2026-11-29 | 8      | 7                  | 27,363            | 28,816                  |
| 2026-11-30 | 5      | 5                  | 2                 | 2                       |
| 2026-12-01 | 0      | 0                  | 0                 | 0                       |
| 2026-12-02 | 4      | 3                  | 1,915             | 1,992                   |
| 2026-12-03 | 760    | 653                | 68,354,767        | 71,690,819              |
| 2026-12-04 | 2,175  | 1,682              | 206,160,562       | 215,525,753             |
| 2026-12-05 | 3,112  | 2,616              | 344,365,406       | 359,050,037             |
| 2026-12-06 | 7      | 7                  | 8                 | 8                       |
| 2026-12-07 | 2      | 2                  | 2                 | 2                       |
| 2026-12-08 | 11     | 11                 | 100               | 104                     |
| 2026-12-09 | 11     | 11                 | 1,146             | 1,191                   |
| 2026-12-10 | 10     | 9                  | 3,112             | 3,237                   |

3 to 5 Dec together: 6,047 events, 3,496 distinct borrowers (1,469 of them in more than one event), $618,880,735 of debt
repaid, $646,266,609 of collateral seized, so $27,385,873 of bonus (4.43% of the debt). Median debt repaid per event
$3,717; 38.7% of events under $2,000; 93 events above $1M, 68% of the volume. Collateral: WETH 57.0%, WBTC 23.8%, cbBTC
9.1%, wstETH 4.5%, weETH 2.5%, tBTC 1.2%. Debt: USDT 65.2%, USDC 32.1%, DAI 1.6%, GHO 0.4%. Busiest hours: 5 Dec 12:00
($161.15M), 5 Dec 01:00 ($150.45M), 4 Dec 22:00 ($108.82M), together 68%.

Cross-check: for LlamaRisk's window (4 Dec 18:00 to 5 Dec 06:00) this method gives $353.4M on Ethereum Core and 43 events
above $1M; the report gives 91% of $388.5M (about $353.5M) and 43 events.

## 2. Morpho Blue, Ethereum

`Liquidate` events, topic0 `0xa4946ede45d0c6f06a0f5ce92c9ad3b4751452d2fe0e25010783bcab57a67e41`, on
`0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`, blocks 26545882 (3 Dec 00:00) to 26567000 (5 Dec, about 22:40): 1,242
events, 502 borrowers, 75 markets. Repaid, in loan tokens: USDC 46.27M, USDT 10.65M, RLUSD 1.75M, USDS 0.38M, PYUSD
0.27M, AUSD 0.08M, eUSD 0.07M (about $59M in dollar stablecoins), and EURCV 2.83M. Events with bad debt: 13, all dust.

## 3. Trackers

- LlamaRisk, https://dashboard.llamarisk.com/protocols/aave/v3/liquidations, read in a browser on 11 Dec: 296,903
  liquidations, $3.8B volume, $393.9M bonus; 16 markets in the chart legend; event list filterable by chain, market,
  collateral, debt and amount; "Wallets Eligible For Liquidation" 17 positions, the ten shown owing $2.33 to $71.31 with
  collateral of $0.00 or under $0.01. A V4 liquidations page exists too. Start date of the totals: not stated.
- DeFi Explore, https://defiexplore.com/aavev4/liquidations/, 11 Dec: 865 liquidations, $27.75M seized, $26.54M repaid,
  543 users. Ethereum only (its FAQ, 5 Dec). No Aave V3 liquidation list found.
- DefiLlama, https://defillama.com/liquidations/aave-v3, 11 Dec: "Liquidations need a subscription". Tabs include Aave V3
  and Morpho Blue. Price not stated.
- Dune search for "aave liquidations", 5 Dec: 20 community dashboards on the first page, most marked three months old; of
  the four opened one covers Aave V2 only, two flagged results older than 7 days.
- Aave: no liquidation list on aave.com, insights.aave.com or aave.com/pro (5 Dec; app.aave.com and pro.aave.com were not
  used with a wallet). History article dated 6 Feb 2026: https://aave.com/blog/historical-liquidations.
- Chaos Labs: community.chaoslabs.xyz and aave.chaoslabs.xyz did not resolve on 5 Dec.
- Coinglass, https://www.coinglass.com/liquidations/AAVE, 5 Dec: long and short futures data on the AAVE token.
- Etherscan Events tab: latest 25 events, a box labelled for block number or topic 0 (seen 5 Dec; the filter itself was
  not submitted). Blockscout returned decoded `LiquidationCall` logs for the same topic.
- Morpho: GraphQL interface lists liquidations in raw units and carries a removal date of 31 Jan 2027 (5 Dec).
- Cointelegraph, 4 Dec, citing Bitquery: about $101M of cbBTC collateral liquidated on Morpho on Base on 3 Dec.

## 4. From the LlamaRisk report

https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674, published 5 Dec 2026 12:36, read 11
Dec: median time from crossing a health factor of 1 to liquidation 12 seconds; Ethereum Core 91% of V3 volume.
