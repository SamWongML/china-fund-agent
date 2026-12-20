# Fact sheets 2026-W51 (data as of 2026-12-18, built 2026-12-20 09:05 HKT)

Data ready: **True** (last good fund snapshot 2026-12-18; missing history: none).

Returns in %: r_1w=5 trading days, r_4w=20, r_12w=60, r_26w=120, r_52w=250. Prices are adjusted for splits and dividends (ETF/LOF) or total-return NAV (open funds); basis says which. pnl_pct uses the raw latest price.

Signals: composite = 0-100 weighted percentile of the live signals (trend, reversal, lottery, crowding, low volatility) across ~60 sector and broad ETFs plus holdings and candidates; higher is better. crowded = reasons not to add now. cluster = the highest-ranked fund it moves with (60-day correlation of market-relative returns above the threshold); funds sharing a cluster are one bet. Details: journal/signal_health.md.

## Market regime: **risk-off**

| label | score | votes | sh000300_ma200_gap_pct | sh000300_r_12w_pct | sh000905_ma200_gap_pct | sh000905_r_12w_pct | breadth_above_ma200_pct | breadth_n |
|---|---|---|---|---|---|---|---|---|
| risk-off | 0.0 | 5 | -11.93 | -10.53 | -15.92 | -15.38 | 21.6 | 51 |

Signal weight multipliers from the backtest: {'trend_12w': 0.5, 'trend_26w': 0.5, 'ma200_gap': 0.5, 'rev_1w': 0.0, 'rev_4w': 0.0, 'max_20d': 0.5, 'turnover_surge': 0.0, 'low_vol': 0.5}. Backtest status: {'trend_12w': 'unproven', 'trend_26w': 'unproven', 'ma200_gap': 'unproven', 'rev_1w': 'rejected', 'rev_4w': 'rejected', 'max_20d': 'unproven', 'turnover_surge': 'rejected', 'low_vol': 'unproven', 'legacy_screen': 'unproven'}.

## Holdings

_none_

## Rules-only calls (the baseline your calls are graded against)

Target weights: core {'511010': 25.0, '510880': 18.4, '510300': 15.8, '518880': 10.8}, satellite {}, unallocated 30.0%. risk-off regime: satellite sleeve left unallocated (hold bonds or cash)

| code | action | current_weight_pct | target_weight_pct | reason | name | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|
| 511010 | buy | 0.0 | 25.0 | core sleeve | 国债ETF国泰 | 85.7 |  | 004441 |
| 510880 | buy | 0.0 | 18.4 | core sleeve | 红利ETF华泰柏瑞 | 75.7 |  | 004441 |
| 510300 | buy | 0.0 | 15.8 | core sleeve | 沪深300ETF华泰柏瑞 | 31.6 |  | 004441 |
| 518880 | buy | 0.0 | 10.8 | core sleeve | 黄金ETF华安 | 32.1 |  | 518880 |

## Candidates (pre-screened, not held)

| code | kind | last_date | basis | r_1w | r_4w | r_12w | r_26w | r_52w | max_dd_52w | off_52w_high | vol_60d_ann | above_ma20 | above_ma60 | name | screen_score | chase_warning | composite | crowded | cluster | trend_12w_rank | trend_26w_rank | above_ma200 | vol60_pct | premium_pct | turnover_cny_m | shares_chg_5d_pct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 004441 | open | 2026-12-18 | tr_nav | -0.44 | 1.62 | 5.97 | 7.49 | 9.35 | -1.45 | -0.77 | 5.38 | True | True | 富荣富兴纯债A | 89.4 | False | 96.0 |  | 004441 | 100.0 | 99.0 | True | 5.43 |  |  |  |
| 020435 | open | 2026-12-18 | tr_nav | -0.65 | -1.41 | 3.56 | 10.03 | 15.99 | -7.43 | -1.41 | 6.38 | False | True | 金信智能中国2025混合C | 92.5 | False | 94.8 |  | 004441 | 91.0 | 100.0 | True | 6.44 |  |  |  |
| 320018 | open | 2026-12-18 | tr_nav | -0.95 | -1.96 | 7.0 | 19.53 | 9.49 | -16.15 | -1.96 | 11.23 | False | True | 诺安新动力灵活配置混合A | 93.5 | False | 92.3 |  | 004441 | 92.0 | 98.0 | True | 11.32 |  |  |  |
| 202005 | open | 2026-12-18 | tr_nav | -1.24 | -1.81 | 8.63 | 17.49 | 9.76 | -12.56 | -1.81 | 12.25 | False | True | 南方成份精选混合A | 93.7 | False | 91.3 |  | 004441 | 96.0 | 95.0 | True | 12.35 |  |  |  |
| 004357 | open | 2026-12-18 | tr_nav | -0.71 | -0.57 | 8.94 | 17.76 | 7.28 | -13.63 | -1.43 | 11.67 | True | True | 南方智慧混合 | 91.4 | False | 91.3 |  | 004441 | 97.0 | 92.0 | True | 11.77 |  |  |  |
| 004597 | open | 2026-12-18 | tr_nav | -0.9 | -3.19 | 6.71 | 18.91 | 8.86 | -10.83 | -3.51 | 12.84 | False | True | 南方中证银行ETF发起联接A | 95.1 | False | 90.5 |  | 004441 | 90.0 | 93.0 | True | 12.95 |  |  |  |
| 008298 | open | 2026-12-18 | tr_nav | -0.92 | -3.21 | 6.69 | 18.76 | 9.13 | -10.47 | -3.54 | 12.86 | False | True | 华夏中证银行ETF联接A | 95.2 | False | 89.4 |  | 004441 | 89.0 | 91.0 | True | 12.97 |  |  |  |
| 002334 | open | 2026-12-18 | tr_nav | -0.38 | 1.05 | 4.55 | 17.08 | 13.19 | -9.37 | -1.11 | 9.46 | True | True | 汇丰晋信大盘波动股票A | 88.2 | False | 88.6 |  | 004441 | 84.0 | 97.0 | True | 9.54 |  |  |  |
| 515020 | etf | 2026-12-18 | adj_close | -1.08 | -3.47 | 6.62 | 19.22 | 9.36 | -10.77 | -3.77 | 13.88 | False | True | 银行ETF华夏 | 95.8 | False | 88.1 |  | 004441 | 87.0 | 90.0 | True | 14.0 |  | 175.1 | -2.49 |
| 024963 | open | 2026-12-18 | tr_nav | -0.14 | 0.37 | 1.47 | 2.75 | 7.19 | -1.42 | -0.34 | 3.85 | True | True | 宏利集享债券C | 90.0 | False | 86.7 |  | 004441 | 79.0 | 87.0 | True | 3.89 |  |  |  |
| 180012 | open | 2026-12-18 | tr_nav | -1.14 | -1.96 | 7.41 | 21.3 | 5.23 | -19.76 | -2.02 | 14.69 | False | True | 银华富裕主题混合A | 92.6 | False | 86.0 |  | 004441 | 88.0 | 89.0 | True | 14.82 |  |  |  |
| 630007 | open | 2026-12-18 | tr_nav | -0.5 | 0.15 | 0.59 | -1.16 | 13.86 | -3.74 | -2.7 | 3.11 | True | False | 华商稳健双利债券A | 90.5 | False | 83.5 |  | 004441 | 78.0 | 77.0 | True | 3.13 |  |  |  |
| 014259 | open | 2026-12-18 | tr_nav | 0.03 | 0.18 | 10.49 | 10.91 | 12.51 | -0.17 | -0.03 | 18.93 | True | True | 百嘉百兴纯债债券A | 95.0 | False | 81.5 |  | 004441 | 85.0 | 74.0 | True | 19.09 |  |  |  |
| 001195 | open | 2026-12-18 | tr_nav | -2.77 | 0.89 | 4.09 | 12.92 | 0.17 | -21.67 | -10.88 | 16.32 | True | True | 工银农业产业股票 | 85.7 | False | 77.6 |  | 004441 | 80.0 | 80.0 | True | 16.46 |  |  |  |
| 011911 | open | 2026-12-18 | tr_nav | -2.85 | 3.56 | 3.77 | 17.57 | 3.66 | -19.27 | -4.0 | 21.48 | True | True | 华夏消费优选混合A | 92.5 | False | 75.2 |  | 512690 | 77.0 | 82.0 | True | 21.66 |  |  |  |
| 620001 | open | 2026-12-18 | tr_nav | -0.23 | -0.27 | 0.83 | -2.97 | 8.07 | -9.01 | -7.32 | 5.27 | True | True | 金元顺安宝石动力混合 | 90.6 | False | 68.2 |  | 004441 | 76.0 | 26.0 | False | 5.32 |  |  |  |
| 159985 | etf | 2026-12-18 | adj_close | -1.36 | 4.31 | -8.22 | 9.06 | 11.64 | -14.81 | -11.14 | 21.9 | False | False | 豆粕ETF华夏 | 87.7 | False | 59.1 |  | 159985 | 43.0 | 70.0 | True | 22.09 |  | 311.1 |  |
| 160326 | open | 2026-12-18 | tr_nav | -0.14 | 4.37 | -8.35 | -13.53 | 1.71 | -19.15 | -14.11 | 21.57 | True | False | 华夏优选配置股票(FOF-LOF)A | 88.3 | False | 44.6 |  | 160326 | 34.0 | 42.0 | False | 21.76 |  |  |  |
| 014092 | open | 2026-12-18 | tr_nav | -0.14 | 4.34 | -8.46 | -13.73 | 1.3 | -19.32 | -14.31 | 21.56 | True | False | 华夏优选配置股票(FOF)C | 85.3 | False | 43.6 |  | 160326 | 32.0 | 41.0 | False | 21.74 |  |  |  |
| 159980 | etf | 2026-12-18 | adj_close | 0.44 | -2.28 | -14.21 | -9.17 | -4.01 | -20.72 | -18.78 | 20.1 | False | False | 有色ETF大成 | 94.7 | False | 32.6 |  | 159980 | 1.0 | 31.0 | False | 20.27 |  | 358.9 |  |

## Theme ETFs

| theme | code | name | r_1w | r_4w | r_12w | off_52w_high | premium_pct | shares_chg_5d_pct | composite | crowded | cluster |
|---|---|---|---|---|---|---|---|---|---|---|---|
| broad_large | 510300 | 沪深300ETF华泰柏瑞 | 0.27 | 1.49 | -10.02 | -19.9 |  | 6.21 | 31.6 |  | 004441 |
| broad_mid | 510500 | 中证500ETF南方 | -0.24 | 7.67 | -15.15 | -27.84 |  | -0.29 | 30.7 | lottery-like daily jump | 159530 |
| growth_chinext | 159915 | 创业板ETF易方达 | 0.6 | 5.47 | -29.14 | -46.48 |  |  | 10.7 | lottery-like daily jump | 588710 |
| star_tech | 588000 | 科创50ETF华夏 | -0.77 | 8.92 | -16.51 | -39.59 |  | 1.58 | 34.6 | lottery-like daily jump | 512720 |
| semis | 512480 | 半导体ETF国联安 | -0.37 | 7.92 | -19.68 | -46.49 |  | 1.2 | 29.8 | lottery-like daily jump | 588710 |
| semis | 159995 | 芯片ETF华夏 | 0.0 | 7.74 | -21.27 | -48.26 |  |  | 27.2 | lottery-like daily jump | 588710 |
| ai_compute | 159819 | 人工智能ETF易方达 | 1.92 | 11.2 | -19.49 | -38.17 |  |  | 27.7 | lottery-like daily jump | 159530 |
| ai_compute | 515880 | 通信ETF国泰 | 4.23 | 15.75 | -38.92 | -55.5 |  | 4.34 | 12.3 | lottery-like daily jump | 515880 |
| brokers | 512880 | 证券ETF国泰 | -1.04 | -2.55 | -8.25 | -25.66 |  | -0.18 | 45.4 |  | 512000 |
| banks | 512800 | 银行ETF华宝 | -0.89 | -3.46 | 6.81 | -3.56 |  | -3.92 | 86.5 |  | 004441 |
| dividend | 510880 | 红利ETF华泰柏瑞 | 1.11 | 0.61 | 3.08 | -1.4 |  | -1.81 | 75.7 |  | 004441 |
| gold | 518880 | 黄金ETF华安 | 0.67 | 3.31 | -15.05 | -36.8 |  | -0.58 | 32.1 |  | 518880 |
| gov_bonds | 511010 | 国债ETF国泰 | 0.06 | 0.43 | 0.98 | -0.09 |  | 0.67 | 85.7 |  | 004441 |
| new_energy_ev | 515030 | 新能源车ETF华夏 | 1.24 | 1.24 | -17.33 | -44.32 |  | -0.16 | 19.4 | lottery-like daily jump | 512580 |
| new_energy_ev | 516160 | 新能源ETF南方 | -0.11 | -0.27 | -20.66 | -46.2 |  | -1.86 | 14.2 | lottery-like daily jump | 512580 |
| solar | 515790 | 光伏ETF华泰柏瑞 | -0.93 | 0.47 | -19.55 | -46.07 |  | 1.17 | 18.5 |  | 515790 |
| healthcare | 512010 | 医药ETF易方达 | -1.29 | 2.41 | 2.96 | -6.59 |  | 0.21 | 74.0 |  | 512690 |
| healthcare | 512170 | 医疗ETF华宝 | -0.59 | 4.66 | 0.0 | -13.59 |  | -0.35 | 64.5 |  | 512170 |
| consumer | 159928 | 消费ETF汇添富 | -2.41 | 3.55 | 12.33 | -10.11 |  |  | 84.6 |  | 004441 |
| consumer | 512690 | 酒ETF鹏华 | -2.7 | 8.82 | 14.95 | -17.43 |  | -4.46 | 75.9 |  | 512690 |
| defense | 512660 | 军工ETF国泰 | -0.63 | 5.8 | -16.99 | -43.64 |  | -3.39 | 26.9 | lottery-like daily jump | 512660 |
| real_estate | 512200 | 房地产ETF南方 | -3.41 | 3.56 | -11.65 | -34.77 |  | 0.31 | 46.9 |  | 512200 |

## Base rates for p_up

How often a fund in each composite band beat the CSI 300 over the next 4 weeks in the backtest. Start each call's p_up here. Watchlist themes and their products: themes.md.

| composite_band | fund_weeks | beat_csi300_pct | avg_excess_4w_pct |
|---|---|---|---|
| all | 20447 | 49.7 | 0.31 |
| 0-20 | 786 | 46.7 | 0.23 |
| 20-40 | 5647 | 47.6 | 0.15 |
| 40-60 | 7133 | 49.3 | 0.36 |
| 60-80 | 5270 | 51.1 | 0.4 |
| 80-100 | 1611 | 55.8 | 0.42 |
