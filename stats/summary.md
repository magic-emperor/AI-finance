# Scoreboard v2 (shadow) — 2026-12-09 00:57Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5832 total; visible 2717 (graded at 5d 2219, pending 257, ungradeable 241, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 426 | typed_announcement | 142 | -1.07% [-1.94%, -0.11%] n=142, 5 wk | 39.4% [31.8%, 47.7%] | 0.7% | - |
| announcement | 5d | 426 | typed_announcement | 142 | -2.42% [-5.88%, +0.45%] n=142, 5 wk | 36.6% [29.1%, 44.8%] | 0.7% | - |
| announcement | 20d | 255 | typed_announcement | 89 | -10.17% [-16.04%, -5.87%] n=89, 3 wk | 14.6% [8.7%, 23.4%] | 0.7% | - |
| block_deal_buy | 1d | 137 | UP | 137 | -1.75% [-2.21%, -0.26%] n=137, 5 wk | 26.3% [19.6%, 34.2%] | 0.5% | - |
| block_deal_buy | 5d | 137 | UP | 137 | -0.74% [-3.30%, -0.30%] n=137, 5 wk | 28.5% [21.6%, 36.5%] | 0.5% | - |
| block_deal_buy | 20d | 7 | UP | 7 | -10.01% [-22.71%, -1.17%] n=7, 3 wk | 14.3% [2.6%, 51.3%] | 0.5% | - |
| bulk_deal_buy | 1d | 730 | UP | 730 | -1.88% [-2.32%, -1.25%] n=730, 5 wk | 33.8% [30.5%, 37.3%] | 0.7% | - |
| bulk_deal_buy | 5d | 730 | UP | 730 | -4.70% [-8.19%, +0.45%] n=730, 5 wk | 27.3% [24.2%, 30.6%] | 0.7% | - |
| bulk_deal_buy | 20d | 426 | UP | 426 | -15.33% [-17.90%, -8.63%] n=426, 3 wk | 12.0% [9.2%, 15.4%] | 0.7% | - |
| macro_move | 1d | 47 | hint | 45 | +0.05% [-0.18%, +0.36%] n=45, 5 wk | 57.8% [43.3%, 71.0%] | 0.0% | - |
| macro_move | 5d | 47 | hint | 45 | +0.07% [-0.57%, +0.45%] n=45, 5 wk | 60.0% [45.5%, 73.0%] | 0.0% | - |
| macro_move | 20d | 25 | hint | 23 | +2.47% [+0.87%, +3.07%] n=23, 4 wk | 60.9% [40.8%, 77.8%] | 0.0% | - |
| news_multi_source | 1d | 132 | not in B0 | 0 | - | - | - | 2.4% |
| news_multi_source | 5d | 132 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 93 | not in B0 | 0 | - | - | - | 10.1% |
| sast_acquisition | 1d | 17 | UP | 17 | +0.08% [-0.63%, +1.84%] n=17, 5 wk | 58.8% [36.0%, 78.4%] | 0.7% | - |
| sast_acquisition | 5d | 17 | UP | 17 | -4.29% [-8.69%, -0.67%] n=17, 5 wk | 35.3% [17.3%, 58.7%] | 0.7% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -14.96% [-21.63%, -2.35%] n=10, 3 wk | 20.0% [5.7%, 51.0%] | 0.7% | - |
| volume_breakout | 1d | 638 | hint | 638 | -1.21% [-1.33%, -1.09%] n=638, 5 wk | 41.7% [37.9%, 45.6%] | 0.7% | - |
| volume_breakout | 5d | 638 | hint | 638 | -2.84% [-3.73%, -1.38%] n=638, 5 wk | 34.8% [31.2%, 38.6%] | 0.7% | - |
| volume_breakout | 20d | 378 | hint | 378 | -7.42% [-11.57%, -3.97%] n=378, 3 wk | 32.0% [27.5%, 36.9%] | 0.7% | - |
| volume_spurt_notice | 1d | 92 | not in B0 | 0 | - | - | - | 2.3% |
| volume_spurt_notice | 5d | 92 | not in B0 | 0 | - | - | - | 5.3% |
| volume_spurt_notice | 20d | 57 | not in B0 | 0 | - | - | - | 15.3% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 201 | -4.65% [-7.94%, -0.15%] n=201, 5 wk |
| mid | 617 | -1.88% [-4.68%, +0.59%] n=617, 5 wk |
| small | 771 | -4.43% [-6.15%, -1.56%] n=771, 5 wk |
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
