# Fact sheets 2026-W49 (data as of 2026-12-04, built 2026-12-06 11:19 HKT)

Data ready: **True** (last good fund snapshot 2026-12-04; missing history: none).

Returns in %: r_1w=5 trading days, r_4w=20, r_12w=60, r_26w=120, r_52w=250. Prices are adjusted for splits and dividends (ETF/LOF) or total-return NAV (open funds); basis says which. pnl_pct uses the raw latest price.

Signals: composite = 0-100 weighted percentile of the live signals (trend, reversal, lottery, crowding, low volatility) across ~60 sector and broad ETFs plus holdings and candidates; higher is better. crowded = reasons not to add now. cluster = the highest-ranked fund it moves with (60-day correlation of market-relative returns above the threshold); funds sharing a cluster are one bet. Details: journal/signal_health.md.

## Market regime: **risk-off**

| label | score | votes | sh000300_ma200_gap_pct | sh000300_r_12w_pct | sh000905_ma200_gap_pct | sh000905_r_12w_pct | breadth_above_ma200_pct | breadth_n |
|---|---|---|---|---|---|---|---|---|
| risk-off | 0.0 | 5 | -12.28 | -12.01 | -17.71 | -17.28 | 17.6 | 51 |

Signal weight multipliers from the backtest: {'trend_12w': 0.5, 'trend_26w': 0.5, 'ma200_gap': 0.5, 'rev_1w': 0.0, 'rev_4w': 0.0, 'max_20d': 0.5, 'turnover_surge': 0.0, 'low_vol': 0.5}. Backtest status: {'trend_12w': 'unproven', 'trend_26w': 'unproven', 'ma200_gap': 'unproven', 'rev_1w': 'rejected', 'rev_4w': 'rejected', 'max_20d': 'unproven', 'turnover_surge': 'rejected', 'low_vol': 'unproven', 'legacy_screen': 'unproven'}.

## Holdings

_none_

## Rules-only calls (the baseline your calls are graded against)

Target weights: core {'511010': 25.0, '510880': 17.4, '510300': 15.9, '518880': 11.7}, satellite {}, unallocated 30.0%. risk-off regime: satellite sleeve left unallocated (hold bonds or cash)

| code | action | current_weight_pct | target_weight_pct | reason | name | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|
| 511010 | buy | 0.0 | 25.0 | core sleeve | 国债ETF国泰 | 86.0 |  | 004727 |
| 510880 | buy | 0.0 | 17.4 | core sleeve | 红利ETF华泰柏瑞 | 74.5 |  | 004727 |
| 510300 | buy | 0.0 | 15.9 | core sleeve | 沪深300ETF华泰柏瑞 | 34.9 |  | 004727 |
| 518880 | buy | 0.0 | 11.7 | core sleeve | 黄金ETF华安 | 29.1 |  | 518880 |

## Candidates (pre-screened, not held)

| code | kind | last_date | basis | r_1w | r_4w | r_12w | r_26w | r_52w | max_dd_52w | off_52w_high | vol_60d_ann | above_ma20 | above_ma60 | name | screen_score | chase_warning | composite | crowded | cluster | trend_12w_rank | trend_26w_rank | above_ma200 | vol60_pct | premium_pct | turnover_cny_m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 004727 | open | 2026-12-04 | tr_nav | -0.02 | 0.4 | 1.81 | 29.26 | 44.84 | -11.98 | -0.76 | 3.25 | False | True | 先锋聚优C | 92.1 | False | 96.7 |  | 004727 | 95.0 | 100.0 | True | 3.28 |  |  |
| 020435 | open | 2026-12-04 | tr_nav | -0.09 | 2.28 | 4.48 | 10.94 | 17.93 | -7.43 | -0.26 | 6.95 | True | True | 金信智能中国2025混合C | 88.3 | False | 96.5 |  | 004727 | 100.0 | 99.0 | True | 7.01 |  |  |
| 008298 | open | 2026-12-04 | tr_nav | -0.41 | 3.34 | 8.07 | 13.26 | 9.92 | -12.35 | -1.98 | 13.73 | True | True | 华夏中证银行ETF联接A | 90.9 | False | 91.6 |  | 004727 | 99.0 | 96.0 | True | 13.85 |  |  |
| 004597 | open | 2026-12-04 | tr_nav | -0.4 | 3.33 | 7.99 | 13.3 | 9.64 | -12.62 | -2.0 | 13.74 | True | True | 南方中证银行ETF发起联接A | 90.7 | False | 90.9 |  | 004727 | 98.0 | 97.0 | True | 13.85 |  |  |
| 516310 | etf | 2026-12-04 | adj_close | -0.46 | 3.57 | 8.48 | 13.2 | 9.67 | -12.97 | -1.89 | 15.12 | True | True | 银行ETF易方达 | 90.9 | False | 89.9 |  | 004727 | 97.0 | 95.0 | True | 15.25 |  | 214.2 |
| 320018 | open | 2026-12-04 | tr_nav | 0.07 | 2.2 | 5.82 | 10.65 | 10.9 | -16.15 | -1.12 | 11.82 | True | True | 诺安新动力灵活配置混合A | 90.3 | False | 89.5 |  | 004727 | 91.0 | 92.0 | True | 11.92 |  |  |
| 005932 | open | 2026-12-04 | tr_nav | 0.2 | -0.34 | 4.91 | 5.36 | 6.58 | -0.58 | -0.34 | 8.86 | True | True | 国联恒裕纯债C | 89.3 | False | 88.7 |  | 004727 | 92.0 | 81.0 | True | 8.93 |  |  |
| 008723 | open | 2026-12-04 | tr_nav | 0.48 | -1.51 | 1.8 | 4.72 | 2.69 | -4.72 | -1.51 | 5.09 | False | True | 永赢鑫享混合A | 90.1 | False | 88.1 |  | 004727 | 87.0 | 85.0 | True | 5.14 |  |  |
| 014259 | open | 2026-12-04 | tr_nav | 0.05 | 0.19 | 10.39 | 10.92 | 12.42 | -0.17 | 0.0 | 18.93 | True | True | 百嘉百兴纯债债券A | 92.9 | False | 86.8 |  | 004727 | 94.0 | 82.0 | True | 19.09 |  |  |
| 162212 | open | 2026-12-04 | tr_nav | -0.84 | -1.47 | 1.92 | 6.55 | 11.28 | -11.11 | -2.32 | 9.3 | False | True | 宏利红利先锋混合A | 90.6 | False | 86.3 |  | 004727 | 88.0 | 83.0 | True | 9.38 |  |  |
| 519056 | open | 2026-12-04 | tr_nav | -0.86 | -2.21 | -1.22 | 9.84 | 22.98 | -28.27 | -21.69 | 10.54 | False | False | 海富通内需热点混合 | 90.6 | False | 84.5 |  | 004727 | 77.0 | 91.0 | True | 10.63 |  |  |
| 005937 | open | 2026-12-04 | tr_nav | 0.77 | 0.85 | 2.1 | 10.28 | 20.54 | -8.08 | -2.05 | 13.13 | False | True | 工银精选金融地产混合A | 90.0 | False | 83.7 |  | 004727 | 81.0 | 87.0 | True | 13.25 |  |  |
| 630007 | open | 2026-12-04 | tr_nav | -0.06 | -1.05 | -0.7 | 3.73 | 14.72 | -3.74 | -3.37 | 2.78 | False | False | 华商稳健双利债券A | 88.8 | False | 83.3 |  | 004727 | 60.0 | 98.0 | True | 2.81 |  |  |
| 620001 | open | 2026-12-04 | tr_nav | -0.27 | -1.4 | -0.38 | -2.76 | 7.95 | -9.01 | -7.82 | 5.21 | False | False | 金元顺安宝石动力混合 | 89.4 | False | 71.4 |  | 004727 | 78.0 | 38.0 | False | 5.25 |  |  |
| 004075 | open | 2026-12-04 | tr_nav | -2.19 | -4.88 | -3.73 | 29.37 | 9.52 | -20.21 | -12.23 | 37.95 | False | False | 交银医药创新股票A | 90.7 | False | 68.3 |  | 004075 | 76.0 | 88.0 | True | 38.27 |  |  |
| 000960 | open | 2026-12-04 | tr_nav | -4.34 | -8.15 | -5.01 | 38.42 | 25.86 | -25.14 | -20.26 | 51.21 | False | False | 招商医药健康产业股票 | 94.4 | False | 64.2 | lottery-like daily jump | 004075 | 80.0 | 86.0 | True | 51.64 |  |  |
| 011373 | open | 2026-12-04 | tr_nav | -3.52 | -9.09 | -10.02 | 36.38 | 16.82 | -26.66 | -22.53 | 50.02 | False | False | 招商前沿医疗保健股票A | 88.7 | False | 61.1 | lottery-like daily jump | 004075 | 71.0 | 84.0 | True | 50.44 |  |  |
| 160326 | open | 2026-12-04 | tr_nav | 0.09 | -2.53 | -9.1 | -9.33 | 6.95 | -19.15 | -13.92 | 21.34 | True | False | 华夏优选配置股票(FOF-LOF)A | 82.9 | True | 47.3 |  | 160326 | 38.0 | 43.0 | False | 21.52 |  |  |
| 005976 | open | 2026-12-03 | tr_nav | 0.15 | -0.42 | -1.07 | -1.67 | 0.75 | -3.42 | -3.27 | 1.29 | False | False | 长信稳进资产配置(FOF) | 90.0 | False | 45.8 |  | 004727 | 13.0 | 9.0 | False | 1.29 |  |  |
| 159980 | etf | 2026-12-04 | adj_close | -2.73 | -9.12 | -14.4 | -11.84 | 3.23 | -20.55 | -18.25 | 19.86 | False | False | 有色ETF大成 | 85.3 | False | 40.4 |  | 159980 | 15.0 | 40.0 | False | 20.03 |  | 570.8 |

## Theme ETFs

| theme | code | name | r_1w | r_4w | r_12w | off_52w_high | premium_pct | shares_chg_5d_pct | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|---|---|---|
| broad_large | 510300 | 沪深300ETF华泰柏瑞 | -1.97 | -1.07 | -11.71 | -19.86 |  |  | 34.9 |  | 004727 |
| broad_mid | 510500 | 中证500ETF南方 | 0.64 | -2.78 | -17.17 | -28.64 |  |  | 30.7 | lottery-like daily jump | 588710 |
| growth_chinext | 159915 | 创业板ETF易方达 | -4.09 | -4.44 | -28.83 | -46.08 |  |  | 16.5 | lottery-like daily jump | 588710 |
| star_tech | 588000 | 科创50ETF华夏 | -0.35 | 8.75 | -15.33 | -38.48 |  |  | 38.3 | lottery-like daily jump | 588710 |
| semis | 512480 | 半导体ETF国联安 | 7.18 | 5.94 | -18.23 | -45.36 |  |  | 32.5 | lottery-like daily jump | 588710 |
| semis | 159995 | 芯片ETF华夏 | 7.89 | 8.41 | -19.1 | -46.78 |  |  | 30.2 | lottery-like daily jump | 588710 |
| ai_compute | 159819 | 人工智能ETF易方达 | 2.66 | 2.14 | -19.92 | -37.86 |  |  | 30.4 | lottery-like daily jump | 159530 |
| ai_compute | 515880 | 通信ETF国泰 | 0.24 | 4.2 | -34.67 | -55.18 |  |  | 16.6 | lottery-like daily jump | 515880 |
| brokers | 512880 | 证券ETF国泰 | -4.27 | -4.65 | -12.3 | -25.12 |  |  | 52.2 |  | 512880 |
| banks | 512800 | 银行ETF华宝 | -0.33 | 3.76 | 8.33 | -1.83 |  |  | 88.9 |  | 004727 |
| dividend | 510880 | 红利ETF华泰柏瑞 | -0.65 | 0.06 | -1.83 | -3.6 |  |  | 74.5 |  | 004727 |
| gold | 518880 | 黄金ETF华安 | -0.17 | -10.0 | -18.42 | -37.6 |  |  | 29.1 |  | 518880 |
| gov_bonds | 511010 | 国债ETF国泰 | 0.21 | 0.1 | 0.7 | -0.02 |  |  | 86.0 |  | 004727 |
| new_energy_ev | 515030 | 新能源车ETF华夏 | -2.6 | -12.28 | -23.76 | -45.5 |  |  | 18.4 | lottery-like daily jump | 512580 |
| new_energy_ev | 516160 | 新能源ETF南方 | -2.83 | -12.91 | -23.12 | -46.14 |  |  | 17.7 | lottery-like daily jump | 512580 |
| solar | 515790 | 光伏ETF华泰柏瑞 | -2.27 | -13.64 | -20.25 | -45.39 |  |  | 20.9 |  | 515790 |
| healthcare | 512010 | 医药ETF易方达 | -1.03 | -2.29 | 1.32 | -6.34 |  |  | 78.2 |  | 512010 |
| healthcare | 512170 | 医疗ETF华宝 | -1.8 | -6.02 | -3.24 | -15.9 |  |  | 68.2 |  | 512010 |
| consumer | 159928 | 消费ETF汇添富 | 2.88 | 0.99 | 7.52 | -13.75 |  |  | 78.0 |  | 004727 |
| consumer | 512690 | 酒ETF鹏华 | 5.03 | 2.46 | 9.03 | -21.27 |  |  | 71.2 |  | 004727 |
| defense | 512660 | 军工ETF国泰 | 2.21 | -5.0 | -14.91 | -42.33 |  |  | 28.4 | lottery-like daily jump | 512660 |
| real_estate | 512200 | 房地产ETF南方 | 1.36 | -8.49 | -14.06 | -34.89 |  |  | 37.5 |  | 512200 |

## Base rates for p_up

How often a fund in each composite band beat the CSI 300 over the next 4 weeks in the backtest. Start each call's p_up here. Watchlist themes and their products: themes.md.

| composite_band | fund_weeks | beat_csi300_pct | avg_excess_4w_pct |
|---|---|---|---|
| all | 20365 | 49.7 | 0.31 |
| 0-20 | 776 | 46.8 | 0.22 |
| 20-40 | 5623 | 47.6 | 0.14 |
| 40-60 | 7118 | 49.3 | 0.36 |
| 60-80 | 5247 | 51.0 | 0.39 |
| 80-100 | 1601 | 55.7 | 0.42 |
