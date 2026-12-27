# Fact sheets 2026-W52 (data as of 2026-12-25, built 2026-12-27 09:39 HKT)

Data ready: **True** (last good fund snapshot 2026-12-25; missing history: none).

Returns in %: r_1w=5 trading days, r_4w=20, r_12w=60, r_26w=120, r_52w=250. Prices are adjusted for splits and dividends (ETF/LOF) or total-return NAV (open funds); basis says which. pnl_pct uses the raw latest price.

Signals: composite = 0-100 weighted percentile of the live signals (trend, reversal, lottery, crowding, low volatility) across ~60 sector and broad ETFs plus holdings and candidates; higher is better. crowded = reasons not to add now. cluster = the highest-ranked fund it moves with (60-day correlation of market-relative returns above the threshold); funds sharing a cluster are one bet. Details: journal/signal_health.md.

## Market regime: **risk-off**

| label | score | votes | sh000300_ma200_gap_pct | sh000300_r_12w_pct | sh000905_ma200_gap_pct | sh000905_r_12w_pct | breadth_above_ma200_pct | breadth_n |
|---|---|---|---|---|---|---|---|---|
| risk-off | 0.0 | 5 | -13.52 | -12.08 | -17.46 | -17.13 | 21.6 | 51 |

Signal weight multipliers from the backtest: {'trend_12w': 0.5, 'trend_26w': 0.5, 'ma200_gap': 0.5, 'rev_1w': 0.0, 'rev_4w': 0.0, 'max_20d': 0.5, 'turnover_surge': 0.0, 'low_vol': 0.5}. Backtest status: {'trend_12w': 'unproven', 'trend_26w': 'unproven', 'ma200_gap': 'unproven', 'rev_1w': 'rejected', 'rev_4w': 'rejected', 'max_20d': 'unproven', 'turnover_surge': 'rejected', 'low_vol': 'unproven', 'legacy_screen': 'unproven'}.

## Holdings

_none_

## Rules-only calls (the baseline your calls are graded against)

Target weights: core {'511010': 25.0, '510880': 18.3, '510300': 16.0, '518880': 10.7}, satellite {}, unallocated 30.0%. risk-off regime: satellite sleeve left unallocated (hold bonds or cash)

| code | action | current_weight_pct | target_weight_pct | reason | name | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|
| 511010 | buy | 0.0 | 25.0 | core sleeve | 国债ETF国泰 | 85.7 |  | 019349 |
| 510880 | buy | 0.0 | 18.3 | core sleeve | 红利ETF华泰柏瑞 | 79.5 |  | 019349 |
| 510300 | buy | 0.0 | 16.0 | core sleeve | 沪深300ETF华泰柏瑞 | 34.9 |  | 019349 |
| 518880 | buy | 0.0 | 10.7 | core sleeve | 黄金ETF华安 | 35.9 |  | 009477 |

## Candidates (pre-screened, not held)

| code | kind | last_date | basis | r_1w | r_4w | r_12w | r_26w | r_52w | max_dd_52w | off_52w_high | vol_60d_ann | above_ma20 | above_ma60 | name | screen_score | chase_warning | composite | crowded | cluster | trend_12w_rank | trend_26w_rank | above_ma200 | vol60_pct | premium_pct | turnover_cny_m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 019349 | open | 2026-12-25 | tr_nav | -0.83 | 4.15 | 11.23 | 16.88 | 17.17 | -4.79 | -1.28 | 7.94 | True | True | 中信保诚瑞丰6个月混合A | 88.3 | False | 96.9 |  | 019349 | 100.0 | 100.0 | True | 8.01 |  |  |
| 008420 | open | 2026-12-25 | tr_nav | -0.33 | 0.91 | 2.23 | 5.82 | 7.46 | -2.87 | -0.52 | 3.61 | True | True | 广发招泰A | 88.3 | False | 94.5 |  | 019349 | 95.0 | 99.0 | True | 3.64 |  |  |
| 021167 | open | 2026-12-25 | tr_nav | 1.1 | 3.52 | 10.84 | 17.33 | 9.32 | -11.96 | 0.0 | 9.99 | True | True | 中泰红利量化选股股票发起A | 83.1 | False | 92.5 |  | 019349 | 99.0 | 95.0 | True | 10.07 |  |  |
| 162212 | open | 2026-12-25 | tr_nav | 0.28 | 1.12 | 6.96 | 16.15 | 13.61 | -11.11 | -0.74 | 9.65 | True | True | 宏利红利先锋混合A | 87.8 | False | 90.8 |  | 019349 | 94.0 | 97.0 | True | 9.73 |  |  |
| 002334 | open | 2026-12-25 | tr_nav | 0.57 | 1.96 | 5.27 | 16.59 | 14.53 | -9.37 | -0.54 | 9.49 | True | True | 汇丰晋信大盘波动股票A | 82.9 | False | 90.6 |  | 019349 | 85.0 | 98.0 | True | 9.57 |  |  |
| 320018 | open | 2026-12-25 | tr_nav | 1.11 | 0.32 | 7.64 | 21.15 | 11.17 | -16.15 | -0.87 | 11.66 | True | True | 诺安新动力灵活配置混合A | 86.8 | False | 90.2 |  | 019349 | 89.0 | 96.0 | True | 11.76 |  |  |
| 202005 | open | 2026-12-25 | tr_nav | 1.6 | 2.11 | 10.25 | 19.43 | 12.58 | -12.56 | -0.24 | 12.82 | True | True | 南方成份精选混合A | 87.0 | False | 88.9 |  | 019349 | 91.0 | 90.0 | True | 12.93 |  |  |
| 004597 | open | 2026-12-25 | tr_nav | 2.31 | 0.34 | 9.15 | 22.58 | 12.95 | -10.83 | -1.28 | 13.38 | True | True | 南方中证银行ETF发起联接A | 88.3 | False | 87.8 |  | 019349 | 87.0 | 93.0 | True | 13.5 |  |  |
| 008298 | open | 2026-12-25 | tr_nav | 2.29 | 0.26 | 9.1 | 22.48 | 13.28 | -10.47 | -1.33 | 13.39 | True | True | 华夏中证银行ETF联接A | 88.4 | False | 87.0 |  | 019349 | 86.0 | 92.0 | True | 13.5 |  |  |
| 519198 | open | 2026-12-25 | tr_nav | -0.71 | 1.66 | 8.78 | 14.0 | 10.22 | -15.78 | -1.81 | 12.98 | False | True | 万家颐和A | 84.8 | False | 86.4 |  | 019349 | 96.0 | 86.0 | True | 13.09 |  |  |
| 159887 | etf | 2026-12-25 | adj_close | 2.59 | 0.27 | 9.39 | 23.4 | 13.43 | -11.2 | -1.12 | 14.91 | True | True | 银行ETF富国 | 88.6 | False | 83.1 |  | 019349 | 82.0 | 88.0 | True | 15.04 |  | 88.1 |
| 180012 | open | 2026-12-25 | tr_nav | 1.48 | 1.52 | 8.26 | 22.91 | 7.76 | -19.76 | -0.58 | 15.38 | True | True | 银华富裕主题混合A | 86.3 | False | 82.8 |  | 019349 | 81.0 | 91.0 | True | 15.51 |  |  |
| 014259 | open | 2026-12-25 | tr_nav | 0.06 | 0.23 | 10.42 | 10.95 | 12.55 | -0.17 | -0.03 | 18.93 | True | True | 百嘉百兴纯债债券A | 96.3 | False | 81.8 |  | 019349 | 88.0 | 73.0 | True | 19.09 |  |  |
| 005947 | open | 2026-12-25 | tr_nav | -2.0 | 0.92 | 1.43 | 9.02 | 17.19 | -12.55 | -2.23 | 9.39 | False | True | 德邦民裕进取量化混合A | 83.7 | False | 81.1 |  | 019349 | 80.0 | 84.0 | True | 9.46 |  |  |
| 620001 | open | 2026-12-25 | tr_nav | -0.11 | 0.15 | 0.76 | -1.84 | 8.12 | -9.01 | -7.43 | 5.16 | False | True | 金元顺安宝石动力混合 | 83.7 | False | 72.7 |  | 019349 | 75.0 | 41.0 | False | 5.2 |  |  |
| 159985 | etf | 2026-12-25 | adj_close | 0.37 | -0.27 | -5.74 | 5.81 | 12.05 | -14.81 | -10.81 | 21.83 | False | False | 豆粕ETF华夏 | 87.1 | False | 59.6 |  | 159985 | 52.0 | 70.0 | True | 22.02 |  | 187.2 |
| 020613 | open | 2026-12-25 | tr_nav | 0.02 | 10.23 | 10.48 | 10.73 | 11.86 | -21.48 | -21.4 | 84.71 | False | True | 尚正中债0-3年政金债指数A | 89.6 | False | 51.6 | lottery-like daily jump | 020613 | 73.0 | 66.0 | True | 85.43 |  |  |
| 160326 | open | 2026-12-25 | tr_nav | -3.04 | -3.17 | -11.37 | -12.61 | 0.15 | -19.15 | -16.72 | 21.64 | False | False | 华夏优选配置股票(FOF-LOF)A | 85.2 | False | 45.3 |  | 160326 | 38.0 | 36.0 | False | 21.82 |  |  |
| 009477 | open | 2026-12-25 | tr_nav | -1.43 | -0.48 | -14.9 | -11.72 | -19.66 | -37.93 | -36.03 | 22.92 | False | False | 中银上海金ETF联接基金A | 88.2 | False | 37.4 |  | 009477 | 10.0 | 53.0 | False | 23.11 |  |  |
| 159980 | etf | 2026-12-25 | adj_close | -0.16 | -3.52 | -15.29 | -9.5 | -3.52 | -20.72 | -18.92 | 20.22 | False | False | 有色ETF大成 | 83.4 | False | 37.0 |  | 159980 | 1.0 | 47.0 | False | 20.39 |  | 186.1 |

## Theme ETFs

| theme | code | name | r_1w | r_4w | r_12w | off_52w_high | premium_pct | shares_chg_5d_pct | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|---|---|---|
| broad_large | 510300 | 沪深300ETF华泰柏瑞 | -2.45 | -4.42 | -11.89 | -21.86 |  | 7.33 | 34.9 |  | 019349 |
| broad_mid | 510500 | 中证500ETF南方 | -2.33 | -0.61 | -16.8 | -29.52 |  | -1.69 | 32.1 |  | 159530 |
| growth_chinext | 159915 | 创业板ETF易方达 | -6.21 | -10.72 | -33.39 | -49.81 |  |  | 13.1 |  | 588170 |
| star_tech | 588000 | 科创50ETF华夏 | -7.56 | -9.54 | -23.58 | -44.16 |  | 0.94 | 34.6 |  | 588170 |
| semis | 512480 | 半导体ETF国联安 | -9.45 | -4.96 | -28.84 | -51.55 |  | 1.41 | 25.7 | lottery-like daily jump | 588170 |
| semis | 159995 | 芯片ETF华夏 | -10.03 | -5.62 | -30.3 | -53.45 |  |  | 21.6 | lottery-like daily jump | 588170 |
| ai_compute | 159819 | 人工智能ETF易方达 | -7.75 | -5.77 | -27.75 | -42.97 |  |  | 24.8 | lottery-like daily jump | 159530 |
| ai_compute | 515880 | 通信ETF国泰 | -13.6 | -14.01 | -46.69 | -61.55 |  | -2.72 | 12.5 | lottery-like daily jump | 515880 |
| brokers | 512880 | 证券ETF国泰 | 0.21 | -4.77 | -8.41 | -25.51 |  | -1.72 | 47.4 |  | 512070 |
| banks | 512800 | 银行ETF华宝 | 2.35 | 0.22 | 9.06 | -1.29 |  | 0.97 | 83.4 |  | 019349 |
| dividend | 510880 | 红利ETF华泰柏瑞 | 0.58 | 2.21 | 3.37 | -0.83 |  | 0.41 | 79.5 |  | 019349 |
| gold | 518880 | 黄金ETF华安 | -1.54 | -0.46 | -15.71 | -37.78 |  | -0.39 | 35.9 |  | 009477 |
| gov_bonds | 511010 | 国债ETF国泰 | -0.14 | 0.36 | 0.78 | -0.23 |  | 6.42 | 85.7 |  | 019349 |
| new_energy_ev | 515030 | 新能源车ETF华夏 | 0.08 | -0.41 | -16.64 | -44.28 |  | 1.04 | 24.7 |  | 515030 |
| new_energy_ev | 516160 | 新能源ETF南方 | -1.92 | -4.8 | -21.19 | -47.24 |  | -1.48 | 18.4 |  | 515030 |
| solar | 515790 | 光伏ETF华泰柏瑞 | -3.92 | -7.26 | -22.6 | -48.18 |  | 1.03 | 18.1 |  | 515790 |
| healthcare | 512010 | 医药ETF易方达 | -0.52 | -1.8 | 1.6 | -7.07 |  | -0.7 | 73.1 |  | 512010 |
| healthcare | 512170 | 医疗ETF华宝 | 0.0 | 0.9 | -1.17 | -13.59 |  | -0.04 | 62.5 |  | 512010 |
| consumer | 159928 | 消费ETF汇添富 | -0.14 | 4.75 | 12.69 | -10.23 |  |  | 80.7 |  | 019349 |
| consumer | 512690 | 酒ETF鹏华 | 0.43 | 7.78 | 15.44 | -17.08 |  | -0.81 | 71.4 |  | 512010 |
| defense | 512660 | 军工ETF国泰 | -1.48 | -1.58 | -17.27 | -44.47 |  | 0.0 | 29.3 |  | 512660 |
| real_estate | 512200 | 房地产ETF南方 | -5.54 | -4.07 | -21.32 | -38.38 |  | -7.42 | 34.7 |  | 512200 |

## Base rates for p_up

How often a fund in each composite band beat the CSI 300 over the next 4 weeks in the backtest. Start each call's p_up here. Watchlist themes and their products: themes.md.

| composite_band | fund_weeks | beat_csi300_pct | avg_excess_4w_pct |
|---|---|---|---|
| all | 20488 | 49.8 | 0.31 |
| 0-20 | 792 | 46.6 | 0.21 |
| 20-40 | 5659 | 47.6 | 0.15 |
| 40-60 | 7139 | 49.3 | 0.36 |
| 60-80 | 5281 | 51.2 | 0.41 |
| 80-100 | 1617 | 56.0 | 0.44 |
