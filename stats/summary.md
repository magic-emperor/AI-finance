# Scoreboard v2 (shadow) — 2026-12-28 23:56Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7842 total; visible 3842 (graded at 5d 2659, pending 576, ungradeable 607, no instrument 0); holdout 4000 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 503 | typed_announcement | 172 | -0.94% [-1.60%, -0.22%] n=172, 7 wk | 44.2% [37.0%, 51.7%] | 0.7% | - |
| announcement | 5d | 449 | typed_announcement | 152 | -1.76% [-4.65%, +0.61%] n=152, 6 wk | 38.8% [31.4%, 46.7%] | 0.7% | - |
| announcement | 20d | 344 | typed_announcement | 116 | -6.14% [-10.97%, -1.89%] n=116, 5 wk | 25.9% [18.8%, 34.5%] | 0.7% | - |
| block_deal_buy | 1d | 217 | UP | 217 | -1.41% [-2.13%, -0.42%] n=217, 7 wk | 30.0% [24.3%, 36.4%] | 0.5% | - |
| block_deal_buy | 5d | 216 | UP | 216 | -0.47% [-1.20%, +0.15%] n=216, 6 wk | 42.1% [35.7%, 48.8%] | 0.5% | - |
| block_deal_buy | 20d | 57 | UP | 57 | +0.57% [-5.98%, +2.74%] n=57, 5 wk | 75.4% [62.9%, 84.8%] | 0.4% | - |
| bulk_deal_buy | 1d | 968 | UP | 968 | -1.01% [-2.20%, +0.08%] n=968, 7 wk | 42.9% [39.8%, 46.0%] | 0.7% | - |
| bulk_deal_buy | 5d | 890 | UP | 890 | +0.28% [-6.38%, +5.59%] n=890, 6 wk | 42.4% [39.2%, 45.6%] | 0.7% | - |
| bulk_deal_buy | 20d | 506 | UP | 506 | -10.16% [-15.41%, -2.48%] n=506, 5 wk | 24.3% [20.8%, 28.2%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 43 | hint | 41 | +1.70% [+0.43%, +2.85%] n=41, 5 wk | 63.4% [48.1%, 76.4%] | 0.0% | - |
| news_multi_source | 1d | 141 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 130 | not in B0 | 0 | - | - | - | 4.7% |
| news_multi_source | 20d | 112 | not in B0 | 0 | - | - | - | 8.8% |
| sast_acquisition | 1d | 25 | UP | 25 | -0.91% [-1.75%, +0.50%] n=25, 6 wk | 44.0% [26.7%, 62.9%] | 0.6% | - |
| sast_acquisition | 5d | 25 | UP | 25 | -2.58% [-7.22%, +0.78%] n=25, 6 wk | 40.0% [23.4%, 59.3%] | 0.6% | - |
| sast_acquisition | 20d | 16 | UP | 16 | -8.96% [-18.18%, +1.03%] n=16, 5 wk | 25.0% [10.2%, 49.5%] | 0.6% | - |
| volume_breakout | 1d | 819 | hint | 819 | -1.11% [-1.26%, -0.87%] n=819, 7 wk | 41.8% [38.4%, 45.2%] | 0.7% | - |
| volume_breakout | 5d | 766 | hint | 766 | -2.75% [-3.84%, -1.38%] n=766, 6 wk | 34.1% [30.8%, 37.5%] | 0.7% | - |
| volume_breakout | 20d | 558 | hint | 558 | -6.71% [-10.32%, -4.03%] n=558, 5 wk | 33.0% [29.2%, 37.0%] | 0.7% | - |
| volume_spurt_notice | 1d | 138 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 129 | not in B0 | 0 | - | - | - | 4.8% |
| volume_spurt_notice | 20d | 83 | not in B0 | 0 | - | - | - | 14.5% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 273 | -0.95% [-3.90%, +1.21%] n=273, 6 wk |
| mid | 719 | -1.27% [-4.03%, +0.68%] n=719, 6 wk |
| small | 1016 | -1.11% [-5.91%, +3.55%] n=1016, 6 wk |
| unknown | 41 | +0.19% [-12.26%, +5.44%] n=41, 3 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
