# Scoreboard v2 (shadow) — 2026-12-21 22:12Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7218 total; visible 3339 (graded at 5d 2610, pending 198, ungradeable 531, no instrument 0); holdout 3879 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 466 | typed_announcement | 160 | -1.10% [-1.90%, -0.32%] n=160, 6 wk | 41.9% [34.5%, 49.6%] | 0.7% | - |
| announcement | 5d | 460 | typed_announcement | 157 | -2.14% [-5.44%, +0.55%] n=157, 6 wk | 38.2% [31.0%, 46.0%] | 0.7% | - |
| announcement | 20d | 300 | typed_announcement | 104 | -8.94% [-14.09%, -4.79%] n=104, 4 wk | 19.2% [12.8%, 27.8%] | 0.7% | - |
| block_deal_buy | 1d | 176 | UP | 176 | -1.66% [-2.27%, -0.57%] n=176, 6 wk | 19.3% [14.2%, 25.8%] | 0.5% | - |
| block_deal_buy | 5d | 175 | UP | 175 | -0.41% [-1.39%, +0.51%] n=175, 6 wk | 35.4% [28.7%, 42.8%] | 0.5% | - |
| block_deal_buy | 20d | 40 | UP | 40 | -0.69% [-7.44%, +1.57%] n=40, 4 wk | 65.0% [49.5%, 77.9%] | 0.4% | - |
| bulk_deal_buy | 1d | 971 | UP | 971 | -1.09% [-2.21%, +0.02%] n=971, 6 wk | 41.9% [38.8%, 45.0%] | 0.7% | - |
| bulk_deal_buy | 5d | 911 | UP | 911 | -0.47% [-6.79%, +5.80%] n=911, 6 wk | 37.8% [34.7%, 41.0%] | 0.7% | - |
| bulk_deal_buy | 20d | 504 | UP | 504 | -10.53% [-16.38%, -2.90%] n=504, 4 wk | 20.4% [17.1%, 24.2%] | 0.7% | - |
| macro_move | 1d | 49 | hint | 47 | +0.07% [-0.22%, +0.39%] n=47, 6 wk | 55.3% [41.2%, 68.6%] | 0.0% | - |
| macro_move | 5d | 45 | hint | 43 | -0.12% [-0.99%, +0.29%] n=43, 6 wk | 58.1% [43.3%, 71.6%] | 0.0% | - |
| macro_move | 20d | 28 | hint | 26 | +2.51% [+1.28%, +3.19%] n=26, 4 wk | 65.4% [46.2%, 80.6%] | 0.0% | - |
| news_multi_source | 1d | 137 | not in B0 | 0 | - | - | - | 2.5% |
| news_multi_source | 5d | 135 | not in B0 | 0 | - | - | - | 5.0% |
| news_multi_source | 20d | 98 | not in B0 | 0 | - | - | - | 8.6% |
| sast_acquisition | 1d | 24 | UP | 24 | -0.81% [-1.51%, +0.54%] n=24, 6 wk | 50.0% [31.4%, 68.6%] | 0.6% | - |
| sast_acquisition | 5d | 24 | UP | 24 | -1.17% [-6.07%, +1.36%] n=24, 6 wk | 50.0% [31.4%, 68.6%] | 0.6% | - |
| sast_acquisition | 20d | 13 | UP | 13 | -5.72% [-15.36%, +0.43%] n=13, 4 wk | 30.8% [12.7%, 57.6%] | 0.7% | - |
| volume_breakout | 1d | 758 | hint | 758 | -1.21% [-1.39%, -1.06%] n=758, 6 wk | 42.0% [38.5%, 45.5%] | 0.7% | - |
| volume_breakout | 5d | 736 | hint | 736 | -2.66% [-3.78%, -1.22%] n=736, 6 wk | 32.9% [29.6%, 36.4%] | 0.7% | - |
| volume_breakout | 20d | 487 | hint | 487 | -6.42% [-10.79%, -2.53%] n=487, 4 wk | 33.7% [29.6%, 38.0%] | 0.7% | - |
| volume_spurt_notice | 1d | 125 | not in B0 | 0 | - | - | - | 2.3% |
| volume_spurt_notice | 5d | 124 | not in B0 | 0 | - | - | - | 4.9% |
| volume_spurt_notice | 20d | 72 | not in B0 | 0 | - | - | - | 14.8% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 245 | -2.16% [-4.52%, +0.14%] n=245, 6 wk |
| mid | 688 | -0.92% [-3.48%, +1.07%] n=688, 6 wk |
| small | 997 | -1.44% [-6.32%, +3.75%] n=997, 6 wk |
| unknown | 73 | -3.19% [-12.50%, +4.08%] n=73, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
