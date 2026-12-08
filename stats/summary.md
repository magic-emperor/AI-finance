# Scoreboard v2 (shadow) — 2026-12-08 03:46Z

Grader grader_v2.0. Visible weeks only. Holdout weeks are sealed; only their counts are shown.
Net of costs for NSE equities. Excess vs ^NSEI for .NS; raw return otherwise. Entry = decision-day close if before 15:00 IST, else next close. **Small samples: read the confidence intervals, not the means.**

## Coverage

- Flags (opportunities): 5709 total; visible 2594 (graded at 5d 2159, pending 179, ungradeable 256, no instrument 0); holdout 3115 (sealed)
- Decisions: 4 total; visible 1; excluded 1; reaffirm 0
- Macro views: 19 total; visible graded 1

## Champion vs mechanical baseline (B0)

| role | playbook | opportunities | calls | call rate | net / opportunity (95% week-block CI) | net / call | hit rate [Wilson] | Brier | champion − B0 (paired) | NO_CALL reasons |
|---|---|---|---|---|---|---|---|---|---|---|
| (no graded visible decisions yet) | | | | | | | | | | |

## Every flag, by kind: B0 = each flag in its kind's default direction

| kind | horizon | graded | B0 rule | B0 n | B0 net (95% week-block CI) | B0 hit [Wilson] | mean cost | mean abs excess (no B0) |
|---|---|---|---|---|---|---|---|---|
| announcement | 1d | 408 | typed_announcement | 123 | -1.18% [-2.09%, -0.18%] n=123, 5 wk | 42.3% [33.9%, 51.1%] | 0.7% | - |
| announcement | 5d | 401 | typed_announcement | 122 | -2.36% [-6.36%, +0.96%] n=122, 5 wk | 36.1% [28.1%, 44.9%] | 0.7% | - |
| announcement | 20d | 249 | typed_announcement | 76 | -9.30% [-18.46%, -3.69%] n=76, 3 wk | 22.4% [14.5%, 32.9%] | 0.7% | - |
| block_deal_buy | 1d | 147 | UP | 147 | -1.72% [-2.31%, -0.25%] n=147, 5 wk | 27.2% [20.7%, 34.9%] | 0.5% | - |
| block_deal_buy | 5d | 147 | UP | 147 | -0.79% [-2.43%, -0.39%] n=147, 5 wk | 25.9% [19.5%, 33.5%] | 0.5% | - |
| block_deal_buy | 20d | 13 | UP | 13 | -6.47% [-7.60%, -6.02%] n=13, 3 wk | 0.0% [0.0%, 22.8%] | 0.4% | - |
| bulk_deal_buy | 1d | 722 | UP | 722 | -1.95% [-2.42%, -1.29%] n=722, 5 wk | 32.4% [29.1%, 35.9%] | 0.7% | - |
| bulk_deal_buy | 5d | 699 | UP | 699 | -5.22% [-8.48%, -0.06%] n=699, 5 wk | 24.0% [21.0%, 27.3%] | 0.7% | - |
| bulk_deal_buy | 20d | 431 | UP | 431 | -15.21% [-17.66%, -8.86%] n=431, 3 wk | 11.4% [8.7%, 14.7%] | 0.7% | - |
| macro_move | 1d | 47 | hint | 45 | +0.05% [-0.18%, +0.36%] n=45, 5 wk | 57.8% [43.3%, 71.0%] | 0.0% | - |
| macro_move | 5d | 47 | hint | 45 | +0.10% [-0.56%, +0.52%] n=45, 5 wk | 60.0% [45.5%, 73.0%] | 0.0% | - |
| macro_move | 20d | 24 | hint | 22 | +2.72% [+1.69%, +3.19%] n=22, 4 wk | 63.6% [43.0%, 80.3%] | 0.0% | - |
| news_multi_source | 1d | 109 | not in B0 | 0 | - | - | - | 2.3% |
| news_multi_source | 5d | 108 | not in B0 | 0 | - | - | - | 5.2% |
| news_multi_source | 20d | 71 | not in B0 | 0 | - | - | - | 9.7% |
| sast_acquisition | 1d | 18 | UP | 18 | -0.15% [-0.77%, +0.99%] n=18, 5 wk | 55.6% [33.7%, 75.4%] | 0.6% | - |
| sast_acquisition | 5d | 18 | UP | 18 | -4.19% [-8.39%, -0.83%] n=18, 5 wk | 33.3% [16.3%, 56.3%] | 0.6% | - |
| sast_acquisition | 20d | 10 | UP | 10 | -14.96% [-21.63%, -2.35%] n=10, 3 wk | 20.0% [5.7%, 51.0%] | 0.7% | - |
| volume_breakout | 1d | 659 | hint | 659 | -1.18% [-1.35%, -0.99%] n=659, 5 wk | 42.0% [38.3%, 45.8%] | 0.7% | - |
| volume_breakout | 5d | 647 | hint | 647 | -2.95% [-3.80%, -1.50%] n=647, 5 wk | 34.3% [30.8%, 38.1%] | 0.7% | - |
| volume_breakout | 20d | 403 | hint | 403 | -7.87% [-11.91%, -3.71%] n=403, 3 wk | 32.0% [27.6%, 36.7%] | 0.7% | - |
| volume_spurt_notice | 1d | 95 | not in B0 | 0 | - | - | - | 2.1% |
| volume_spurt_notice | 5d | 92 | not in B0 | 0 | - | - | - | 5.1% |
| volume_spurt_notice | 20d | 63 | not in B0 | 0 | - | - | - | 16.2% |

## B0 by liquidity bucket (5d, NSE equities)

| bucket | n | B0 net (95% week-block CI) |
|---|---|---|
| large | 204 | -5.31% [-8.67%, -0.15%] n=204, 5 wk |
| mid | 616 | -2.27% [-5.06%, +0.16%] n=616, 5 wk |
| small | 740 | -4.49% [-5.96%, -1.68%] n=740, 5 wk |
| unknown | 73 | -3.10% [-12.53%, +3.38%] n=73, 4 wk |

## Macro views (calibration only, never playbook evidence)

| market | n | Brier | climatology Brier | skill vs climatology |
|---|---|---|---|---|
| USDINR=X | 1 | 0.194 | 0.130 | -0.486 |
| ALL | 1 | 0.194 | 0.130 | -0.486 |

## Excluded (shown, never counted)

- `agent-20261002T034124Z-001` USDINR=X UP p=0.56: forced by the old step 3b (any market view with p >= 0.55 had to be recorded as a call); not the agent's judgment

## Not in this version

B1 random-matched baseline, calibration map (needs >= 100 graded calls), harm monitor, process flags, F&O list (DOWN calls show tradable = unknown), sector benchmarks and bhavcopy prices (Phase 3).
