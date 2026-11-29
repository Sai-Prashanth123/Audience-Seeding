# 1D · Backtest

Trained on **23,600 posts** from 344 accounts posted before 2026-10-15; tested on **41,811 later posts** (each ≥48h old). Target: X-weighted score (replies ×5, quotes ×5, reposts ×1, likes ×0.708).

**Within-author Spearman** is the headline: for each account, does the predictor rank that account's posts in the right order? (0 = no better than random, 1 = perfect.) Baseline A is the account's rolling recent level; a negative score means posts right after a hot streak tend to do worse than the streak (regression to the mean). **Top-20% hit rate**: of the posts a predictor puts in an account's top fifth, the share that really were (random = 20%).

| predictor | within-author Spearman | top-20% hit rate | pooled Spearman | mean abs error (log) |
|---|---:|---:|---:|---:|
| A · account's usual level | -0.083 | 17% | 0.788 | 0.844 |
| B · usual level × X's published rules | 0.040 | 20% | 0.763 | 0.990 |
| Model | 0.207 | 27% | 0.811 | 0.812 |

**Gate: PASS**: the model beats both baselines on within-author ranking and error.

## Pilot clients (test period only)

| client | test posts | predictor | within-author Spearman | top-20% hit rate | MAE (log) |
|---|---:|---|---:|---:|---:|
| itsalexvacca | 82 | A · account's usual level | 0.106 | 31% | 0.796 |
| itsalexvacca | 82 | B · usual level × X's published rules | 0.273 | 12% | 0.819 |
| itsalexvacca | 82 | Model | 0.387 | 38% | 0.730 |
| kenny_gtm | 53 | A · account's usual level | -0.011 | 27% | 0.791 |
| kenny_gtm | 53 | B · usual level × X's published rules | 0.073 | 9% | 0.827 |
| kenny_gtm | 53 | Model | 0.339 | 18% | 0.719 |
| mailankhong | 14 | A · account's usual level | 0.942 | 100% | 0.554 |
| mailankhong | 14 | B · usual level × X's published rules | 0.803 | 33% | 0.481 |
| mailankhong | 14 | Model | 0.730 | 67% | 0.403 |
| michlieben | 82 | A · account's usual level | -0.044 | 19% | 0.633 |
| michlieben | 82 | B · usual level × X's published rules | 0.274 | 50% | 0.667 |
| michlieben | 82 | Model | 0.263 | 38% | 0.612 |
| nateandorsky | 17 | A · account's usual level | 0.190 | 33% | 0.352 |
| nateandorsky | 17 | B · usual level × X's published rules | 0.190 | 33% | 0.352 |
| nateandorsky | 17 | Model | 0.110 | 33% | 0.500 |
| nifinet | 30 | A · account's usual level | -0.051 | 33% | 1.007 |
| nifinet | 30 | B · usual level × X's published rules | -0.034 | 33% | 1.004 |
| nifinet | 30 | Model | 0.431 | 50% | 0.797 |
| nikolak47 | 41 | A · account's usual level | -0.340 | 0% | 0.663 |
| nikolak47 | 41 | B · usual level × X's published rules | 0.041 | 12% | 0.742 |
| nikolak47 | 41 | Model | 0.217 | 38% | 0.627 |
| pierreherubel | 32 | A · account's usual level | -0.002 | 0% | 1.004 |
| pierreherubel | 32 | B · usual level × X's published rules | 0.046 | 17% | 1.005 |
| pierreherubel | 32 | Model | 0.245 | 33% | 0.912 |
| vick_mucunski | 14 | A · account's usual level | -0.577 | 0% | 0.687 |
| vick_mucunski | 14 | B · usual level × X's published rules | -0.577 | 0% | 0.687 |
| vick_mucunski | 14 | Model | 0.167 | 33% | 0.586 |
| vukconfidential | 29 | A · account's usual level | 0.078 | 0% | 0.661 |
| vukconfidential | 29 | B · usual level × X's published rules | 0.094 | 0% | 0.656 |
| vukconfidential | 29 | Model | 0.086 | 33% | 0.750 |

Per-client numbers rest on few test posts; read them as direction, not proof.

## What the model leans on (gain)

- log_base: 44%
- log_base_views: 8%
- format: 3%
- n_chars: 3%
- txt9: 3%
- txt2: 2%
- log_gap_h: 2%
- txt11: 2%
- txt0: 2%
- txt1: 2%
- txt5: 2%
- txt3: 2%
