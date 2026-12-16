# Scoreboard v2 (shadow) — 2026-12-16 07:09Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 6631 total; visible 3218 (graded at 5d 2090, pending 539, ungradeable 589, no instrument 0); holdout 3413 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 450 | typed_announcement | 152 | -1.04% [-1.85%, -0.18%] n=152, 6 wk | 43.4% [35.8%, 51.4%] | 0.7% | - |
| announcement | 5d | 397 | typed_announcement | 132 | -2.33% [-5.80%, +0.28%] n=132, 6 wk | 34.1% [26.6%, 42.5%] | 0.7% | - |
| announcement | 20d | 283 | typed_announcement | 97 | -8.46% [-13.79%, -3.96%] n=97, 4 wk | 16.5% [10.4%, 25.1%] | 0.7% | - |
| block_deal_buy | 1d | 191 | UP | 191 | -1.63% [-2.12%, -0.54%] n=191, 6 wk | 20.4% [15.3%, 26.7%] | 0.5% | - |
| block_deal_buy | 5d | 142 | UP | 142 | -0.72% [-2.23%, +0.15%] n=142, 5 wk | 25.4% [18.9%, 33.1%] | 0.5% | - |
| block_deal_buy | 20d | 16 | UP | 16 | -1.92% [-6.38%, +11.46%] n=16, 4 wk | 25.0% [10.2%, 49.5%] | 0.4% | - |
| bulk_deal_buy | 1d | 918 | UP | 918 | -1.21% [-2.41%, +0.08%] n=918, 6 wk | 40.0% [36.9%, 43.2%] | 0.7% | - |
| bulk_deal_buy | 5d | 661 | UP | 661 | -5.08% [-8.94%, +0.35%] n=661, 5 wk | 26.5% [23.3%, 30.0%] | 0.7% | - |
| bulk_deal_buy | 20d | 474 | UP | 474 | -13.80% [-18.07%, -5.97%] n=474, 4 wk | 14.3% [11.5%, 17.8%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 48 | hint | 46 | +0.04% [-0.68%, +0.42%] n=46, 6 wk | 58.7% [44.3%, 71.7%] | 0.0% | - |
| macro_move | 20d | 32 | hint | 30 | +2.29% [+1.40%, +3.07%] n=30, 4 wk | 66.7% [48.8%, 80.8%] | 0.0% | - |
| news_multi_source | 1d | 141 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 132 | not in B0 | 0 | - | - | - | 5.5% |
| news_multi_source | 20d | 104 | not in B0 | 0 | - | - | - | 9.9% |
| sast_acquisition | 1d | 25 | UP | 25 | -0.81% [-1.27%, -0.16%] n=25, 6 wk | 52.0% [33.5%, 70.0%] | 0.6% | - |
| sast_acquisition | 5d | 20 | UP | 20 | -2.63% [-7.98%, +1.90%] n=20, 6 wk | 45.0% [25.8%, 65.8%] | 0.6% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -15.06% [-20.61%, -6.75%] n=10, 4 wk | 10.0% [1.8%, 40.4%] | 0.7% | - |
| volume_breakout | 1d | 728 | hint | 728 | -1.16% [-1.29%, -1.03%] n=728, 6 wk | 41.5% [38.0%, 45.1%] | 0.7% | - |
| volume_breakout | 5d | 590 | hint | 590 | -2.87% [-3.60%, -1.64%] n=590, 5 wk | 34.1% [30.4%, 38.0%] | 0.7% | - |
| volume_breakout | 20d | 465 | hint | 465 | -6.66% [-10.42%, -3.60%] n=465, 4 wk | 32.7% [28.6%, 37.1%] | 0.7% | - |
| volume_spurt_notice | 1d | 134 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 100 | not in B0 | 0 | - | - | - | 4.9% |
| volume_spurt_notice | 20d | 79 | not in B0 | 0 | - | - | - | 13.9% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 200 | -4.55% [-8.37%, +0.06%] n=200, 5 wk |
| mid | 591 | -2.08% [-4.89%, +0.31%] n=591, 6 wk |
| small | 679 | -4.60% [-6.51%, -1.63%] n=679, 6 wk |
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
