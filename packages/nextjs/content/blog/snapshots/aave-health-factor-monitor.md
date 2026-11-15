# Data snapshot: aave-health-factor-monitor

Every tool fact, store figure and on-chain read in `content/blog/aave-health-factor-monitor.mdx`, read or opened on
2026-11-15 (08:47 to 18:40 UTC). All times are UTC. Raw page copies and outputs were kept outside the repo. Individuals
are deliberately not named. The research notes, with the source after each fact, follow.

How to read this note:

- Every fact carries the URL it came from.
- "Not stated" = the pages that were read do not say it. "Unconfirmed" = the page could not be opened or the point
  could not be checked that day.
- "Checked by me today" = one of 10 extra checks made at 18:38 UTC: 5 read-only `cast` calls on
  `https://ethereum-rpc.publicnode.com` and 5 `curl` fetches of Zerion and Zapper pages.
- "Browser read" = the live page was opened in a browser with no wallet connected and its text read.
- "Source code" = read from the tool's public GitHub repository, not seen in the running product.
- "The run" is the research session of that day.
- Quoted page text has its long dashes replaced by commas or colons.

Sites that blocked the run: `etherscan.io` (HTTP 403, Cloudflare check, curl and browser), `app.zerion.io` (Cloudflare
check, 403), `zapper.xyz` (403, curl and browser), `defillama.com/liquidations` (403), `theblock.co` (403),
`community.chaoslabs.xyz` (no connection), `blog.instadapp.io` (522). Pages that returned 404: `nansen.ai/portfolio`,
`nansen.ai/products/portfolio`, `nansen.ai/portfolio-tracker`, `octav.fi/pricing`, `zerion.io/blog/aave-portfolio-tracker/`,
`support.rabby.io/hc/en-us`, `info.etherscan.com/how-to-read-and-write-contract/`, the Zapper App Store page.

The test address used throughout is a public borrower the run picked from recent `Borrow` events on the Ethereum Core
Pool: `0x08a942052cd5711cc1a5d9527dea57aa00c0f858`.

---

## 1. What Aave itself says about monitoring

- "Regular monitoring of this metric is essential, as it fluctuates with the value of both collateral and borrowed
  assets." Source: https://aave.com/help/borrowing/liquidations
- Same page, tools list: "Tools for Managing Health Factor (Use at your own risk): Simulate health factor changes: DeFi
  Simulator. Auto-repay borrow position: DeFi Saver". The links point to `https://defisim.xyz/` and
  `https://app.defisaver.com/aave` (or `https://defisaver.com/`). Source: https://aave.com/help/borrowing/liquidations
  and https://aave.com/faq (link targets extracted from the page HTML)
- "Step 5: Monitor Health Factor. Regularly monitor your health factor from the 'Dashboard' to verify that your
  collateral remains sufficient." Source: https://aave.com/help/borrowing/borrow-tokens
- "Also, it's important to monitor your health factor and keep it high to avoid a liquidation. Keeping your health
  factor over 2, for example, gives you more of a margin to avoid a liquidation." Source: https://aave.com/faq
- On liquidation price: "liquidation price is not a single point, it is a curve of combinations." Source:
  https://aave.com/faq
- "There is no universally 'safe' health factor". Source: https://aave.com/help/borrowing/liquidations
- Notifications: Not stated. A search of the text of five Aave pages for "notif", "alert", "e-mail", "telegram" and
  "push notification" found 0 matches on each: https://aave.com/help/borrowing/liquidations,
  https://aave.com/help/borrowing/borrow-tokens, https://aave.com/faq, https://aave.com/pro, https://aave.com/help.
  So there is no sentence to quote: Aave's pages tell you to monitor, and say nothing about Aave sending a message.
- The "Push" item in the aave.com navigation links to `https://www.push.co/`. Source: https://aave.com/pro (link list
  in the page HTML). What push.co is: Unconfirmed today (not opened in this run).

## 2. Aave app (app.aave.com)

| Question                               | Finding                                                                                                                                                                                                                                                                                                                                                  | Source                                                                                                                                                                                                        |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shows Aave V3 borrow positions         | Yes. Dashboard has "Your Supplies", "Your borrows", "Borrow power used", "Assets to borrow"                                                                                                                                                                                                                                                              | Browser read of https://app.aave.com/dashboard/                                                                                                                                                               |
| Shows the health factor                | Yes, labelled "Health factor", with a "Risk details" button. For the test address it showed 1.86 (the chain returned 1.8589 at block 26419304, see section 12)                                                                                                                                                                                           | Browser read of https://app.aave.com/dashboard/                                                                                                                                                               |
| Other ratios                           | "Risk details" opens "Liquidation risk parameters": health factor against a "1.00 Liquidation value" marker, and "Current LTV" (45.09%) against "MAX 81.00%" and "Liquidation threshold 84.25%"                                                                                                                                                          | Screenshot of the dialog on https://app.aave.com/dashboard/; text also in https://github.com/aave/interface/blob/main/src/modules/dashboard/LiquidationRiskParametresModal/LiquidationRiskParametresModal.tsx |
| Liquidation price                      | Not shown in the dashboard text or in the "Liquidation risk parameters" dialog                                                                                                                                                                                                                                                                           | Same two sources                                                                                                                                                                                              |
| Aave V4                                | The market selector lists "Aave Pro V4" under Ethereum, plus "Avalanche V4" and "Arc V4". Whether these open inside app.aave.com or send you to pro.aave.com: Unconfirmed                                                                                                                                                                                | Browser read of the market selector on https://app.aave.com/dashboard/                                                                                                                                        |
| Morpho                                 | Not stated (Aave's own interface)                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                               |
| Networks                               | Market selector as read: Ethereum (Core, Prime, Aave Horizon, Aave Pro V4); L1 networks (Plasma, Avalanche, BNB Chain, Gnosis, Aptos, Monad, Avalanche V4, Arc V4); L2 networks (Base, Arbitrum, Mantle, Ink, X Layer, Polygon, Linea, OP, MegaETH, Celo); plus "Show legacy markets". One market is shown at a time, each with its own health factor    | Browser read of https://app.aave.com/dashboard/                                                                                                                                                               |
| Look up any address without connecting | Yes. With no wallet the dashboard says "No Wallet Connected. Connect your wallet to see your supplies, borrowings, and open positions." The header menu has "Watch Wallet"; its field reads "Enter ethereum address or ENS name". The run typed the test address and got the full dashboard, health factor included, with no wallet                      | Browser read of https://app.aave.com/dashboard/                                                                                                                                                               |
| How read-only mode is described        | "Watch a wallet balance in read-only mode"; "Read-only mode allows to see address positions in Aave, but you won't be able to perform transactions."; the address is kept in the browser's local storage; a "Remove watched address" button clears it                                                                                                    | https://github.com/aave/interface/blob/main/src/components/WalletConnection/ReadOnlyModal.tsx and https://github.com/aave/interface/blob/main/src/components/infoTooltips/ReadOnlyModeTooltip.tsx             |
| Platforms                              | Web app. Open source: "An open source interface for the decentralized liquidity protocol Aave", repository last pushed 13 Nov 2026                                                                                                                                                                                                                       | https://app.aave.com/ and https://github.com/aave/interface (GitHub API)                                                                                                                                      |
| Notifications about health factor      | Not stated. No notification feature in the pages read; a search of the repository's file list for "notif", "alert", "email" and "subscribe" returns only `src/components/icons/AlertIcons.tsx` and `src/layouts/TopBarNotify.tsx` (a layout file). Icons named `public/icons/healthFactor/HAL.svg` are still in the tree; what uses them was not checked | https://github.com/aave/interface (file tree)                                                                                                                                                                 |
| Cost                                   | Not stated                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                               |

Extra details from the same reads:

- The health factor shown for the test address at about 09:16 UTC was 1.86, with net worth $85.45K and supplies of
  63.35 ETH ($116.10K) and 0.5994075 WBTC ($39,521.99). Source: browser read of https://app.aave.com/dashboard/
- Aave's help page describes the same place: "navigate to the 'Dashboard' and locate the 'Assets to Borrow' table ...
  along with key parameters such as available amount, interest rates, and your health factor." Source:
  https://aave.com/help/borrowing/borrow-tokens
- Aave's API docs: "The health factor is null unless the user has at least one active borrow." Source:
  https://aave.com/docs/aave-v3/markets/positions

## 3. Aave Pro (pro.aave.com, Aave V4)

| Question                               | Finding                                                                                                                                                                                                                                                                                                                                                               | Source                                                                               |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| What it is                             | The interface for Aave V4: "Aave V4 organizes lending into eleven markets, grouped under three Hubs."                                                                                                                                                                                                                                                                 | https://aave.com/pro                                                                 |
| Shows the health factor                | Yes, one per market: "Real-Time Health Factor. Monitor position health across every market in real time. Each market maintains its own health factor."                                                                                                                                                                                                                | https://aave.com/pro                                                                 |
| Labels in the app                      | "Health Factor": "A ratio of your total collateral value to total debt. Below 1.0, your position can be liquidated."; "Lowest Health Factor"; "Risk premium"                                                                                                                                                                                                          | JavaScript files served by https://pro.aave.com/ (strings), and https://aave.com/pro |
| Liquidation price                      | A "Liquidation Price" label exists: "Collateral asset price in USD at which your position may be liquidated". Seen in the app's code only, not on a live position                                                                                                                                                                                                     | JavaScript files served by https://pro.aave.com/                                     |
| Aave V3                                | No. The sidebar links out to app.aave.com ("Access Aave V3")                                                                                                                                                                                                                                                                                                          | Screenshot and link list of https://pro.aave.com/                                    |
| Morpho                                 | Not stated                                                                                                                                                                                                                                                                                                                                                            |                                                                                      |
| Networks                               | Chains named on the Earn page as read: Ethereum, Avalanche, Base, Arc. A full list: Not stated                                                                                                                                                                                                                                                                        | Browser read of https://pro.aave.com/                                                |
| Look up any address without connecting | The code contains a watch mode: "Watch any Ethereum address to track positions, transactions, and protocol activity in read-only mode. You won't be able to perform transactions.", an "Add Address" menu item under "Watch address", and "You're in watch-only mode". The run could not open that menu in the live page, so it was not exercised: Unconfirmed in use | JavaScript files served by https://pro.aave.com/                                     |
| Platforms                              | Web                                                                                                                                                                                                                                                                                                                                                                   | https://pro.aave.com/                                                                |
| Notifications                          | Not stated. 0 matches for "push notification", "email alert", "Get notified", "notify me" and "Telegram" in the 48 JavaScript files the page loads                                                                                                                                                                                                                    | JavaScript files served by https://pro.aave.com/                                     |
| Cost                                   | Not stated                                                                                                                                                                                                                                                                                                                                                            |                                                                                      |

## 4. Official Aave mobile app ("Aave App")

- It is a savings app, not a position tracker: "Aave App is a savings app designed to help you earn up to 6.25% per
  year". Source: https://aave.com/app
- Availability: "Early Access on iOS", "Join Android & Web Waitlist". No App Store or Google Play link is in the page
  HTML. Source: https://aave.com/app
- Borrow positions, health factor, liquidation price, notifications: Not stated. The page text mentions borrowers only
  to explain where the yield comes from; "health", "notif", "alert" and "liquidat" do not appear. Source:
  https://aave.com/app
- "Stablecoin Wallet ... Add and withdraw Stablecoins on Arbitrum." Source: https://aave.com/app
- Cost of the app: Not stated.

## 5. DeBank

| Question                               | Finding                                                                                                                                                                                                                            | Source                                                                                                                        |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Shows Aave V3 borrow positions         | Yes. The test address's profile showed "Aave V3 $82,815, Lending", with "Supplied" (65.3482 WETH, 0.5994 WBTC) and "Borrowed" (73,826.6275 USDT)                                                                                   | Browser read of https://debank.com/profile/0x08a942052cd5711cc1a5d9527dea57aa00c0f858                                         |
| Shows the health factor                | Yes, under the name "Health Rate": 1.79 on the profile ("Data updated 22 secs ago"). A chain read made right after (block 26421187, 15:05:59 UTC) returned 1.7901                                                                  | Same profile page; chain read in section 12                                                                                   |
| What "Health Rate" is                  | DeBank's API docs: "health_rate - health factor"                                                                                                                                                                                   | https://docs.cloud.debank.com/en/readme/api-models/portfolioitemobject                                                        |
| Liquidation price                      | Not shown in the profile text read (only Health Rate, Supplied, Borrowed)                                                                                                                                                          | Same profile page                                                                                                             |
| Aave V4                                | Yes. A second address showed "Aave V4 $45,328, Lending, Health Rate 1.71" (the chain returned 1.7032 for that address on the Ethereum Main Spoke earlier in the day, block 26419304). The protocol list has four "Aave V4" entries | Browser read of https://debank.com/profile/0x579bb00ca6145346c623c487ecea3eee11fc17d3 and https://debank.com/protocols?q=aave |
| Morpho                                 | Listed as a protocol with a "Lending" pool type on many chains. Whether a Morpho borrow shows a Health Rate: Unconfirmed (no Morpho borrower profile was opened)                                                                   | Browser read of https://debank.com/protocols?q=morpho                                                                         |
| Networks                               | iOS listing: "across all EVM chains". A number: Not stated                                                                                                                                                                         | https://apps.apple.com/us/app/debank-crypto-defi-portfolio/id1621278377                                                       |
| Look up any address without connecting | Yes. The profile URL opened with no wallet; the header has "Search address / memo / Web3 ID" next to "Connect Wallet"                                                                                                              | Browser read of the profile and of https://debank.com/protocols?q=aave                                                        |
| Platforms                              | Web and an iOS app (version 1.6.13, 25 Aug). Android app and browser extension: Unconfirmed (not checked)                                                                                                                          | https://debank.com/ and the App Store page above                                                                              |
| Notifications about health factor      | Not stated. The App Store version history only says "support new type notification" (version 1.5.58)                                                                                                                               | App Store page above                                                                                                          |
| Cost                                   | The profile was readable without paying. App Store: "Free · In-App Purchases". A price list: Not stated                                                                                                                            | Same sources                                                                                                                  |

## 6. Zerion

The app itself could not be read: `https://app.zerion.io/<address>/overview` returned a Cloudflare "Performing security
verification" page (HTTP 403). Everything below is from Zerion's own marketing, help and developer pages.

| Question                               | Finding                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Source                                                                                                                                                                       |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shows lending and borrow positions     | Yes in general: it "finds your LPs, staked assets, lending positions, debts, and rewards" across "4,500+ protocols and 67 chains". Aave is not named on the pages read                                                                                                                                                                                                                                                                                                                                                                      | https://zerion.io/defi-portfolio-tracker                                                                                                                                     |
| Shows the health factor                | Not stated. "health" appears 0 times on the DeFi tracker page; a help-centre search for "health factor" returns one unrelated article ("Price Impact, Slippage, and Liquidity, Explained Simply"); a help-centre search for "aave" returns one article link, about connecting to dapps (checked by me today). Zerion's API has no such field: in its DeBank migration guide, "`detail.health_rate` (lending health factor): No direct equivalent. Derive from supplied vs borrowed `value`." (checked by me today). In the app: Unconfirmed | https://zerion.io/defi-portfolio-tracker, https://help.zerion.io/en/?q=health+factor, https://help.zerion.io/en/?q=aave, https://developers.zerion.io/migrate-from-debank.md |
| Liquidation price                      | Not stated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                              |
| Aave V4                                | Not stated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                              |
| Morpho                                 | Yes: "Expand the Morpho group to see supplied and borrowed legs." The same article explains Morpho's health factor formula but does not say Zerion displays it                                                                                                                                                                                                                                                                                                                                                                              | https://zerion.io/blog/guide-to-morpho-deposits-and-loans-how-to-track-them/ (published 25 Aug 2026, updated 29 Sep 2026)                                                    |
| Networks                               | "67 chains"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | https://zerion.io/defi-portfolio-tracker                                                                                                                                     |
| Look up any address without connecting | Yes: "Connect your wallet, or add any address as watch-only"; "Watch-only tracking works even without connecting the wallet."                                                                                                                                                                                                                                                                                                                                                                                                               | https://zerion.io/defi-portfolio-tracker and the Morpho guide above                                                                                                          |
| Platforms                              | "the mobile apps, the browser extension, and the web app all show the same positions"; "Browser extension for Chrome, Brave, Arc, and Firefox"; "Web app"                                                                                                                                                                                                                                                                                                                                                                                   | https://zerion.io/defi-portfolio-tracker                                                                                                                                     |
| Notifications                          | "iOS and Android with alerts on position changes". A health factor or liquidation risk alert: Not stated                                                                                                                                                                                                                                                                                                                                                                                                                                    | https://zerion.io/defi-portfolio-tracker                                                                                                                                     |
| Cost                                   | "Most of it is free. Zerion Premium adds PnL for any token position, plus alerts and feed customization." Premium is "$99 / year", "One wallet. No automatic renewal." The Premium page itself lists fee discounts, P&L and early access, and does not list alerts                                                                                                                                                                                                                                                                          | https://zerion.io/defi-portfolio-tracker (FAQ data in the page) and https://zerion.io/premium                                                                                |

## 7. Zapper

- Shut down. Zerion's developer docs: "Zapper wound down all of its services on August 3, 2026, including the GraphQL
  API at build.zapper.xyz." Source: https://developers.zerion.io/migrate-from-zapper.md (checked by me today)
- Press report read by the run: the platform "will go dark on August 3, 2026"; the shutdown was announced on 8 July 2026. Source: https://cryptobriefing.com/zapper-shuts-down-defi-dashboard-2026/
- Zapper's own site: Unconfirmed. `https://zapper.xyz/` returned HTTP 403 with a Cloudflare "Just a moment..." page to
  curl and to the browser in the run, and again to curl at 18:38 UTC (checked by me today).
  `https://protocol.zapper.xyz/` also 403. The App Store page
  `https://apps.apple.com/us/app/zapper-wallet-tracker/id1558401558` returned 404.
- All other columns (health factor, liquidation price, V4, Morpho, networks, lookup, cost): Unconfirmed, and moot if
  the service is gone.

## 8. Rabby wallet

Rabby's website is a JavaScript shell and its help centre URL returned 404, so the product facts below come from the
store listings and from Rabby's public source code.

| Question                               | Finding                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Source                                                                                                                                                                                                                                                               |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shows lending positions                | Yes. The extension's portfolio has a "Lending" template that lists "SUPPLIED", "BORROWED" and "REWARDS" tokens per protocol. Seen in source code, not in a running wallet                                                                                                                                                                                                                                                                                                                                                                                                                                              | https://github.com/RabbyHub/Rabby/blob/develop/src/ui/views/CommonPopup/AssetList/ProtocolTemplates/Lending.tsx                                                                                                                                                      |
| Shows the health factor                | Yes, labelled "Health Rate" (the field is `health_rate`, the same name as in DeBank's API). Shown with two decimals, or ">10" above 10. Tooltip: "Your assets will be liquidated if the health factor is less than or equal to 1"                                                                                                                                                                                                                                                                                                                                                                                      | Same file, and https://github.com/RabbyHub/Rabby/blob/develop/src/ui/views/DesktopProfile/components/TokensTabPane/Protocols/template/Lending.tsx                                                                                                                    |
| Flags a low health factor              | By colour only: red below 1.1, orange below 1.2, normal text otherwise (desktop profile view). Source code                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Second file above                                                                                                                                                                                                                                                    |
| Mobile app                             | The mobile app has its own Lending screens with Aave icons and a market list of 23 Aave V3 markets (Core, Prime, Base, Arbitrum, Avalanche, Linea, Sonic, OP, Horizon RWA, Plasma, Polygon, Ink, MegaETH, X Layer, Mantle, Gnosis, BNB Chain, Scroll, ZKsync among them). The home screen shows the health factor when it is above 0 and below 3, otherwise net worth. Colours: 3 or more green, below 1.1 red, yellow between. A risk checkbox appears when an action would leave the health factor below 1.5. Strings: "Health factor", "If goes below 1, the liquidation might be triggered.", "Risky". Source code | https://github.com/RabbyHub/rabby-mobile (files `apps/mobile/src/screens/Home/components/LendingHF.tsx`, `apps/mobile/src/screens/Lending/utils/constant.ts`, `apps/mobile/src/screens/Lending/config/market.ts`, `apps/mobile/src/assets/locales/en/messages.json`) |
| Liquidation price                      | Not found for lending. Every "liquidation price" string in the mobile app's English file belongs to perpetuals trading                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | `apps/mobile/src/assets/locales/en/messages.json` in https://github.com/RabbyHub/rabby-mobile                                                                                                                                                                        |
| Aave V4                                | Not stated. The mobile market list contains V3 markets only                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | `market.ts` above                                                                                                                                                                                                                                                    |
| Morpho                                 | Unconfirmed (not checked)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                      |
| Networks                               | iOS listing: "Track portfolio across all EVM chains in one place". A number: Not stated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | https://apps.apple.com/us/app/rabby-wallet-crypto-evm/id6474381673                                                                                                                                                                                                   |
| Look up any address without connecting | The extension supports watch-only addresses ("Watch-only Address", "Add Watch-only Address", "You cannot sign transactions with a watch-only address."). Whether the lending view and Health Rate appear for a watch-only address: Unconfirmed                                                                                                                                                                                                                                                                                                                                                                         | https://github.com/RabbyHub/Rabby/blob/develop/_raw/locales/en/messages.json                                                                                                                                                                                         |
| Platforms                              | Chrome extension (800,000 users, version 0.94.16, updated 13 Nov 2026); iOS app (version 0.6.99); the mobile repository describes "iOS & Android"                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | https://chromewebstore.google.com/detail/rabby-wallet/acmacodkjbdgmoleebolmdjonilkdbch, the App Store page above, https://github.com/RabbyHub/rabby-mobile                                                                                                           |
| Notifications about health factor      | Not stated. The store listings do not mention lending or health factor. The mobile strings the run searched contain "Txn notifications (Beta)" and a notification permission prompt, and no health factor alert. The last 30 extension release notes contain no line about lending, Aave or health                                                                                                                                                                                                                                                                                                                     | Store pages above; `messages.json` above; https://api.github.com/repos/RabbyHub/Rabby/releases?per_page=30                                                                                                                                                           |
| Cost                                   | iOS: "Free · In-App Purchases". Extension price: Not stated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | App Store page above                                                                                                                                                                                                                                                 |

Both the Rabby and the DeBank iOS apps list the same developer company. Source: the two App Store pages above.

## 9. DeFi Saver

| Question                       | Finding                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Source                                                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Shows Aave V3 borrow positions | Yes, in its Aave v3 dashboard                                                                                                                                                                                                                                                                                                                                                                                                                                            | https://help.defisaver.com/protocols/aave-v3/dashboard-and-use-case.md                                                                                       |
| Which ratio                    | Three, and "You'll be able to choose the 'risk ratio' that you'd like to view." Health Ratio: "Aave's indicator of the position's overall health. Once it reaches 1, the position is liquidated." = (collateral value x liquidation factor) / debt value. Collateral Ratio = (collateral / debt) x 100. Safety Ratio = ((collateral in dollars x collateral factor) / debt in dollars) x 100, "a measure of how far you are from liquidation, expressed as a percentage" | https://help.defisaver.com/features/defi-saver-dashboard/health-safety-and-collateral-ratio.md and the dashboard page above                                  |
| Liquidation price              | Yes, with one exception: "If you have multiple tokens as collateral, DeFi Saver does not show the Liquidation Price ... However, your Safety/Health Ratio will remain visible". The "Details" tab also shows "Liquidation ratio" and "Borrow power used"                                                                                                                                                                                                                 | https://help.defisaver.com/general/troubleshooting/i-cant-see-the-liquidation-price-for-my-position.md and the dashboard page above                          |
| Aave V4                        | Yes, a separate dashboard ("Aave V4 exists separately on the left-hand sidebar"). Metrics listed: Net APY, Liquidation Price, Net Balance, Borrow power used                                                                                                                                                                                                                                                                                                             | https://help.defisaver.com/protocols/aave-v4/dashboard-and-ui.md                                                                                             |
| Morpho                         | Yes: "You'll be able to see the Collateral Ratio of your position", and a "Details" tab with "Liquidation limit and Borrow power used". Morpho is supported on Ethereum, Arbitrum and Base                                                                                                                                                                                                                                                                               | https://help.defisaver.com/protocols/morpho/dashboard-and-use-case.md and https://help.defisaver.com/general/compatibility/supported-chains-and-protocols.md |
| Networks                       | "DeFi Saver currently supports 6 Chains": Ethereum, Arbitrum, Optimism, Base, Linea, Plasma. Aave v3 on all six                                                                                                                                                                                                                                                                                                                                                          | https://help.defisaver.com/general/compatibility/supported-chains-and-protocols.md                                                                           |
| Look up any address            | In the app, a "Track" button: "Click on your account in the header of the page", "Click the 'Track' button", "Enter the address you'd like to track and click 'Connect'". The help page documents this under simulating "an account you're not an owner of"; whether Track works with no wallet connected at all: Unconfirmed. Without any wallet, use DeFi Explore (section 11)                                                                                         | https://help.defisaver.com/features/simulation-mode/can-i-simulate-my-own-account.md                                                                         |
| Simulation Mode                | "a sandboxed environment" with "a temporary account with 100 ETH"; it forks Ethereum, Arbitrum or Optimism; "Asset prices will also remain frozen at values they had when the simulation was started." So it is for trying actions, not for watching a live position                                                                                                                                                                                                     | https://help.defisaver.com/features/simulation-mode.md                                                                                                       |
| Platforms                      | Web app (`app.defisaver.com`), with a mobile layout mentioned ("the navigation menu on mobile"). Native mobile app: Not stated. A Telegram bot shows your positions                                                                                                                                                                                                                                                                                                      | Simulation page above; https://help.defisaver.com/features/notify/telegram-bot-for-monitoring-your-position.md                                               |
| Notifications                  | Yes ("Notify"): "receive notifications when a configured threshold ratio is reached". Channels: "in- app, Telegram, Email and Blockscan chat". "currently available on Ethereum Mainnet, Arbitrum, Base and Optimism". The Telegram bot offers "health-factor alerts" and needs you to connect a wallet and authenticate on DeFi Saver                                                                                                                                   | https://help.defisaver.com/features/notify.md, https://help.defisaver.com/features/notify/how-do-i-set-up-notify.md, the Telegram page above                 |
| Cost                           | "Simply holding any positions open through DeFi Saver incurs no fees of any kind". Standard actions: no fee. Swaps inside advanced actions: 0.01%, 0.10% or 0.25%; automated adjustments add 0.05%. A price for Notify: Not stated                                                                                                                                                                                                                                       | https://help.defisaver.com/general/what-is-defi-saver/defi-saver-fees.md                                                                                     |

## 10. Instadapp and Fluid

- Instadapp Pro's Aave v3 page still loads: title "Aave v3 | Instadapp", network "Mainnet", a "Connect" button, and
  empty fields "Lend", "Borrowed", "net APY", "D / C (%)", "Liquidation (ETH)". Source: browser read of
  https://defi.instadapp.io/aave-v3
- Ratio shown on that page: "D / C (%)" (debt to collateral). The words "health", "track", "read-only" and "watch" do
  not appear in the page text with no wallet connected. Source: browser read of https://defi.instadapp.io/aave-v3
- DeFi Saver's comparison page says: "On Instadapp, you'll find the D/C (Debt/Collateral ratio) and the Health Factor
  as the two main risk metrics" and "Both apps show the Liquidation price". It also says Instadapp PRO's automation
  options "are currently being deprecated". This is a competitor's description. Source:
  https://help.defisaver.com/instadapp/dashboard-comparison.md
- Positions live in a DSA (DeFi Smart Account): "Instadapp shows the balance of your DSA ... and not your main
  wallet", and an "Import" option moves a position into a DSA. So a loan held directly by a normal wallet would need
  importing before Instadapp manages it. Source: https://help.defisaver.com/instadapp/dashboard-comparison.md
- Look up any address without connecting: no such option found on the page read. Health factor shown after
  connecting: Unconfirmed (no wallet was connected).
- Instadapp's own guide on "Protection Automation" uses a "Triggering Health Factor" and a "Target Health Factor",
  says it "is only available for AAVE v.3 on the Polygon and Avalanche Networks", and is marked "Last updated 3 years
  ago". Source: https://guides.instadapp.io/features/protection-automation
- Aave V4, Morpho, mobile app, notifications, cost: Not stated on the pages read.
- Fluid: `https://fluid.io/` is titled "The Liquidity Layer For All Finance" and its HTML contains the word "aave" 0
  times. An Aave view on Fluid: none found. Source: https://fluid.io/
- Instadapp's home page lists four apps: Instadapp Pro, Instadapp Lite, Avocado, Fluid. Source: https://instadapp.io/

## 11. Other trackers the run checked

### DeFi Explore (defiexplore.com, by the DeFi Saver team)

- What it is: "a tool that lets you research Aave V3 positions in detail, including the option to simulate prices of
  assets in your borrow position to see how they affect your position's health." Source:
  https://help.defisaver.com/features/defi-explore/aave-defi-explore.md
- Any address, no wallet: "Select the desired market and enter your wallet address to find your Aave V3 position."
  The run opened the positions list with no wallet connected. Source: https://defiexplore.com/aavev3 and browser read
  of https://defiexplore.com/aavev3/positions/core
- Ratio shown: "Health Ratio" (a column in the positions list; the position page shows "Safety/Health ratio",
  "Liquidation ratio/limit", "Borrow limit", "Borrow power used", "Net APY" and a position history with CSV export).
  Source: browser read of https://defiexplore.com/aavev3/positions/core and the help page above
- Liquidation price: a "Price Simulator" ("Simulate price changes") recalculates the position at a price you type. A
  liquidation price field as such: Not stated. Source: the help page above
- Networks for Aave V3: "6 networks: Ethereum Mainnet, Arbitrum, Optimism, Base, Linea, and Plasma". The home page
  lists seven markets (Core, Prime, Arbitrum, OP, Base, Linea, Plasma) with position counts, for example 78,907 on
  Core. Source: https://defiexplore.com/aavev3 (text and browser read)
- Aave V4: a separate tool at `https://defiexplore.com/aavev4/`, "currently only available for Ethereum Mainnet", with
  positions, a price simulator and a list of all V4 liquidations. Source:
  https://help.defisaver.com/features/defi-explore/aave-v4-defi-explore.md. Note: the FAQ text on
  `https://defiexplore.com/aavev3` still says "Aave V4 positions will be supported after protocol launch", which
  contradicts the help page and the "Aave V4" link in the site's own navigation.
- Morpho: Not offered. DeFi Explore covers "Aave V3, Aave V4, Maker, Liquity V1, Liquity V2" (the site navigation
  also shows Spark). Source: https://help.defisaver.com/features/defi-explore.md and https://defiexplore.com/aavev3
- Platforms: web. Notifications: Not stated. Cost: Not stated.

### DeFi Simulator (defisim.xyz), the tool Aave's help page links to

- "Paste any wallet address to load its live Aave position, then drag the supplied and borrowed amounts, or the
  asset prices, to see exactly where the position gets liquidated. Nothing is connected and nothing is signed: the
  simulator only reads public on-chain data." Source: https://defisim.xyz/
- Shows the health factor and a liquidation price: page title "Aave Liquidation Price & Health Factor Calculator".
  For several collaterals it "handles that case by solving for the collateral prices that bring the health factor to
  1.0 while holding the rest of the position fixed." Source: https://defisim.xyz/
- Markets in its list: Ethereum, Arbitrum, Optimism, Base, Polygon, Avalanche, BNB Chain, Monad, Plasma and MegaETH on
  V3, and ten Ethereum V4 markets (Main, Lido, EtherFi, Kelp, Lombard BTC, Gold, Forex, Bluechip, Ethena, Ethena
  Correlated). Source: https://defisim.xyz/
- Warning on the page: "This Aave debt simulator and liquidation calculator is experimental." Source:
  https://defisim.xyz/
- Morpho, notifications, cost: Not stated. Platform: web.

### Octav

- Octav's blog argues the health factor belongs in portfolio data ("Health factor: Below 1, the position is
  liquidatable") and tells readers to check "Is the health factor available anywhere in the response?" Source:
  https://octav.fi/blog/tracking-aave-positions.md (published 16 Apr 2026)
- A second post shows an AI assistant, connected through Octav's MCP server, answering with "Health factor 4.54" for
  an Aave V3 position, after the prompt "Flag anything below 1.35". That is an agent you set up yourself, not an app
  screen. Source: https://octav.fi/blog/ai-agent-portfolio-alerts.md (published 7 Aug 2026)
- Octav's API reference for `/v1/portfolio` contains the word "health" 0 times, and so does its docs index. Source:
  https://docs.octav.fi/api/endpoints/portfolio.md and https://docs.octav.fi/llms.txt
- Whether the Octav app shows an Aave health factor: Unconfirmed.
- Networks: "65+ blockchain networks". Source: https://docs.octav.fi/llms.txt
- Cost: "Free $0 ... Portfolio Tracking, All Blockchain Included"; "Lite $149 / year ... Per Address". Source:
  https://octav.fi/
- Liquidation price, V4, Morpho, any-address lookup in the app, notifications: Not stated.

### Nansen

- Nansen's API docs say the DeFi holdings endpoint returns "`borrows`: Borrowed assets with debt ratios and health
  factors", and give "aave-v3-ethereum" as an example protocol name. Source: https://docs.nansen.ai/api/portfolio.md
- Home page: "Watch any wallet or your own portfolio move in real time." Source: https://www.nansen.ai/
- Whether the Nansen Portfolio app shows the health factor: Unconfirmed. The three product URLs tried returned 404
  and the app was not opened.
- Everything else (liquidation price, V4, Morpho, networks, notifications, cost): Not stated.

## 12. Browser extensions

### Aave Monitor

| Question               | Finding                                                                                                                                                                                                                                                            | Source                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Store data             | 156 users; rating 4.0 from 3 ratings; version 2.11.1; updated 24 February 2026; offered by No Trust Verify; size 295KiB                                                                                                                                            | https://chromewebstore.google.com/detail/aave-monitor/ccifbkellmfcbdngdnjimmfkclagbdii    |
| What it shows          | "total collateral, total debt, available borrows, liquidation threshold, LTV, and health factor", which are the six fields of `getUserAccountData`. The developer's forum post says so: "we only fetch data onchain using getUserAccountData() function from Aave" | Store page above; https://governance.aave.com/t/aave-monitor-browser-extension/21223.json |
| Health factor itself   | Yes. A starred address's health factor sits on the toolbar badge: "Green: Healthy (> 2), Orange: Warning (1 - 2), Red: Danger (< 1)", "ND" for no debt, and thresholds can be personalised                                                                         | Store page above                                                                          |
| Liquidation price      | Not stated                                                                                                                                                                                                                                                         |                                                                                           |
| Aave V4                | Not stated                                                                                                                                                                                                                                                         |                                                                                           |
| Morpho                 | Not stated                                                                                                                                                                                                                                                         |                                                                                           |
| Networks               | "Monitor your accounts across multiple Aave markets"; the forum thread says it "now supports all Aave Markets" (8 Mar 2025) and later added Celo and Plasma (2.9.0), Soneium and Ink (2.9.1), Mantle and MegaETH (2.11.1). A custom RPC per address since 2.10.0   | Store page and forum thread above                                                         |
| Any address, no wallet | Yes: "Add Address: Enter an address to monitor its data"; "No wallet connect, no signing whatsoever"                                                                                                                                                               | Store page and forum thread above                                                         |
| Platforms              | Browser extension, "Available on Chrome and Firefox"; popup or side panel on Chrome and Brave. The developer points phone users to iOS widgets in a blog post (not opened in this run)                                                                             | Forum thread above                                                                        |
| Notifications          | "Badge Notifications": a visual badge on the toolbar icon only. Desktop or push notifications: Not stated                                                                                                                                                          | Store page above                                                                          |
| Cost                   | Not stated on the store page (no price shown)                                                                                                                                                                                                                      |                                                                                           |

### Aave DeFi Watcher

| Question               | Finding                                                                                                                                                                                                                                                               | Source                                                                                      |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Store data             | 16 users; rating 3.3 from 12 ratings; version 1.0.0; updated 27 July 2026; size 57.66KiB; site `aavewatcher.com`                                                                                                                                                      | https://chromewebstore.google.com/detail/aave-defi-watcher/cpglkdkkmocpbbndolclhdmghjdcngdj |
| What it shows          | "Monitor health factor, collateral, and debt across your wallets"; per position: collateral, debt, available to borrow, borrow power used, health factor, and a line such as "Can drop 30% before liquidation"; a health factor history sparkline; a portfolio rollup | https://aavewatcher.com/                                                                    |
| Health factor itself   | Yes: "Real-time Health Factor tracking", "Star one wallet to show its HF on the toolbar badge"                                                                                                                                                                        | Store page and site above                                                                   |
| Liquidation price      | Not stated as a price. It shows the percentage drop before liquidation (sample screen on its site)                                                                                                                                                                    | https://aavewatcher.com/                                                                    |
| Aave V4                | "Supports Aave V3 and V4 markets". V4 is the Main Spoke on Ethereum only: "This extension tracks the Main Spoke (the general-purpose market)." Also Aave V2                                                                                                           | Store page and site above                                                                   |
| Morpho                 | Not stated                                                                                                                                                                                                                                                            |                                                                                             |
| Networks               | "Six chains, three protocol versions": Ethereum, Arbitrum, Optimism, Polygon, Base, Avalanche                                                                                                                                                                         | https://aavewatcher.com/                                                                    |
| Any address, no wallet | Yes: "No wallet connection. No account. Just paste an address and go."                                                                                                                                                                                                | https://aavewatcher.com/                                                                    |
| Platforms              | Chrome extension, popup and side panel                                                                                                                                                                                                                                | https://aavewatcher.com/                                                                    |
| Notifications          | "Desktop notifications when liquidation risk increases"; "OS alerts fire only when risk gets worse, not every poll, not on recovery." Polling: "Default polling is every 5 minutes."                                                                                  | Store page and site above                                                                   |
| Cost                   | "Yes, completely free. No subscription, no account, no premium tier."; "Free & open source"                                                                                                                                                                           | https://aavewatcher.com/                                                                    |
| Independence           | "This project is independent and is not affiliated with or endorsed by Aave."                                                                                                                                                                                         | Store page above                                                                            |

## 13. Reading it yourself

### 13.1 Steps on a block explorer (Aave V3, Ethereum Core)

1. Open the Pool contract. Aave's address page lists the Ethereum Core "Aave V3" row "Pool" as
   `0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2`, linked to
   `https://etherscan.io/address/0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2`. Source:
   https://aave.com/docs/reference/addresses (the old URL `/docs/resources/addresses` redirects there)
2. That address is a proxy, so use the proxy read tab. Etherscan's own article: the Contract tab "will display a new
   'Read as Proxy' and 'Write as Proxy' sections, where the ABI used to load these read/write fields are the
   implementation contract's ABI." Source: https://info.etherscan.com/what-is-proxy-contract/
   - Proof that it is a proxy: the EIP-1967 implementation slot of the Pool returned
     `0x4295fe69b3e978eb511e4558b4407ad871612fcb` at block 26419304, and `POOL_REVISION()` returned 12 (the run's
     `cast` calls). Blockscout labels the address "InitializableImmutableAdminUpgradeabilityProxy", proxy type
     "eip1967", implementation "PoolInstance" at `0x4295Fe69b3e978Eb511e4558B4407AD871612fCb`. Source:
     https://eth.blockscout.com/api/v2/smart-contracts/0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2
3. Find `getUserAccountData`, paste the wallet address into `user`, and run the query. Aave's docs: "To check a
   user's health factor, use getUserAccountData()." Source: https://aave.com/docs/aave-v3/smart-contracts/pool
4. Read the last value, `healthFactor`, and divide by 10^18.

What was and was not confirmed for these steps:

- The Etherscan page itself: Unconfirmed. `etherscan.io` answered HTTP 403 with a Cloudflare check to curl and to the
  browser, so the tab name "Read as Proxy" comes from Etherscan's article, not from the Pool's page, and the position
  of `getUserAccountData` in Etherscan's list was not seen.
- The same read on Blockscout: confirmed. `https://eth.blockscout.com/address/0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2?tab=read_proxy`
  lists "39. getUserAccountData | read | 0xbf92857c" (tabs there are "Read/Write contract" with a proxy view). The
  selector matches `cast sig 'getUserAccountData(address)'` = `0xbf92857c`.
- No wallet is needed: it is a `view` function, and the run called it for three unrelated addresses.

### 13.2 Returned fields and scaling

Signature, from Aave's docs:
`function getUserAccountData(address user) external view returns (uint256 totalCollateralBase, uint256 totalDebtBase, uint256 availableBorrowsBase, uint256 currentLiquidationThreshold, uint256 ltv, uint256 healthFactor)`,
"Returns the user account data across all the reserves." Source: https://aave.com/docs/aave-v3/smart-contracts/pool

| #   | Field                         | Aave docs description                                                              | Scaling                                                                                                                                                                                                     | Scaling source                                                                                                                                                                                                                                                                                                                             |
| --- | ----------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | `totalCollateralBase`         | "The total collateral of the user in the base currency used by the price feed"     | 8 decimals on Ethereum Core: the Pool's oracle returns `BASE_CURRENCY_UNIT()` = 100000000. The docs call the unit "base currency units (USD on most markets)"                                               | Checked by me today at block 26422246: `Pool.ADDRESSES_PROVIDER()` = `0x2f39d218133AFaB8F2B819B1066c7E434Ad94E9e`, its `getPriceOracle()` = `0x54586bE62E3c3580375aE3723C145253060Ca0C2`, whose `BASE_CURRENCY_UNIT()` = 100000000 and `BASE_CURRENCY()` = the zero address. Quote from https://aave.com/docs/aave-v3/smart-contracts/pool |
| 2   | `totalDebtBase`               | "The total debt of the user in the base currency used by the price feed"           | Same                                                                                                                                                                                                        | Same                                                                                                                                                                                                                                                                                                                                       |
| 3   | `availableBorrowsBase`        | "The borrowing power left of the user in the base currency used by the price feed" | Same                                                                                                                                                                                                        | Same                                                                                                                                                                                                                                                                                                                                       |
| 4   | `currentLiquidationThreshold` | "The liquidation threshold of the user"                                            | Basis points (8425 = 84.25%). The docs page does not state the unit; the source divides by `100_00`, and the Aave app showed "Liquidation threshold 84.25%" for the address that returned 8425              | https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/GenericLogic.sol; screenshot of https://app.aave.com/dashboard/                                                                                                                                                                                |
| 5   | `ltv`                         | "The loan to value of the user"                                                    | Basis points (8100 = 81.00%; the app showed "MAX 81.00%")                                                                                                                                                   | Same                                                                                                                                                                                                                                                                                                                                       |
| 6   | `healthFactor`                | "The current health factor of the user"                                            | 18 decimals: "// healthFactor has 18 decimals". With no debt it is `type(uint256).max`. Liquidation line: `HEALTH_FACTOR_LIQUIDATION_THRESHOLD = 1e18`. The docs page itself does not state the 18 decimals | GenericLogic.sol above; https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/ValidationLogic.sol                                                                                                                                                                                                    |

Formula in the source: "healthFactor = (avgLiquidationThreshold \* WAD / totalDebtInBaseCurrency) / 100_00". Source:
GenericLogic.sol above.

### 13.3 The real read made in the run

Command (Foundry `cast` 1.1.0, read-only `eth_call`, RPC `https://ethereum-rpc.publicnode.com`):

```
cast call --rpc-url https://ethereum-rpc.publicnode.com --block 26419304 \
  0x87870Bca3F3fD6335C3F4ce8392D69350B4fA4E2 \
  "getUserAccountData(address)(uint256,uint256,uint256,uint256,uint256,uint256)" \
  0x08a942052cd5711cc1a5d9527dea57aa00c0f858
```

Block 26419304, block timestamp 1794732479 (15 Nov 2026 08:47:59 UTC). Raw output and what it means:

| Field                         | Raw output          | Scaled      |
| ----------------------------- | ------------------- | ----------- |
| `totalCollateralBase`         | 15082937009993      | $150,829.37 |
| `totalDebtBase`               | 6836594170415       | $68,365.94  |
| `availableBorrowsBase`        | 5380584807679       | $53,805.85  |
| `currentLiquidationThreshold` | 8425                | 84.25%      |
| `ltv`                         | 8100                | 81.00%      |
| `healthFactor`                | 1858895602705067152 | 1.8589      |

- Cross-check by hand: 150,829.37 x 0.8425 / 68,365.94 = 1.8587, in line with the returned 1.8589 (the threshold is
  rounded to whole basis points).
- Cross-check against the Aave app: about half an hour later app.aave.com showed "Health factor 1.86" for the same
  address in read-only mode.
- Second read of the same address at block 26421187 (15:05:59 UTC): 15676300462881, 7377692630383, 5320110744550,
  8424, 8100, 1790124822928219793, so health factor 1.7901 with $156,763.00 collateral and $73,776.93 debt. DeBank
  showed "Health Rate 1.79" for it at that moment.
- Two more addresses at block 26419304: `0x0950b3cd215b7efa3aaa5720c6a30c758330b56d` returned health factor
  4205821436483665878 (4.2058) and `0x0d97ad094390ae6b173596e40ebf4bf0618269c0` returned 1743407543088838539 (1.7434).

### 13.4 Aave V4 equivalent (per Spoke)

- Positions are per Spoke: "Unlike V3, where user positions were per-market, V4 positions are per-Spoke" and
  "Positions in different Spokes do not affect each other's health factors". Source:
  https://aave.com/docs/aave-v4/positions
- Formula: Health Factor = Total Collateral Value x Weighted Average Collateral Factor / Total Borrow Value; "Below
  1.0: The position becomes eligible for liquidation." Source: https://aave.com/docs/aave-v4/positions
- Function, on each Spoke contract: `function getUserAccountData(address user) external view returns (UserAccountData memory);`
  "Returns the most up-to-date user account data information." Same name and selector (`0xbf92857c`) as V3, but it
  returns a struct. Source: https://github.com/aave/aave-v4/blob/main/src/spoke/interfaces/ISpoke.sol
- Struct `UserAccountData`, in order: `riskPremium` ("expressed in BPS"), `avgCollateralFactor` ("expressed in WAD"),
  `healthFactor` ("expressed in WAD. 1e18 represents a health factor of 1.00."), `totalCollateralValue` ("expressed in
  units of Value"), `totalDebtValueRay` ("expressed in units of Value and scaled by RAY"), `activeCollateralCount`,
  `borrowCount`. Source: ISpoke.sol above
- Related reads in the same interface: `getUserPosition(uint256 reserveId, address user)` and
  `getUserLastRiskPremium(address user)`. Source: ISpoke.sol above
- Spoke addresses: Aave's address page lists the Ethereum "Main" Spoke as
  `0x94e7A5dCbE816e498b89aB752661904E2F56c485`. Source: https://aave.com/docs/reference/addresses. The address book
  lists others, for example `BLUECHIP_SPOKE` `0x973a023A77420ba610f06b3858aD991Df6d85A08` and
  `ETHENA_CORRELATED_SPOKE` `0x58131E79531caB1d52301228d1f7b842F26B9649`. Source:
  https://github.com/bgd-labs/aave-address-book/blob/main/src/AaveV4Ethereum.sol
- Real read in the run, Main Spoke, block 26419304, call
  `getUserAccountData(address)((uint256,uint256,uint256,uint256,uint256,uint256,uint256))`:
  - `0x579bb00ca6145346c623c487ecea3eee11fc17d3`: (0, 840000000000000000, 1703240239157764943,
    8756985265338680615395404306611, 4318749318958019564070234711864687136748733312000000000000, 1, 1). Health factor
    1.7032, average collateral factor 0.84, one collateral, one borrow. DeBank later showed this address as "Aave V4,
    Health Rate 1.71".
  - `0xc938992123c9d67b30155b99978dceeb12f0e93f`: health factor 1065048952634684882 (1.0650), average collateral
    factor 0.84.
  - `0x0344c4f9985c85877d284bea8ea3df13498af96c`: no borrow (`borrowCount` 0), health factor
    115792089237316195423570985008687907853269984665640564039457584007913129639935 (the maximum uint256).
- The decimals of "units of Value" are Not stated in the interface file. (Inference only, from the first read above
  set against DeBank's dollar figures: about 26 decimals of USD. Do not print this without checking the V4 source.)
- A block explorer walk-through for a Spoke (which tab, proxy or not): Unconfirmed.

### 13.5 Morpho Blue equivalent

- There is no single health factor function. Morpho's docs give the pieces and the formula:
  HEALTH_FACTOR = COLLATERAL_VALUE_IN_LOAN_TOKEN x LLTV / BORROWED_AMOUNT, where COLLATERAL_VALUE_IN_LOAN_TOKEN =
  COLLATERAL_AMOUNT x ORACLE_PRICE / ORACLE_PRICE_SCALE, "ORACLE_PRICE_SCALE: A scaling factor of 10^36", and LLTV is
  "expressed as a WAD (10^18 scaled value, like 860000000000000000)". "A position is healthy when the Health Factor
  is greater than 1.0." Source: https://docs.morpho.org/developers/blue/concepts/ltv/ (the URL
  `/build/borrow/concepts/ltv` redirects there)
- Calls on the Morpho contract (`0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`, named `MORPHO_BLUE_ADDRESS` in the
  docs' code):
  - `position(Id id, address user) returns (uint256 supplyShares, uint128 borrowShares, uint128 collateral)`
  - `market(Id id) returns (uint128 totalSupplyAssets, uint128 totalSupplyShares, uint128 totalBorrowAssets, uint128 totalBorrowShares, uint128 lastUpdate, uint128 fee)`
  - `idToMarketParams(Id id) returns (address loanToken, address collateralToken, address oracle, address irm, uint256 lltv)`
    Source: https://docs.morpho.org/developers/contracts/blue/ and https://docs.morpho.org/developers/blue/tutorials/get-data/
- Then on the market's oracle: `price()` returning a uint256. Source:
  https://docs.morpho.org/developers/blue/tutorials/get-data/
- Debt needs converting: "The raw position() function returns shares, which must be converted to assets using current
  market state for precise calculations." and "totalBorrowAssets & totalSupplyAssets accrues the interest of the
  market only until last interest accrual". A library helper `expectedBorrowAssets(morpho, marketParams, user)`
  "Returns the expected borrow assets of a user on a market after having accrued interests." Source: the two Morpho
  pages above
- Morpho's own snippet for the arithmetic (from its API section): debt = ceil(borrow_shares x (total_borrow_assets +
  1. / (total_borrow_shares + 1,000,000)); collateralValue = collateral x price / 10^36; maxDebt = collateralValue x
     lltv / 10^18; healthWad = maxDebt x 10^18 / debt. "healthWad is scaled by 10^18 (WAD): 10^18 equals a health factor
     of 1." It adds: "read the position and the oracle price onchain before acting on the result." Source:
     https://docs.morpho.org/developers/blue/tutorials/get-data/
- Morpho's advice to interface builders: "Display Health Factor Prominently" and "Implement Proactive Alerts: When a
  user's Health Factor drops below a certain safe threshold (e.g., 1.1), trigger notifications". Source:
  https://docs.morpho.org/developers/blue/concepts/ltv/
- A real Morpho read was not made in the run.

## 14. Public dashboards and other findings

- DeFi Explore positions list (public, no wallet): every open position in an Aave V3 market with owner address, total
  supplied, total borrowed, "Health Ratio" and E-Mode flag, with filters for collateral, debt and size. On Ethereum
  Core the largest listed positions sat at health ratios of 1.02 to 1.05 (for example $803.12M supplied, $740.44M
  borrowed, 1.03, E-Mode). Source: browser read of https://defiexplore.com/aavev3/positions/core. Sorting by health
  ratio: Not stated.
- Chaos Labs' Aave V3 risk application (post dated 7 Sep 2022) defines "Wallets at Risk: Accounts with health between
  1 and 1.5" and "Wallets Eligible for Liquidations: Accounts with health less than one", and links to
  `https://aave.chaoslabs.xyz/ccar`. Source:
  https://chaoslabs.xyz/posts/chaos-labs-launches-aave-v3-risk-application. Whether the dashboard is still live:
  Unconfirmed (`community.chaoslabs.xyz` did not connect; the `ccar` link was not opened).
- Dune, Aave Labs' own page: 4 dashboards (GHO; "Aave Protocol: Daily TVL & Borrow Utilisation (5Y)"; a Lighter
  tokenomics dashboard; "Coinbase Loans (Morpho)"). None lists positions by health factor. Source: browser read of
  https://dune.com/aavelabs
- Dune, community dashboards: a search for "aave health factor" returns titles such as "Aave Liquidation Risk
  Monitor", "aave v3 liquidation risk dashboard", "AAVE v3 Ethereum: Lending & Borrowing Health Dashboard",
  "Lending Protocol Liquidations & Risk Analysis: AAVE V3" and "AAVE - User Explorer" (the last from a "Top team"
  account, 14 stars). None was opened, so what each shows is Unconfirmed, and none is an official Aave dashboard.
  Source: browser read of https://dune.com/discover/content/relevant?q=aave+health+factor&resource-type=dashboards
- DefiLlama liquidations page: Unconfirmed (HTTP 403).
- TokenLogic's Aave dashboard (`https://aave.tokenlogic.xyz/`, linked from aave.com's footer): only the title "Aave
  Analytics Dashboard | TokenLogic" could be read. Content: Unconfirmed.
- Aave Insights (`https://insights.aave.com/`): protocol totals only (deposits $27.3B, outstanding loans $11.4B,
  revenue). No per-position health factor. Source: https://insights.aave.com/
- Aave's "risk parameters dashboard" link in the FAQ points to `https://aave.com/docs/resources/parameters`. Source:
  https://aave.com/faq
- Aave's developer API returns the health factor too: "Use the useUserMarketState hook in React, the userMarketState
  action in TypeScript, or the userMarketState query in GraphQL to fetch user account health and market state"; the
  sample response has `"healthFactor": "2.55"`. Source: https://aave.com/docs/aave-v3/markets/positions
- Address book oddity: `AaveV3Ethereum.sol` on the address book's main branch shows
  `POOL_IMPL = 0x728a138A4823392C2EFA55e028d434F526fE03CF`, while the chain's implementation slot and Blockscout both
  give `0x4295Fe69b3e978Eb511e4558B4407AD871612fCb`. Do not print an implementation address in the guide; the proxy
  address is the stable one. Source: https://github.com/bgd-labs/aave-address-book/blob/main/src/AaveV3Ethereum.sol
  and section 13.1
- Tokenping itself, from the repository README as the run read it (not re-checked on the live site): the dashboard is
  "read-only, no payment", needs a connected wallet, covers "24 markets on 21 networks" for Aave V3 plus V4 and
  Morpho, and "Only the connected wallet can be watched: no watch-only addresses". Source:
  `README.md`

## 15. Comparison table

"HF" = health factor. Cells repeat the findings above; see each section for sources.

| Tool                          | Aave V3 borrow positions                                                          | Shows HF (name used)                                                                            | Liquidation price                         | Aave V4                                                  | Morpho                           | Any address without a wallet                             | Platforms                                                     | Risk notifications                                        | Cost                                                 |
| ----------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------- | -------------------------------------------------------- | -------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| Aave app (app.aave.com)       | Yes                                                                               | Yes ("Health factor"), plus current LTV against the liquidation threshold                       | No                                        | V4 markets listed in the selector; behaviour Unconfirmed | Not stated                       | Yes ("Watch Wallet", address or ENS)                     | Web                                                           | Not stated (none found)                                   | Not stated                                           |
| Aave Pro (pro.aave.com)       | No (V4 only)                                                                      | Yes, one per market ("Health Factor")                                                           | Label exists in the code; not seen live   | Yes                                                      | Not stated                       | Watch mode exists in the code; not exercised             | Web                                                           | Not stated (none found)                                   | Not stated                                           |
| Aave App (mobile)             | Not stated (savings app)                                                          | Not stated                                                                                      | Not stated                                | Not stated                                               | Not stated                       | Not stated                                               | iOS early access; Android and web waitlist                    | Not stated                                                | Not stated                                           |
| DeBank                        | Yes                                                                               | Yes ("Health Rate")                                                                             | Not shown                                 | Yes                                                      | Listed; HF Unconfirmed           | Yes (profile URL or search)                              | Web, iOS; others Unconfirmed                                  | Not stated                                                | Readable free; iOS "Free · In-App Purchases"         |
| Zerion                        | Lending and debts in general; Aave not named                                      | Not stated; API has "No direct equivalent"; app Unconfirmed                                     | Not stated                                | Not stated                                               | Yes (supplied and borrowed legs) | Yes (watch-only)                                         | Web, iOS, Android, extension                                  | "alerts on position changes"; HF alert Not stated         | "Most of it is free"; Premium $99 a year             |
| Zapper                        | Shut down 3 Aug 2026 (per Zerion's docs and a press report); own site Unconfirmed | Unconfirmed                                                                                     | Unconfirmed                               | Unconfirmed                                              | Unconfirmed                      | Unconfirmed                                              | Unconfirmed                                                   | Unconfirmed                                               | Unconfirmed                                          |
| Rabby                         | Yes (source code)                                                                 | Yes ("Health Rate" in the extension, "Health factor" in the mobile app), coloured red below 1.1 | Not found for lending                     | Not stated                                               | Unconfirmed                      | Watch-only addresses exist; HF for them Unconfirmed      | Chrome extension, iOS; Android per the repository description | Not stated (colour only)                                  | iOS "Free · In-App Purchases"                        |
| DeFi Saver                    | Yes                                                                               | Yes ("Health Ratio"), plus "Safety Ratio" and "Collateral Ratio"                                | Yes, except with several collaterals      | Yes                                                      | Yes ("Collateral Ratio")         | "Track" an address in the app; no-wallet use Unconfirmed | Web, Telegram bot                                             | Yes: in-app, Telegram, email, Blockscan chat (4 networks) | Holding and viewing: no fee; Notify price Not stated |
| DeFi Explore                  | Yes                                                                               | Yes ("Health Ratio")                                                                            | Price simulator; a price field Not stated | Yes (Ethereum only)                                      | No                               | Yes                                                      | Web                                                           | Not stated                                                | Not stated                                           |
| DeFi Simulator (defisim.xyz)  | Yes                                                                               | Yes                                                                                             | Yes (calculator)                          | Yes (10 Ethereum markets)                                | Not stated                       | Yes                                                      | Web                                                           | Not stated                                                | Not stated                                           |
| Instadapp Pro                 | Page exists; needs a wallet                                                       | "D / C (%)" seen; HF per DeFi Saver's description, Unconfirmed                                  | "Liquidation (ETH)" field                 | Not stated                                               | Not stated                       | No option found                                          | Web                                                           | Not stated                                                | Not stated                                           |
| Fluid                         | No Aave view found                                                                | Not stated                                                                                      | Not stated                                | Not stated                                               | Not stated                       | Not stated                                               | Web                                                           | Not stated                                                | Not stated                                           |
| Octav                         | Yes (blog)                                                                        | Blog says it should be there; API docs do not mention it; app Unconfirmed                       | Not stated                                | Not stated                                               | Not stated                       | Not stated                                               | Web app, API                                                  | Via your own AI agent (blog)                              | Free $0; Lite $149 a year per address                |
| Nansen                        | API lists Aave V3                                                                 | API docs: "health factors" in `borrows`; app Unconfirmed                                        | Not stated                                | Not stated                                               | Not stated                       | "Watch any wallet" (home page)                           | Web, API                                                      | Not stated                                                | Not stated                                           |
| Aave Monitor (extension)      | Yes                                                                               | Yes, on the toolbar badge                                                                       | Not stated                                | Not stated                                               | Not stated                       | Yes                                                      | Chrome and Firefox extension                                  | Badge colour only                                         | Not stated                                           |
| Aave DeFi Watcher (extension) | Yes                                                                               | Yes, badge and popup                                                                            | Shows % drop before liquidation           | Yes (Main Spoke on Ethereum)                             | Not stated                       | Yes                                                      | Chrome extension                                              | Desktop notifications when risk worsens                   | Free                                                 |
| Block explorer or `cast`      | Any address                                                                       | Yes, raw (divide by 10^18)                                                                      | No                                        | Yes, per Spoke                                           | Three reads plus arithmetic      | Yes                                                      | Web or command line                                           | None                                                      | RPC used was public                                  |

## 16. Gaps

What the task asked for and the run never confirmed:

1. Etherscan itself. The Pool's Etherscan page never loaded (403). "Read as Proxy" and the query steps rest on
   Etherscan's help article and on Blockscout's equivalent tab, not on the page the guide will tell readers to open.
2. Zerion in use. The app was blocked, so whether it shows a health factor for an Aave loan is unknown. Only the API
   is known to lack one.
3. Rabby in use. Health Rate, the colour flags and the mobile Lending screens come from source code. No running
   wallet was looked at, and no page says whether watch-only addresses get the lending view.
4. Zapper's own statement. The shutdown rests on Zerion's docs and one press report; zapper.xyz stayed behind a 403.
5. Aave Pro's watch mode and liquidation price were found in code only and not opened on a live position; its full
   network list is not stated.
6. DeBank: network count, Android app, extension, any health factor notification, and Health Rate on a Morpho borrow.
7. DeFi Saver: whether "Track" works with no wallet connected, and whether Notify costs anything.
8. Instadapp: what a connected user sees for Aave (health factor or only D/C), and whether a plain wallet's loan
   appears without importing it into a DSA.
9. Octav and Nansen apps: neither was opened; only blog and API docs were read.
10. Public at-risk dashboards: none was verified as live and current. The Chaos Labs dashboard, DefiLlama's
    liquidations page, TokenLogic's dashboard and every Dune community dashboard are unopened.
11. Costs: no page states a price for the Aave app, Aave Pro, DeFi Explore, DeFi Simulator or Aave Monitor.
12. No real Morpho Blue read was made, and the unit of Aave V4's "Value" figures is not stated in the interface file.
13. The official Aave mobile app has no store listing in the page read; nothing shows it displays loans.
14. Aave Monitor's iOS widget guide and push.co were named by pages but not opened.
