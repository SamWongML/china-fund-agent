# Source smoke test (2026-12-09 15:16 HKT)

36/39 sources reachable.

| source | ok | rows | secs | error |
|---|---|---|---|---|
| calendar tool_trade_date_hist_sina | True | 8797.0 | 2.5 |  |
| etf eastmoney fund_etf_spot_em | False |  | 16.7 | 502 Server Error: Bad Gateway for url: https://push2delay.eastmoney.com/api/qt/clist/get?pn=4&pz=100&po=1&np=1&ut=bd1d9ddb04089700cf9c27f6f7 |
| etf sina fund_etf_category_sina | True | 1746.0 | 9.2 |  |
| etf ths fund_etf_spot_ths | True | 1819.0 | 2.6 |  |
| lof eastmoney fund_lof_spot_em | False |  | 15.3 | ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response')) |
| open eastmoney fund_open_fund_daily_em | True | 25580.0 | 12.6 |  |
| open rank fund_open_fund_rank_em | True | 20867.0 | 4.3 |  |
| exchange rank fund_exchange_rank_em | True | 1720.0 | 2.4 |  |
| fund names fund_name_em | True | 30740.0 | 4.2 |  |
| purchase status fund_purchase_em | True | 30000.0 | 9.8 |  |
| index sina stock_zh_index_daily | True | 6047.0 | 1.1 |  |
| history etf eastmoney hfq (510300) | True | 226.0 | 3.9 |  |
| history etf sina (510300) | True | 3532.0 | 0.4 |  |
| history etf adjusted (510880) | True | 4833.0 | 0.5 |  |
| history open fund (110022) | True | 3941.0 | 0.3 |  |
| fund splits fund_cf_em | True | 86.0 | 0.7 |  |
| fund dividends fund_fh_em | True | 6275.0 | 34.7 |  |
| index csindex (000922) | True | 226.0 | 1.5 |  |
| valuation stock_index_pe_lg (CSI 300) | True | 261.0 | 2.8 |  |
| bond yields bond_zh_us_rate | True | 247.0 | 1.5 |  |
| etf shares sse fund_etf_scale_sse | True | 941.0 | 14.0 |  |
| etf shares szse fund_etf_scale_szse | False |  | 2.1 | ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) |
| calendar macro_info_ws | True | 37.0 | 4.2 |  |
| news eastmoney_7x24 | True | 200.0 | 1.5 |  |
| news cls_key | True | 2.0 | 1.5 |  |
| news cls_all | True | 20.0 | 1.1 |  |
| news futu | True | 50.0 | 1.0 |  |
| news sina_7x24 | True | 20.0 | 2.8 |  |
| rss fed_press | True | 20.0 | 0.1 |  |
| rss fed_speeches | True | 15.0 | 0.0 |  |
| rss ecb_press | True | 15.0 | 0.4 |  |
| rss boj_news | True | 44.0 | 0.4 |  |
| rss cnbc_markets | True | 30.0 | 0.2 |  |
| rss cnbc_economy | True | 30.0 | 0.1 |  |
| rss marketwatch_top | True | 10.0 | 0.4 |  |
| rss bloomberg_markets | True | 20.0 | 0.4 |  |
| rss gnews_reuters_business | True | 100.0 | 0.5 |  |
| rss gnews_china_economy | True | 88.0 | 0.5 |  |
| rss gnews_cn_regulators | True | 35.0 | 0.4 |  |
