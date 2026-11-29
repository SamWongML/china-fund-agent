# Fact sheets 2026-W48 (data as of 2026-11-27, built 2026-11-29 11:06 HKT)

Data ready: **True** (last good fund snapshot 2026-11-27; missing history: none).

Returns in %: r_1w=5 trading days, r_4w=20, r_12w=60, r_26w=120, r_52w=250. Prices are adjusted for splits and dividends (ETF/LOF) or total-return NAV (open funds); basis says which. pnl_pct uses the raw latest price.

Signals: composite = 0-100 weighted percentile of the live signals (trend, reversal, lottery, crowding, low volatility) across ~60 sector and broad ETFs plus holdings and candidates; higher is better. crowded = reasons not to add now. cluster = the highest-ranked fund it moves with (60-day correlation of market-relative returns above the threshold); funds sharing a cluster are one bet. Details: journal/signal_health.md.

## Market regime: **risk-off**

| label | score | votes | sh000300_ma200_gap_pct | sh000300_r_12w_pct | sh000905_ma200_gap_pct | sh000905_r_12w_pct | breadth_above_ma200_pct | breadth_n |
|---|---|---|---|---|---|---|---|---|
| risk-off | 0.0 | 5 | -11.32 | -12.25 | -19.47 | -20.55 | 15.7 | 51 |

Signal weight multipliers from the backtest: {'trend_12w': 0.5, 'trend_26w': 0.5, 'ma200_gap': 0.5, 'rev_1w': 0.0, 'rev_4w': 0.0, 'max_20d': 0.5, 'turnover_surge': 0.0, 'low_vol': 0.5}. Backtest status: {'trend_12w': 'unproven', 'trend_26w': 'unproven', 'ma200_gap': 'unproven', 'rev_1w': 'rejected', 'rev_4w': 'rejected', 'max_20d': 'unproven', 'turnover_surge': 'rejected', 'low_vol': 'unproven', 'legacy_screen': 'unproven'}.

## Holdings

_none_

## Rules-only calls (the baseline your calls are graded against)

Target weights: core {'511010': 25.0, '510880': 17.5, '510300': 16.3, '518880': 11.3}, satellite {}, unallocated 29.9%. risk-off regime: satellite sleeve left unallocated (hold bonds or cash)

| code | action | current_weight_pct | target_weight_pct | reason | name | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|
| 511010 | buy | 0.0 | 25.0 | core sleeve |  | 85.8 |  | 004726 |
| 510880 | buy | 0.0 | 17.5 | core sleeve | 红利ETF华泰柏瑞 | 76.1 |  | 004726 |
| 510300 | buy | 0.0 | 16.3 | core sleeve | 沪深300ETF华泰柏瑞 | 31.2 |  | 004726 |
| 518880 | buy | 0.0 | 11.3 | core sleeve | 黄金ETF华安 | 29.1 |  | 009477 |

## Candidates (pre-screened, not held)

| code | kind | last_date | basis | r_1w | r_4w | r_12w | r_26w | r_52w | max_dd_52w | off_52w_high | vol_60d_ann | above_ma20 | above_ma60 | name | screen_score | chase_warning | composite | crowded | cluster | trend_12w_rank | trend_26w_rank | above_ma200 | vol60_pct | premium_pct | turnover_cny_m | shares_chg_5d_pct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 004726 | open | 2026-11-27 | tr_nav | -0.39 | 0.16 | 2.2 | 29.69 | 19.22 | -14.73 | -0.73 | 3.16 | False | True | 先锋聚优A | 90.2 | False | 96.8 |  | 004726 | 96.0 | 100.0 | True | 3.19 |  |  |  |
| 020435 | open | 2026-11-27 | tr_nav | -0.17 | 2.93 | 5.69 | 13.51 | 16.84 | -7.43 | -0.17 | 7.73 | True | True | 金信智能中国2025混合C | 86.9 | False | 94.5 |  | 004726 | 95.0 | 99.0 | True | 7.79 |  |  |  |
| 013138 | open | 2026-11-27 | tr_nav | -0.43 | -0.03 | 1.14 | 2.15 | 4.23 | -1.11 | -0.74 | 2.12 | False | True | 上银中债5-10年国开行债券指数A | 97.7 | False | 93.0 |  | 004726 | 94.0 | 94.0 | True | 2.14 |  |  |  |
| 004597 | open | 2026-11-27 | tr_nav | -1.28 | 2.17 | 11.09 | 16.99 | 9.69 | -13.0 | -1.61 | 14.16 | True | True | 南方中证银行ETF发起联接A | 89.0 | False | 91.2 |  | 004726 | 100.0 | 98.0 | True | 14.28 |  |  |  |
| 008298 | open | 2026-11-27 | tr_nav | -1.24 | 2.17 | 11.1 | 16.97 | 9.94 | -12.78 | -1.58 | 14.15 | True | True | 华夏中证银行ETF联接A | 89.0 | False | 91.1 |  | 004726 | 99.0 | 97.0 | True | 14.27 |  |  |  |
| 021266 | open | 2026-11-27 | tr_nav | -0.53 | 0.48 | 2.05 | 3.89 | 8.2 | -2.73 | -0.76 | 4.19 | False | True | 中信保诚稳悦债券D | 95.0 | False | 89.7 |  | 004726 | 88.0 | 90.0 | True | 4.22 |  |  |  |
| 020992 | open | 2026-11-27 | tr_nav | -0.46 | -0.23 | 1.0 | 1.52 | 3.84 | -1.01 | -0.9 | 2.15 | False | True | 华安中债7-10年国开债E | 96.2 | False | 89.5 |  | 004726 | 91.0 | 84.0 | True | 2.16 |  |  |  |
| 159887 | etf | 2026-11-27 | adj_close | -1.32 | 2.39 | 11.87 | 17.48 | 10.14 | -13.39 | -1.38 | 15.55 | True | True | 银行ETF富国 | 89.3 | False | 89.3 |  | 004726 | 98.0 | 96.0 | True | 15.68 | 0.05 | 122.6 |  |
| 320018 | open | 2026-11-27 | tr_nav | -1.19 | 0.56 | 7.07 | 10.74 | 9.35 | -16.15 | -1.19 | 11.84 | True | True | 诺安新动力灵活配置混合A | 87.3 | False | 89.2 |  | 004726 | 92.0 | 91.0 | True | 11.94 |  |  |  |
| 162212 | open | 2026-11-27 | tr_nav | -1.48 | 0.5 | 3.89 | 6.18 | 8.02 | -11.11 | -1.48 | 9.04 | False | True | 宏利红利先锋混合A | 88.8 | False | 89.0 |  | 004726 | 87.0 | 92.0 | True | 9.11 |  |  |  |
| 006961 | open | 2026-11-27 | tr_nav | -0.54 | -0.17 | 1.11 | 1.66 | 3.95 | -1.1 | -0.9 | 2.44 | False | True | 南方中债7-10年国开行债券指数A | 97.0 | False | 88.5 |  | 004726 | 90.0 | 83.0 | True | 2.46 |  |  |  |
| 002334 | open | 2026-11-27 | tr_nav | -0.33 | 0.35 | 2.99 | 8.94 | 9.36 | -9.37 | -2.29 | 9.85 | False | True | 汇丰晋信大盘波动股票A | 86.0 | False | 85.5 |  | 004726 | 82.0 | 89.0 | True | 9.93 |  |  |  |
| 021167 | open | 2026-11-27 | tr_nav | -1.36 | 2.12 | 4.49 | 7.1 | 2.65 | -11.96 | -1.36 | 9.95 | True | True | 中泰红利量化选股股票发起A | 84.0 | False | 85.0 |  | 004726 | 85.0 | 86.0 | True | 10.04 |  |  |  |
| 320020 | open | 2026-11-27 | tr_nav | -0.83 | 1.59 | 4.15 | 7.23 | 2.78 | -10.23 | -0.83 | 10.0 | True | True | 诺安策略精选股票A | 84.1 | False | 84.7 |  | 004726 | 84.0 | 85.0 | True | 10.08 |  |  |  |
| 005937 | open | 2026-11-27 | tr_nav | -1.76 | -0.75 | 3.46 | 10.12 | 16.91 | -8.08 | -2.79 | 13.46 | False | True | 工银精选金融地产混合A | 89.4 | False | 84.0 |  | 004726 | 83.0 | 87.0 | True | 13.58 |  |  |  |
| 000753 | open | 2026-11-27 | tr_nav | -0.55 | -0.48 | -0.42 | 0.23 | 2.24 | -0.74 | -0.67 | 1.4 | False | False | 华宝量化对冲混合A | 84.7 | False | 83.1 |  | 004726 | 74.0 | 78.0 | True | 1.42 |  |  |  |
| 288001 | open | 2026-11-27 | tr_nav | -0.82 | 0.45 | 0.5 | 6.32 | 11.01 | -21.7 | -11.53 | 11.26 | False | False | 华夏经典混合 | 88.4 | False | 78.9 |  | 004726 | 77.0 | 76.0 | True | 11.36 |  |  |  |
| 620001 | open | 2026-11-27 | tr_nav | -0.53 | 0.77 | -0.01 | -3.42 | 6.53 | -9.01 | -7.57 | 5.24 | False | False | 金元顺安宝石动力混合 | 80.8 | False | 73.7 |  | 004726 | 76.0 | 52.0 | False | 5.28 |  |  |  |
| 159985 | etf | 2026-11-27 | adj_close | 4.98 | 1.81 | -3.78 | 6.72 | 11.38 | -14.81 | -10.57 | 23.72 | True | False | 豆粕ETF华夏 | 80.3 | False | 65.3 |  | 159985 | 60.0 | 71.0 | True | 23.92 | -4.41 | 361.6 |  |
| 009477 | open | 2026-11-27 | tr_nav | 2.26 | -7.81 | -20.17 | -18.75 | -15.23 | -37.93 | -35.73 | 22.59 | False | False | 中银上海金ETF联接A | 85.6 | False | 30.2 |  | 009477 | 3.0 | 23.0 | False | 22.78 |  |  |  |

## Theme ETFs

| theme | code | name | r_1w | r_4w | r_12w | off_52w_high | premium_pct | shares_chg_5d_pct | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|---|---|---|
| broad_large | 510300 | 沪深300ETF华泰柏瑞 | 3.58 | 2.39 | -11.28 | -18.25 | -0.83 | 1.66 | 31.2 |  | 004726 |
| broad_mid | 510500 | 中证500ETF南方 | 5.8 | 1.57 | -19.68 | -29.09 | -1.16 | 12.83 | 27.7 | lottery-like daily jump | 159530 |
| growth_chinext | 159915 | 创业板ETF易方达 | 10.81 | 1.48 | -29.28 | -43.78 | -0.36 |  | 14.9 | 1-week gain; lottery-like daily jump | 588170 |
| star_tech | 588000 | 科创50ETF华夏 | 11.31 | 17.83 | -19.07 | -38.27 | -2.17 | 1.82 | 34.4 | 1-week gain; lottery-like daily jump | 588170 |
| semis | 512480 | 半导体ETF国联安 | 2.82 | 6.39 | -27.94 | -49.02 | 4.73 | 3.29 | 31.1 | lottery-like daily jump | 588170 |
| semis | 159995 | 芯片ETF华夏 | 2.7 | 6.77 | -29.21 | -50.68 | 4.76 |  | 27.4 | lottery-like daily jump | 588170 |
| ai_compute | 159819 | 人工智能ETF易方达 | 8.86 | 1.35 | -22.93 | -39.47 | 2.57 |  | 27.0 | 1-week gain; lottery-like daily jump | 159530 |
| ai_compute | 515880 | 通信ETF国泰 | 16.3 | -2.55 | -37.91 | -55.28 | 2.37 | -0.45 | 18.6 | 1-week gain; lottery-like daily jump | 515880 |
| brokers | 512880 | 证券ETF国泰 | 2.55 | 4.57 | -9.04 | -21.77 | -0.35 | -0.47 | 52.1 |  | 512070 |
| banks | 512800 | 银行ETF华宝 | -1.4 | 2.24 | 11.48 | -1.51 | 0.0 | -2.43 | 88.9 |  | 004726 |
| dividend | 510880 | 红利ETF华泰柏瑞 | -0.99 | -1.88 | -1.71 | -2.97 | 0.06 | -2.03 | 76.1 |  | 004726 |
| gold | 518880 | 黄金ETF华安 | 2.18 | -8.31 | -21.23 | -37.49 | 0.21 | -0.45 | 29.1 |  | 009477 |
| gov_bonds | 511010 |  | -0.08 | 0.13 | 0.56 | -0.11 |  |  | 85.8 |  | 004726 |
| new_energy_ev | 515030 | 新能源车ETF华夏 | 1.73 | -3.75 | -24.6 | -44.05 | -0.22 | -1.13 | 19.4 | lottery-like daily jump | 512580 |
| new_energy_ev | 516160 | 新能源ETF南方 | 2.74 | -1.57 | -24.76 | -44.58 | -0.32 | -1.82 | 17.0 | lottery-like daily jump | 512580 |
| solar | 515790 | 光伏ETF华泰柏瑞 | 4.09 | -1.2 | -21.87 | -44.13 | -0.08 | -2.1 | 17.9 |  | 515790 |
| healthcare | 512010 | 医药ETF易方达 | 3.74 | 2.92 | 0.52 | -5.37 | 0.0 | -0.64 | 70.1 |  | 512010 |
| healthcare | 512170 | 医疗ETF华宝 | 3.73 | -0.3 | -3.47 | -14.36 | 0.12 | 0.51 | 63.5 |  | 512010 |
| consumer | 159928 | 消费ETF汇添富 | -1.28 | 2.81 | 4.51 | -17.16 | 0.11 |  | 73.9 |  | 004726 |
| consumer | 512690 | 酒ETF鹏华 | 1.39 | 1.16 | 3.8 | -26.55 | -0.21 | 0.71 | 64.7 |  | 159865 |
| defense | 512660 | 军工ETF国泰 | 5.92 | -3.36 | -15.34 | -43.58 | -0.06 | -1.1 | 26.2 | lottery-like daily jump | 159227 |
| real_estate | 512200 | 房地产ETF南方 | 1.98 | -7.28 | -16.45 | -36.24 | 0.04 | -6.92 | 37.9 |  | 512200 |

## Base rates for p_up

How often a fund in each composite band beat the CSI 300 over the next 4 weeks in the backtest. Start each call's p_up here. Watchlist themes and their products: themes.md.

| composite_band | fund_weeks | beat_csi300_pct | avg_excess_4w_pct |
|---|---|---|---|
| all | 20324 | 49.7 | 0.31 |
| 0-20 | 773 | 47.0 | 0.25 |
| 20-40 | 5608 | 47.5 | 0.14 |
| 40-60 | 7110 | 49.4 | 0.37 |
| 60-80 | 5236 | 51.0 | 0.4 |
| 80-100 | 1597 | 55.5 | 0.41 |
