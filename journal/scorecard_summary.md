# Scorecard

Target: 12%/yr (≈0.95%/month). Benchmark: sh000300. Entry = first price after the decision date; hit = beat the benchmark (or underperformed it for trim/sell). rules_* = the mechanical core/satellite calls (journal/rules_baseline.jsonl), graded the same way; the advisor should beat them. Brier: lower is better, 0.25 is a coin flip.

| decisions | closed | hit_rate_pct | avg_excess_pct | brier | brier_p_up | rules_closed | rules_hit_rate_pct | rules_avg_excess_pct | annual_target_pct | portfolio_1m_pct | benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 48 | 46 | 32.6 | -4.13 | 0.22 | 0.22 | 12 | 41.7 | -0.67 | 12.0 |  | sh000300 |

## By action (closed)

| action | n | hit_rate | avg_excess |
|---|---|---|---|
| watch | 46 | 0.32608695652173914 | -4.13 |

## Overrides of the rules-only call (closed)

| override | n | hit_rate | avg_excess |
|---|---|---|---|
| False | 46 | 0.32608695652173914 | -4.13 |

## Confidence calibration (closed)

| conf_bucket | n | hit_rate |
|---|---|---|
| (0.0, 0.5] | 37 | 0.1891891891891892 |
| (0.5, 0.7] | 9 | 0.8888888888888888 |

## p_up calibration (closed): stated chance of beating the benchmark vs how often it did

If beat_rate sits well below mean_p_up in the high buckets, shrink p_up toward the base rate.

| p_bucket | n | mean_p_up | beat_rate |
|---|---|---|---|
| (0.4, 0.5] | 37 | 0.45 | 0.1891891891891892 |
| (0.5, 0.6] | 9 | 0.52 | 0.8888888888888888 |

## Watchlist themes (closed calls)

| theme | n | beat_rate | avg_excess |
|---|---|---|---|
| ai_compute | 6 | 0.16666666666666666 | -10.14 |
| chips_equipment | 6 | 0.0 | -6.2 |
| grid_power | 6 | 0.6666666666666666 | 0.83 |
| innovative_drugs | 6 | 0.8333333333333334 | 2.23 |
| new_materials | 6 | 0.0 | -7.67 |
| robotics | 6 | 0.16666666666666666 | -5.49 |
| space_satellites | 6 | 0.0 | -8.2 |

## Latest decisions

| id | week | code | action | confidence | p_up | view | theme | horizon_weeks | held | override | status | entry_date | exit_date | ret_pct | bench_ret_pct | excess_pct | hit | beat |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| e7c074c69aab | 2026-W44 | 159516 | watch | 0.48 | 0.48 | watch | chips_equipment | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -5.81 | -4.55 | -1.27 | False | False |
| 5dc1bfea4e09 | 2026-W44 | 588200 | watch | 0.47 | 0.47 | watch | chips_equipment | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -10.09 | -4.55 | -5.55 | False | False |
| c9894939319e | 2026-W44 | 512480 | watch | 0.46 | 0.46 | watch | chips_equipment | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -11.17 | -4.55 | -6.62 | False | False |
| d05562fe4e94 | 2026-W44 | 159227 | watch | 0.47 | 0.47 | watch | space_satellites | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -16.67 | -4.55 | -12.12 | False | False |
| 37be0df05133 | 2026-W44 | 159267 | watch | 0.47 | 0.47 | watch | space_satellites | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -16.54 | -4.55 | -12.0 | False | False |
| 177cfd094a6f | 2026-W44 | 159206 | watch | 0.45 | 0.45 | watch | space_satellites | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -16.54 | -4.55 | -11.99 | False | False |
| b232771d01ca | 2026-W44 | 159883 | watch | 0.51 | 0.51 | watch | innovative_drugs | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -6.82 | -4.55 | -2.27 | False | False |
| a3e4a38fbc28 | 2026-W44 | 159992 | watch | 0.51 | 0.51 | watch | innovative_drugs | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -3.92 | -4.55 | 0.62 | True | True |
| e7a08420e1f1 | 2026-W44 | 159837 | watch | 0.5 | 0.5 | watch | innovative_drugs | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -4.44 | -4.55 | 0.11 | True | True |
| d841f7aec167 | 2026-W44 | 159611 | watch | 0.48 | 0.48 | watch | grid_power | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -0.68 | -4.55 | 3.86 | True | True |
| e2180bf23cd5 | 2026-W44 | 159625 | watch | 0.47 | 0.47 | watch | grid_power | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -1.26 | -4.55 | 3.28 | True | True |
| 7a94ff522be1 | 2026-W44 | 159326 | watch | 0.45 | 0.45 | watch | grid_power | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -10.42 | -4.55 | -5.87 | False | False |
| 6eed9d1c1ede | 2026-W44 | 516150 | watch | 0.47 | 0.47 | watch | new_materials | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -15.41 | -4.55 | -10.87 | False | False |
| 67dd1116b824 | 2026-W44 | 562800 | watch | 0.46 | 0.46 | watch | new_materials | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -15.19 | -4.55 | -10.65 | False | False |
| 701441f4c6df | 2026-W44 | 588160 | watch | 0.45 | 0.45 | watch | new_materials | 4 | False | False | closed | 2026-10-28 | 2026-11-25 | -16.57 | -4.55 | -12.02 | False | False |
