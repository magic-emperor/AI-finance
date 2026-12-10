# Scoreboard v2 (shadow) — 2026-12-10 05:14Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6018 total; visible 2903 (graded at 5d 2319, pending 463, ungradeable 121, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 466 | typed_announcement | 150 | -1.10% [-2.01%, -0.09%] n=150, 6 wk | 40.0% [32.5%, 48.0%] | 0.7% | - |
| announcement | 5d | 453 | typed_announcement | 148 | -2.25% [-5.61%, +0.70%] n=148, 5 wk | 37.8% [30.4%, 45.9%] | 0.7% | - |
| announcement | 20d | 281 | typed_announcement | 96 | -9.54% [-14.53%, -5.16%] n=96, 4 wk | 17.7% [11.4%, 26.5%] | 0.7% | - |
| block_deal_buy | 1d | 148 | UP | 148 | -1.72% [-2.19%, -0.26%] n=148, 5 wk | 27.0% [20.5%, 34.7%] | 0.5% | - |
| block_deal_buy | 5d | 148 | UP | 148 | -0.78% [-2.24%, -0.30%] n=148, 5 wk | 26.4% [19.9%, 34.0%] | 0.5% | - |
| block_deal_buy | 20d | 14 | UP | 14 | -5.63% [-7.45%, -1.17%] n=14, 3 wk | 7.1% [1.3%, 31.5%] | 0.4% | - |
| bulk_deal_buy | 1d | 783 | UP | 783 | -1.62% [-2.18%, -0.45%] n=783, 6 wk | 33.3% [30.1%, 36.7%] | 0.7% | - |
| bulk_deal_buy | 5d | 734 | UP | 734 | -5.04% [-8.68%, -0.05%] n=734, 5 wk | 27.1% [24.0%, 30.4%] | 0.7% | - |
| bulk_deal_buy | 20d | 425 | UP | 425 | -15.76% [-18.54%, -8.98%] n=425, 3 wk | 12.0% [9.2%, 15.4%] | 0.6% | - |
| macro_move | 1d | 42 | hint | 40 | +0.04% [-0.20%, +0.34%] n=40, 6 wk | 55.0% [39.8%, 69.3%] | 0.0% | - |
| macro_move | 5d | 41 | hint | 39 | -0.00% [-0.66%, +0.46%] n=39, 5 wk | 59.0% [43.4%, 72.9%] | 0.0% | - |
| macro_move | 20d | 22 | hint | 20 | +2.82% [+0.22%, +3.45%] n=20, 4 wk | 65.0% [43.3%, 81.9%] | 0.0% | - |
| news_multi_source | 1d | 149 | not in B0 | 0 | - | - | - | 2.3% |
| news_multi_source | 5d | 149 | not in B0 | 0 | - | - | - | 5.4% |
| news_multi_source | 20d | 104 | not in B0 | 0 | - | - | - | 10.1% |
| sast_acquisition | 1d | 24 | UP | 24 | -0.73% [-1.53%, +0.50%] n=24, 6 wk | 45.8% [27.9%, 64.9%] | 0.6% | - |
| sast_acquisition | 5d | 17 | UP | 17 | -3.93% [-8.39%, +0.26%] n=17, 5 wk | 35.3% [17.3%, 58.7%] | 0.6% | - |
| sast_acquisition | 20d | 9 | UP | 9 | -14.93% [-21.63%, +4.09%] n=9, 3 wk | 22.2% [6.3%, 54.7%] | 0.7% | - |
| volume_breakout | 1d | 705 | hint | 705 | -1.17% [-1.29%, -0.92%] n=705, 6 wk | 41.6% [38.0%, 45.2%] | 0.7% | - |
| volume_breakout | 5d | 671 | hint | 671 | -2.92% [-3.98%, -1.26%] n=671, 5 wk | 33.8% [30.4%, 37.5%] | 0.7% | - |
| volume_breakout | 20d | 408 | hint | 408 | -7.78% [-12.43%, -3.23%] n=408, 3 wk | 31.9% [27.5%, 36.5%] | 0.7% | - |
| volume_spurt_notice | 1d | 113 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 106 | not in B0 | 0 | - | - | - | 4.9% |
| volume_spurt_notice | 20d | 68 | not in B0 | 0 | - | - | - | 15.4% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 230 | -5.07% [-8.05%, -0.45%] n=230, 5 wk |
| mid | 646 | -2.14% [-5.03%, +0.35%] n=646, 5 wk |
| small | 767 | -4.40% [-6.33%, -1.31%] n=767, 5 wk |
| unknown | 75 | -3.32% [-12.50%, +3.38%] n=75, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
