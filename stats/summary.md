# Scoreboard v2 (shadow) — 2026-12-04 22:09Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5553 total; visible 2438 (graded at 5d 1885, pending 344, ungradeable 209, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 420 | typed_announcement | 141 | -1.09% [-2.11%, -0.17%] n=141, 5 wk | 39.7% [32.0%, 48.0%] | 0.7% | - |
| announcement | 5d | 382 | typed_announcement | 130 | -1.84% [-5.54%, +1.52%] n=130, 5 wk | 41.5% [33.4%, 50.1%] | 0.7% | - |
| announcement | 20d | 247 | typed_announcement | 86 | -8.89% [-16.61%, -4.08%] n=86, 3 wk | 17.4% [10.9%, 26.8%] | 0.7% | - |
| block_deal_buy | 1d | 147 | UP | 147 | -1.72% [-2.25%, -0.24%] n=147, 5 wk | 27.2% [20.7%, 34.9%] | 0.5% | - |
| block_deal_buy | 5d | 59 | UP | 59 | -1.07% [-2.28%, -0.23%] n=59, 5 wk | 52.5% [40.0%, 64.7%] | 0.4% | - |
| block_deal_buy | 20d | 13 | UP | 13 | -4.87% [-6.02%, -1.17%] n=13, 3 wk | 7.7% [1.4%, 33.3%] | 0.4% | - |
| bulk_deal_buy | 1d | 664 | UP | 664 | -1.80% [-2.15%, -1.27%] n=664, 5 wk | 35.4% [31.8%, 39.1%] | 0.7% | - |
| bulk_deal_buy | 5d | 575 | UP | 575 | -5.36% [-8.02%, +0.01%] n=575, 5 wk | 21.4% [18.2%, 24.9%] | 0.7% | - |
| bulk_deal_buy | 20d | 369 | UP | 369 | -16.12% [-19.44%, -8.25%] n=369, 3 wk | 10.6% [7.8%, 14.1%] | 0.6% | - |
| macro_move | 1d | 47 | hint | 45 | +0.05% [-0.18%, +0.36%] n=45, 5 wk | 57.8% [43.3%, 71.0%] | 0.0% | - |
| macro_move | 5d | 43 | hint | 41 | -0.13% [-0.71%, +0.28%] n=41, 5 wk | 58.5% [43.4%, 72.2%] | 0.0% | - |
| macro_move | 20d | 22 | hint | 20 | +2.71% [+0.87%, +3.25%] n=20, 3 wk | 60.0% [38.7%, 78.1%] | 0.0% | - |
| news_multi_source | 1d | 120 | not in B0 | 0 | - | - | - | 2.2% |
| news_multi_source | 5d | 113 | not in B0 | 0 | - | - | - | 5.1% |
| news_multi_source | 20d | 85 | not in B0 | 0 | - | - | - | 9.8% |
| sast_acquisition | 1d | 16 | UP | 16 | -0.23% [-0.89%, +1.02%] n=16, 5 wk | 50.0% [28.0%, 72.0%] | 0.6% | - |
| sast_acquisition | 5d | 16 | UP | 16 | -4.29% [-8.39%, +0.26%] n=16, 5 wk | 31.2% [14.2%, 55.6%] | 0.6% | - |
| sast_acquisition | 20d | 9 | UP | 9 | -14.93% [-21.63%, +4.09%] n=9, 3 wk | 22.2% [6.3%, 54.7%] | 0.7% | - |
| volume_breakout | 1d | 659 | hint | 659 | -1.11% [-1.25%, -0.98%] n=659, 5 wk | 43.7% [40.0%, 47.5%] | 0.7% | - |
| volume_breakout | 5d | 611 | hint | 611 | -2.97% [-3.84%, -1.38%] n=611, 5 wk | 33.9% [30.2%, 37.7%] | 0.7% | - |
| volume_breakout | 20d | 395 | hint | 395 | -7.52% [-12.27%, -3.44%] n=395, 3 wk | 32.4% [28.0%, 37.2%] | 0.7% | - |
| volume_spurt_notice | 1d | 94 | not in B0 | 0 | - | - | - | 2.3% |
| volume_spurt_notice | 5d | 86 | not in B0 | 0 | - | - | - | 5.1% |
| volume_spurt_notice | 20d | 62 | not in B0 | 0 | - | - | - | 15.8% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 203 | -4.82% [-7.83%, -0.46%] n=203, 5 wk |
| mid | 467 | -2.50% [-4.69%, +0.46%] n=467, 5 wk |
| small | 679 | -4.59% [-6.21%, -1.12%] n=679, 5 wk |
| unknown | 42 | -0.10% [-12.80%, +5.44%] n=42, 3 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
