# Scoreboard v2 (shadow) — 2026-12-25 20:04Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 7721 total; visible 3842 (graded at 5d 2555, pending 555, ungradeable 732, no instrument 0); holdout 3879 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 470 | typed_announcement | 165 | -0.96% [-1.66%, -0.20%] n=165, 7 wk | 46.7% [39.2%, 54.3%] | 0.7% | - |
| announcement | 5d | 420 | typed_announcement | 147 | -1.81% [-4.59%, +0.63%] n=147, 6 wk | 40.8% [33.2%, 48.9%] | 0.7% | - |
| announcement | 20d | 327 | typed_announcement | 116 | -7.12% [-11.36%, -2.87%] n=116, 5 wk | 25.9% [18.8%, 34.5%] | 0.7% | - |
| block_deal_buy | 1d | 216 | UP | 216 | -1.44% [-2.19%, -0.53%] n=216, 7 wk | 28.2% [22.7%, 34.6%] | 0.5% | - |
| block_deal_buy | 5d | 215 | UP | 215 | -0.33% [-1.44%, +0.41%] n=215, 6 wk | 43.7% [37.3%, 50.4%] | 0.5% | - |
| block_deal_buy | 20d | 57 | UP | 57 | +1.05% [-5.19%, +3.05%] n=57, 5 wk | 75.4% [62.9%, 84.8%] | 0.4% | - |
| bulk_deal_buy | 1d | 932 | UP | 932 | -1.30% [-2.37%, -0.20%] n=932, 7 wk | 43.0% [39.9%, 46.2%] | 0.7% | - |
| bulk_deal_buy | 5d | 851 | UP | 851 | -0.19% [-7.36%, +6.33%] n=851, 6 wk | 40.2% [36.9%, 43.5%] | 0.7% | - |
| bulk_deal_buy | 20d | 507 | UP | 507 | -11.84% [-17.36%, -3.56%] n=507, 5 wk | 20.5% [17.2%, 24.2%] | 0.7% | - |
| macro_move | 1d | 54 | hint | 52 | +0.10% [-0.13%, +0.37%] n=52, 6 wk | 57.7% [44.2%, 70.1%] | 0.0% | - |
| macro_move | 5d | 54 | hint | 52 | -0.10% [-0.80%, +0.35%] n=52, 6 wk | 59.6% [46.1%, 71.8%] | 0.0% | - |
| macro_move | 20d | 43 | hint | 41 | +1.70% [+0.43%, +2.85%] n=41, 5 wk | 63.4% [48.1%, 76.4%] | 0.0% | - |
| news_multi_source | 1d | 137 | not in B0 | 0 | - | - | - | 2.5% |
| news_multi_source | 5d | 127 | not in B0 | 0 | - | - | - | 5.2% |
| news_multi_source | 20d | 110 | not in B0 | 0 | - | - | - | 8.8% |
| sast_acquisition | 1d | 24 | UP | 24 | -0.69% [-1.50%, +1.00%] n=24, 6 wk | 45.8% [27.9%, 64.9%] | 0.6% | - |
| sast_acquisition | 5d | 24 | UP | 24 | -2.19% [-7.28%, +1.19%] n=24, 6 wk | 41.7% [24.5%, 61.2%] | 0.6% | - |
| sast_acquisition | 20d | 15 | UP | 15 | -8.50% [-18.77%, +2.13%] n=15, 5 wk | 26.7% [10.9%, 52.0%] | 0.6% | - |
| volume_breakout | 1d | 792 | hint | 792 | -0.98% [-1.15%, -0.70%] n=792, 7 wk | 43.2% [39.8%, 46.7%] | 0.7% | - |
| volume_breakout | 5d | 736 | hint | 736 | -2.55% [-3.62%, -1.20%] n=736, 6 wk | 33.8% [30.5%, 37.3%] | 0.7% | - |
| volume_breakout | 20d | 541 | hint | 541 | -6.05% [-10.01%, -2.89%] n=541, 5 wk | 34.8% [30.9%, 38.9%] | 0.7% | - |
| volume_spurt_notice | 1d | 137 | not in B0 | 0 | - | - | - | 2.2% |
| volume_spurt_notice | 5d | 128 | not in B0 | 0 | - | - | - | 5.1% |
| volume_spurt_notice | 20d | 81 | not in B0 | 0 | - | - | - | 14.5% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 284 | -2.40% [-7.25%, +0.83%] n=284, 6 wk |
| mid | 698 | -1.19% [-3.85%, +0.63%] n=698, 6 wk |
| small | 959 | -0.85% [-5.69%, +4.25%] n=959, 6 wk |
| unknown | 32 | -3.44% [-4.20%, -3.04%] n=32, 2 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
