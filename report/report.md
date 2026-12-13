# Results

Monitoring period: 2026-10-31 14:20 → 2026-12-13 17:13 UTC (43.12 days, 1674 successful scans every ~10.1 min).

| Metric | Value |
| --- | --- |
| Multi-outcome events monitored | 12163 |
| Median events / outcomes checked per scan | 4991 / 53617 |
| Median scan time (stage 1 / stage 2) | 24 s (20 s / 2 s) |
| Median full-book reads per scan (candidate events) | 213 |
| Stage-1 best ask = full-book best ask (candidates) | 98.6% |
| Arbitrage episodes (≥ $0.01 after fees and order minimums) | 163 (YES 159, NO 4) |
| Episodes worth ≥ $1 / ≥ $10 | 60 / 5 |
| Sum of best executable profit per episode | $418.79 |
| Median profit per episode | $0.54 |
| Median observed duration | ~30.4 min |
| Share of scans with at least one opportunity | 76.0% |
| Median cost of a YES basket (payout $1) | 2.52 |
| Share of event snapshots where the YES basket cost < $1 (before fees) | 0.2% |
| Baskets below their payout that were executable after fees and order minimums | 128 of 1332 (9.6%) |

## Largest episodes

| Event | Basket | Outcomes | Best profit ($) | Seen on scans | Link |
| --- | --- | --- | --- | --- | --- |
| Balance of Power: 2026 Midterms | YES | 5 | 87.55 | 1 | https://polymarket.com/event/balance-of-power-2026-midterms |
| Balance of Power: 2026 Midterms | YES | 5 | 64.68 | 1 | https://polymarket.com/event/balance-of-power-2026-midterms |
| Which Senate Swing States will Republicans win? (Build Your Map) | YES | 2 | 21.73 | 30 | https://polymarket.com/event/which-tossup-senate-states-will-republicans-win-ak-ia-ks-me-mi-oh-tx |
| OpenAI IPO Closing Market Cap | YES | 7 | 18.14 | 20 | https://polymarket.com/event/openai-ipo-closing-market-cap-554 |
| FK Radnicki Nis vs. FK Zeleznicar Pancevo | NO | 3 | 13.04 | 1 | https://polymarket.com/event/srb-rdn-zel-2026-11-02 |
| Fed Decision in April? | YES | 5 | 9.37 | 6 | https://polymarket.com/event/fed-decision-in-april-2027 |
| Republican Senate seats after the midterms (Lower Brackets) | YES | 3 | 9.34 | 3 | https://polymarket.com/event/republican-senate-seats-after-the-midterms-low-brackets |
| Which Senate Swing States will Republicans win? (Build Your Map) | YES | 2 | 8.04 | 3 | https://polymarket.com/event/which-tossup-senate-states-will-republicans-win-ak-ia-ks-me-mi-oh-tx |
| Fed Decision in April? | YES | 5 | 7.96 | 210 | https://polymarket.com/event/fed-decision-in-april-2027 |
| Which Senate Swing States will Republicans win? (Build Your Map) | YES | 2 | 7.60 | 55 | https://polymarket.com/event/which-tossup-senate-states-will-republicans-win-ak-ia-ks-me-mi-oh-tx |

## YES baskets to check by hand

A YES basket pays $1 only if its outcomes cover every possibility. Read the rules of each event: if some result is not listed, it was not an arbitrage. Edges above 5% (suspicious) are left out of the numbers above until checked. Full list: `yes_to_check.csv`.

| Event | Outcomes | Best profit ($) | Best return | Ends | Suspicious | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Balance of Power: 2026 Midterms | Democrats Sweep / D Senate, R House / R Senate, D House / Republicans Sweep / Other | 87.55 | 0.73% | 2026-11-04 | no | https://polymarket.com/event/balance-of-power-2026-midterms |
| Which Millennium Prize Problem will AI solve next? | Birch and Swinnerton-Dyer / Hodge Conjecture / P versus NP / Riemann Hypothesis / Yang-Mills / No solution by Dec 31, 2027 | 26.04 | 3.86% | 2028-01-01 | yes | https://polymarket.com/event/which-millennium-prize-problem-will-ai-solve-next |
| Which Senate Swing States will Republicans win? (Build Your Map) | AK / None | 21.73 | 0.56% | 2026-11-03 | no | https://polymarket.com/event/which-tossup-senate-states-will-republicans-win-ak-ia-ks-me-mi-oh-tx |
| OpenAI IPO Closing Market Cap | <500B / 500–750B / 750B–1T / 1T–1.25T / 1.25T–1.5T / 1.5T+ / No IPO by December 31, 2027 | 18.14 | 2.51% | 2028-01-01 | yes | https://polymarket.com/event/openai-ipo-closing-market-cap-554 |
| GTA VI on PC in what month? | Before January 2027 / January 2027 / February 2027 / March 2027 / After March 2027 | 11.98 | 9.34% | 2027-04-01 | yes | https://polymarket.com/event/gta-vi-on-pc-in-what-month-20261021185317733 |
| Fed Decision in April? | 50+ bps decrease / 25 bps decrease / No change / 25 bps increase / 50+ bps increase | 9.37 | 1.71% | 2027-04-28 | yes | https://polymarket.com/event/fed-decision-in-april-2027 |
| Republican Senate seats after the midterms (Lower Brackets) | 44 / 45 / 46 | 9.34 | 0.86% | 2026-11-03 | no | https://polymarket.com/event/republican-senate-seats-after-the-midterms-low-brackets |
| Discord IPO Closing Market Cap | <5B / 5–8B / 8–11B / 11–14B / 14–17B / 17–20B / 20B+ / No IPO by December 31, 2027 | 7.85 | 3.68% | 2028-01-01 | yes | https://polymarket.com/event/discord-ipo-closing-market-cap-20260626185933220 |
| What will the median home value in the LA Metro area be on December 31? | <$1.115M / $1.115M - $1.126M / $1.126M - $1.137M / $1.137M - $1.148M / $1.148M - $1.159M / $1.159M - $1.168M / $1.168M+ | 7.82 | 5.79% | 2027-01-11 | yes | https://polymarket.com/event/what-will-the-median-home-value-in-the-los-angeles-metro-area-be-on-december-31 |
| Israel Election: Ra'am # of seats? | 7 / 8+ | 6.64 | 0.57% | 2026-10-27 | no | https://polymarket.com/event/israel-election-raam-of-seats |
| Fed Decision in December? | 50+ bps decrease / 25 bps decrease / No change / 25 bps increase / 50+ bps increase | 5.59 | 0.17% | 2026-12-10 | no | https://polymarket.com/event/fed-decision-in-december-20260729232808632 |
| Highest temperature in Hong Kong on November 7? | 22°C or below / 23°C / 24°C / 25°C / 26°C / 27°C / 28°C / 29°C / 30°C / 31°C / 32°C or higher | 5.57 | 0.24% | 2026-11-07 | no | https://polymarket.com/event/highest-temperature-in-hong-kong-on-november-7-2026 |
| How many Republican House Incumbents will not win their Primary? | 4-6 / 7-9 | 5.40 | 3.32% |  | no | https://polymarket.com/event/how-many-republican-house-incumbents-will-not-win-their-primary |
| How many Fed rate cuts in 2026? | 0 (0 bps) / 1 (25 bps) / 2 (50 bps) / 3 (75 bps) / 4 (100 bps) / 5 (125 bps) / 6 (150 bps) / 7 (175 bps) / 8 (200 bps) / 9 (225 bps) / 10 (250 bps) / 11 (275 bps) / 12+ (300+ bps) | 5.13 | 0.33% | 2027-01-01 | no | https://polymarket.com/event/how-many-fed-rate-cuts-in-2026 |
| Where will 2026 rank among the hottest years on record? | 1 / 2 / 3 / 4 / 5 / 6 or lower | 4.63 | 0.45% | 2027-03-02 | no | https://polymarket.com/event/where-will-2026-rank-among-the-hottest-years-on-record |
| Israel Election: Otzma # of seats? | 6-7 / 8-9 | 4.38 | 0.28% | 2026-10-27 | no | https://polymarket.com/event/israel-election-otzma-of-seats |
| Who will be the top-selling artist by total auction sales in 2026? | Andy Warhol / Pablo Picasso / Jean-Michel Basquiat / Other | 4.05 | 1.23% | 2027-04-01 | no | https://polymarket.com/event/who-will-be-the-top-selling-artist-by-total-auction-sales-in-2026-20260605235158033 |
| People's Bank of China rate change by December 31? | Increase / No Change / Decrease | 3.60 | 1.09% | 2026-12-31 | no | https://polymarket.com/event/peoples-bank-of-china-rate-change-by-december-31 |
| First to list tokenized stocks in the US? | Robinhood / Coinbase / Kraken / Gemini / No listing by December 31, 2027 | 3.34 | 2.01% | 2028-01-01 | yes | https://polymarket.com/event/first-to-list-tokenized-stocks-in-the-us |
| How many Trump vetoes overridden by December 31, 2027? | 0 / 1 / 2 / 3+ | 3.32 | 1.71% | 2028-01-01 | no | https://polymarket.com/event/how-many-trump-vetoes-overridden-by-december-31-2027 |
| Dem sweep & US-Iran ceasefire through 2027? | Dem sweep; Ceasefire holds / Dem sweep; Ceasefire broken / No Dem sweep; Ceasefire holds / No Dem sweep; Ceasefire broken | 3.07 | 3.98% | 2028-01-01 | yes | https://polymarket.com/event/dem-sweep-and-us-iran-ceasefire-through-2027 |
| Fed Decision in January? | 50+ bps decrease / 25 bps decrease / No change / 25 bps increase / 50+ bps increase | 2.85 | 0.34% | 2027-01-28 | no | https://polymarket.com/event/fed-decision-in-january-20260729233815502 |
| How many House seats will the Democrats win in Tennessee? | 0 / 1 | 2.31 | 1.35% | 2026-11-04 | no | https://polymarket.com/event/how-many-house-seats-will-the-democrats-win-in-tennessee |
| Maduro Prison Time? | No prison time / <20 / 20–40 / 40–60 / 60+ | 2.22 | 3.46% | 2028-01-01 | yes | https://polymarket.com/event/maduro-prison-time-527 |
| Ted Cruz # posts October 30 - November 6, 2026? | 160-179 / 180-199 / 200+ | 2.18 | 1.04% | 2026-11-06 | no | https://polymarket.com/event/ted-cruz-of-tweets-october-30-november-6-2026 |
| Chelsea FC vs. Manchester United FC |  | 2.04 | 0.09% |  | no | https://polymarket.com/event/epl-che-mun-2026-10-31 |
| How many Israeli elections before government formed? | 1 / 2 / 3 / 4 / 5+ | 1.80 | 0.91% | 2026-10-27 | no | https://polymarket.com/event/how-many-israeli-elections-before-government-formed-20260728195012183 |
| What will Anthropic's IPO valuation be? | <$1.25T / $1.25–$1.50T / $1.50–$1.75T / $1.75–$2.00T / $2.00–$2.25T / $2.25–$2.50T / $2.50T+ / No IPO by December 31, 2027 | 1.52 | 1.54% | 2028-01-01 | yes | https://polymarket.com/event/what-will-anthropics-ipo-valuation-be |
| Eurozone Annual GDP Growth 2026 | <0% / 0-1.0% / 1.0-2.0% / 2.0-3.0% / 3.0-4.0% / 4.0-5.0% / 5.0-6.0% / 6.0-7.0% / 7.0%+ | 1.46 | 0.29% | 2027-02-01 | no | https://polymarket.com/event/eurozone-annual-gdp-growth-2026 |
| Israel Election: Together # of seats? | 8-10 / 11-13 | 1.46 | 0.32% | 2026-10-27 | no | https://polymarket.com/event/israel-election-together-of-seats |

![episodes_per_day.png](episodes_per_day.png)

![profit_distribution.png](profit_distribution.png)

![basket_cost_distribution.png](basket_cost_distribution.png)
