# Fact sheets 2026-W50 (data as of 2026-12-11, built 2026-12-13 17:44 HKT)

Data ready: **True** (last good fund snapshot 2026-12-11; missing history: none).

Returns in %: r_1w=5 trading days, r_4w=20, r_12w=60, r_26w=120, r_52w=250. Prices are adjusted for splits and dividends (ETF/LOF) or total-return NAV (open funds); basis says which. pnl_pct uses the raw latest price.

Signals: composite = 0-100 weighted percentile of the live signals (trend, reversal, lottery, crowding, low volatility) across ~60 sector and broad ETFs plus holdings and candidates; higher is better. crowded = reasons not to add now. cluster = the highest-ranked fund it moves with (60-day correlation of market-relative returns above the threshold); funds sharing a cluster are one bet. Details: journal/signal_health.md.

## Market regime: **risk-off**

| label | score | votes | sh000300_ma200_gap_pct | sh000300_r_12w_pct | sh000905_ma200_gap_pct | sh000905_r_12w_pct | breadth_above_ma200_pct | breadth_n |
|---|---|---|---|---|---|---|---|---|
| risk-off | 0.0 | 5 | -12.3 | -12.28 | -16.32 | -15.95 | 25.5 | 51 |

Signal weight multipliers from the backtest: {'trend_12w': 0.5, 'trend_26w': 0.5, 'ma200_gap': 0.5, 'rev_1w': 0.0, 'rev_4w': 0.0, 'max_20d': 0.5, 'turnover_surge': 0.0, 'low_vol': 0.5}. Backtest status: {'trend_12w': 'unproven', 'trend_26w': 'unproven', 'ma200_gap': 'unproven', 'rev_1w': 'rejected', 'rev_4w': 'rejected', 'max_20d': 'unproven', 'turnover_surge': 'rejected', 'low_vol': 'unproven', 'legacy_screen': 'unproven'}.

## Holdings

_none_

## Rules-only calls (the baseline your calls are graded against)

Target weights: core {'511010': 25.0, '510880': 18.3, '510300': 15.8, '518880': 10.9}, satellite {}, unallocated 30.0%. risk-off regime: satellite sleeve left unallocated (hold bonds or cash)

| code | action | current_weight_pct | target_weight_pct | reason | name | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|
| 511010 | buy | 0.0 | 25.0 | core sleeve | 国债ETF国泰 | 89.3 |  | 020435 |
| 510880 | buy | 0.0 | 18.3 | core sleeve | 红利ETF华泰柏瑞 | 74.8 |  | 020435 |
| 510300 | buy | 0.0 | 15.8 | core sleeve | 沪深300ETF华泰柏瑞 | 34.1 |  | 020435 |
| 518880 | buy | 0.0 | 10.9 | core sleeve | 黄金ETF华安 | 33.0 |  | 518880 |

## Candidates (pre-screened, not held)

| code | kind | last_date | basis | r_1w | r_4w | r_12w | r_26w | r_52w | max_dd_52w | off_52w_high | vol_60d_ann | above_ma20 | above_ma60 | name | screen_score | chase_warning | composite | crowded | cluster | trend_12w_rank | trend_26w_rank | above_ma200 | vol60_pct | premium_pct | turnover_cny_m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 020435 | open | 2026-12-11 | tr_nav | -0.5 | 0.52 | 3.76 | 10.21 | 15.94 | -7.43 | -0.76 | 6.54 | False | True | 金信智能中国2025混合C | 84.8 | False | 97.1 |  | 020435 | 100.0 | 99.0 | True | 6.59 |  |  |
| 006207 | open | 2026-12-11 | tr_nav | 0.29 | 0.47 | 1.34 | 2.5 | 5.09 | -1.58 | 0.0 | 1.15 | True | True | 泰康裕泰债券A | 83.6 | False | 93.8 |  | 020435 | 97.0 | 93.0 | True | 1.16 |  |  |
| 004726 | open | 2026-12-11 | tr_nav | -4.46 | -5.17 | -2.67 | 15.07 | 29.91 | -11.96 | -5.17 | 6.42 | False | False | 先锋聚优A | 86.3 | False | 93.6 |  | 020435 | 87.0 | 100.0 | True | 6.47 |  |  |
| 008298 | open | 2026-12-11 | tr_nav | -0.67 | 0.63 | 5.82 | 15.22 | 8.17 | -12.07 | -2.64 | 13.18 | False | True | 华夏中证银行ETF联接A | 85.5 | False | 93.0 |  | 020435 | 96.0 | 95.0 | True | 13.3 |  |  |
| 004597 | open | 2026-12-11 | tr_nav | -0.64 | 0.61 | 5.79 | 15.32 | 7.91 | -12.34 | -2.63 | 13.18 | False | True | 南方中证银行ETF发起联接A | 85.4 | False | 92.8 |  | 020435 | 95.0 | 96.0 | True | 13.29 |  |  |
| 159887 | etf | 2026-12-11 | adj_close | -1.0 | 1.02 | 6.09 | 15.62 | 8.03 | -12.5 | -2.63 | 14.83 | False | True | 银行ETF富国 | 85.9 | False | 90.4 |  | 020435 | 93.0 | 92.0 | True | 14.96 |  | 121.3 |
| 014259 | open | 2026-12-11 | tr_nav | 0.09 | 0.28 | 10.53 | 10.95 | 12.5 | -0.17 | 0.0 | 18.92 | True | True | 百嘉百兴纯债债券A | 97.1 | False | 89.2 |  | 020435 | 98.0 | 84.0 | True | 19.08 |  |  |
| 009893 | open | 2026-12-11 | tr_nav | 2.09 | 0.69 | 2.2 | 46.35 | 35.24 | -21.54 | -7.48 | 32.68 | True | False | 大摩优悦安和混合A | 84.2 | False | 77.2 |  | 009893 | 80.0 | 98.0 | True | 32.95 |  |  |
| 159985 | etf | 2026-12-11 | adj_close | 0.23 | 0.68 | -4.17 | 8.88 | 11.91 | -14.81 | -9.91 | 22.44 | True | False | 豆粕ETF华夏 | 87.6 | False | 70.8 |  | 159985 | 63.0 | 78.0 | True | 22.63 |  | 329.7 |
| 004075 | open | 2026-12-11 | tr_nav | 0.79 | -1.09 | -1.23 | 30.66 | 9.34 | -20.21 | -11.54 | 37.85 | True | False | 交银医药创新股票A | 82.4 | False | 70.4 |  | 009893 | 78.0 | 89.0 | True | 38.17 |  |  |
| 620001 | open | 2026-12-11 | tr_nav | 0.77 | -0.06 | 0.07 | -3.85 | 8.05 | -9.01 | -7.11 | 5.22 | True | True | 金元顺安宝石动力混合 | 83.4 | False | 70.1 |  | 020435 | 68.0 | 40.0 | False | 5.26 |  |  |
| 000523 | open | 2026-12-11 | tr_nav | 0.66 | -2.21 | -2.23 | 21.96 | 10.23 | -16.42 | -11.25 | 32.94 | True | False | 国投瑞银医疗保健混合A | 82.8 | False | 70.1 |  | 009893 | 73.0 | 87.0 | True | 33.22 |  |  |
| 022510 | open | 2026-12-11 | tr_nav | 2.85 | 1.57 | 2.58 | 2.01 | 5.65 | -15.95 | -2.63 | 32.79 | True | True | 鹏华丰盛债券A | 87.2 | False | 65.7 |  | 022510 | 79.0 | 66.0 | True | 33.07 |  |  |
| 000960 | open | 2026-12-11 | tr_nav | 0.69 | -4.35 | -5.75 | 36.8 | 25.06 | -25.14 | -19.71 | 50.55 | False | False | 招商医药健康产业股票 | 84.8 | False | 62.3 | lottery-like daily jump | 009893 | 70.0 | 88.0 | True | 50.97 |  |  |
| 006025 | open | 2026-12-11 | tr_nav | -2.89 | 1.33 | -2.55 | -1.85 | 52.22 | -29.23 | -22.41 | 42.83 | True | True | 诺安优化配置混合A | 86.3 | False | 61.6 | lottery-like daily jump | 006025 | 82.0 | 77.0 | True | 43.19 |  |  |
| 020613 | open | 2026-12-11 | tr_nav | 0.0 | 10.11 | 10.46 | 10.74 | 11.82 | -21.48 | -21.45 | 84.71 | True | True | 尚正中债0-3年政金债指数A | 89.9 | False | 56.2 | lottery-like daily jump | 020613 | 84.0 | 72.0 | True | 85.43 |  |  |
| 021491 | open | 2026-12-11 | tr_nav | -2.91 | -9.96 | 2.9 | -8.67 | -4.33 | -26.79 | -19.92 | 65.49 | False | False | 中航远见领航混合发起A | 88.4 | False | 54.1 | lottery-like daily jump | 021491 | 83.0 | 70.0 | False | 66.04 |  |  |
| 160326 | open | 2026-12-11 | tr_nav | -0.09 | -1.46 | -8.83 | -12.21 | 3.03 | -19.15 | -13.99 | 21.88 | True | False | 华夏优选配置股票(FOF-LOF)A | 86.7 | False | 49.5 |  | 160326 | 40.0 | 46.0 | False | 22.07 |  |  |
| 014092 | open | 2026-12-11 | tr_nav | -0.09 | -1.49 | -8.94 | -12.42 | 2.61 | -19.32 | -14.19 | 21.87 | True | False | 华夏优选配置股票(FOF)C | 83.6 | False | 49.1 |  | 160326 | 39.0 | 45.0 | False | 22.05 |  |  |
| 159980 | etf | 2026-12-11 | adj_close | -1.08 | -9.61 | -17.28 | -13.9 | -0.81 | -20.55 | -19.14 | 20.06 | False | False | 有色ETF大成 | 85.1 | False | 36.7 |  | 020435 | 4.0 | 32.0 | False | 20.23 |  | 394.7 |

## Theme ETFs

| theme | code | name | r_1w | r_4w | r_12w | off_52w_high | premium_pct | shares_chg_5d_pct | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|---|---|---|
| broad_large | 510300 | 沪深300ETF华泰柏瑞 | -0.32 | -0.39 | -11.91 | -20.11 |  |  | 34.1 |  | 020435 |
| broad_mid | 510500 | 中证500ETF南方 | 1.37 | 0.59 | -15.62 | -27.66 |  |  | 32.5 | lottery-like daily jump | 510500 |
| growth_chinext | 159915 | 创业板ETF易方达 | -1.35 | -4.26 | -30.38 | -46.8 |  |  | 13.4 | lottery-like daily jump | 006025 |
| star_tech | 588000 | 科创50ETF华夏 | -1.04 | 5.39 | -13.98 | -39.12 |  |  | 40.6 | lottery-like daily jump | 006025 |
| semis | 512480 | 半导体ETF国联安 | -1.71 | 1.77 | -17.32 | -46.29 |  |  | 38.4 | lottery-like daily jump | 006025 |
| semis | 159995 | 芯片ETF华夏 | -2.77 | 1.62 | -19.91 | -48.26 |  |  | 35.1 | lottery-like daily jump | 006025 |
| ai_compute | 159819 | 人工智能ETF易方达 | -2.38 | -3.22 | -20.31 | -39.34 |  |  | 33.3 | lottery-like daily jump | 006025 |
| ai_compute | 515880 | 通信ETF国泰 | -4.74 | -3.83 | -40.09 | -57.3 |  |  | 15.4 | lottery-like daily jump | 006025 |
| brokers | 512880 | 证券ETF国泰 | 0.31 | -1.53 | -11.46 | -24.88 |  |  | 45.0 |  | 512000 |
| banks | 512800 | 银行ETF华宝 | -0.88 | 0.56 | 5.74 | -2.7 |  |  | 89.4 |  | 020435 |
| dividend | 510880 | 红利ETF华泰柏瑞 | 1.16 | 1.13 | -1.76 | -2.49 |  |  | 74.8 |  | 020435 |
| gold | 518880 | 黄金ETF华安 | 0.61 | -6.05 | -17.73 | -37.22 |  |  | 33.0 |  | 518880 |
| gov_bonds | 511010 | 国债ETF国泰 | 0.23 | 0.42 | 0.97 | 0.0 |  |  | 89.3 |  | 020435 |
| new_energy_ev | 515030 | 新能源车ETF华夏 | 0.92 | -6.41 | -20.33 | -45.0 |  |  | 20.7 | lottery-like daily jump | 512580 |
| new_energy_ev | 516160 | 新能源ETF南方 | 0.0 | -7.23 | -22.37 | -46.14 |  |  | 18.5 | lottery-like daily jump | 512580 |
| solar | 515790 | 光伏ETF华泰柏瑞 | -0.31 | -7.74 | -20.3 | -45.56 |  |  | 20.6 |  | 515790 |
| healthcare | 512010 | 医药ETF易方达 | 1.04 | 1.84 | 5.15 | -5.37 |  |  | 81.8 |  | 020435 |
| healthcare | 512170 | 医疗ETF华宝 | 3.35 | 0.0 | 1.8 | -13.08 |  |  | 72.2 |  | 009893 |
| consumer | 159928 | 消费ETF汇添富 | 4.48 | 6.41 | 11.99 | -9.01 |  |  | 84.7 |  | 020435 |
| consumer | 512690 | 酒ETF鹏华 | 5.01 | 9.55 | 15.31 | -16.46 |  |  | 77.4 |  | 020435 |
| defense | 512660 | 军工ETF国泰 | -1.65 | -4.7 | -19.15 | -43.28 |  |  | 29.9 | lottery-like daily jump | 159206 |
| real_estate | 512200 | 房地产ETF南方 | 3.73 | -2.17 | -11.37 | -32.46 |  |  | 42.1 |  | 512200 |

## Base rates for p_up

How often a fund in each composite band beat the CSI 300 over the next 4 weeks in the backtest. Start each call's p_up here. Watchlist themes and their products: themes.md.

| composite_band | fund_weeks | beat_csi300_pct | avg_excess_4w_pct |
|---|---|---|---|
| all | 20406 | 49.7 | 0.3 |
| 0-20 | 781 | 46.5 | 0.19 |
| 20-40 | 5635 | 47.6 | 0.13 |
| 40-60 | 7125 | 49.3 | 0.36 |
| 60-80 | 5259 | 51.1 | 0.4 |
| 80-100 | 1606 | 55.9 | 0.42 |
