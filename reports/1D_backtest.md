# 1D · Backtest

Trained on **23,530 posts** from 344 accounts posted before 2026-10-15; tested on **50,975 later posts** (each ≥48h old). Target: X-weighted score (replies ×5, quotes ×5, reposts ×1, likes ×0.708).

**Within-author Spearman** is the headline: for each account, does the predictor rank that account's posts in the right order? (0 = no better than random, 1 = perfect.) Baseline A is the account's rolling recent level; a negative score means posts right after a hot streak tend to do worse than the streak (regression to the mean). **Top-20% hit rate**: of the posts a predictor puts in an account's top fifth, the share that really were (random = 20%).

| predictor | within-author Spearman | top-20% hit rate | pooled Spearman | mean abs error (log) |
|---|---:|---:|---:|---:|
| A · account's usual level | -0.082 | 16% | 0.785 | 0.846 |
| B · usual level × X's published rules | 0.044 | 20% | 0.763 | 0.992 |
| Model | 0.201 | 27% | 0.808 | 0.817 |

**Gate: PASS**: the model beats both baselines on within-author ranking and error.

## Pilot clients (test period only)

| client | test posts | predictor | within-author Spearman | top-20% hit rate | MAE (log) |
|---|---:|---|---:|---:|---:|
| itsalexvacca | 96 | A · account's usual level | 0.044 | 26% | 0.809 |
| itsalexvacca | 96 | B · usual level × X's published rules | 0.239 | 26% | 0.807 |
| itsalexvacca | 96 | Model | 0.368 | 37% | 0.729 |
| kenny_gtm | 65 | A · account's usual level | 0.037 | 23% | 0.770 |
| kenny_gtm | 65 | B · usual level × X's published rules | 0.125 | 15% | 0.795 |
| kenny_gtm | 65 | Model | 0.402 | 31% | 0.697 |
| mailankhong | 14 | A · account's usual level | 0.942 | 100% | 0.554 |
| mailankhong | 14 | B · usual level × X's published rules | 0.803 | 33% | 0.481 |
| mailankhong | 14 | Model | 0.535 | 33% | 0.446 |
| michlieben | 95 | A · account's usual level | -0.047 | 16% | 0.629 |
| michlieben | 95 | B · usual level × X's published rules | 0.271 | 42% | 0.654 |
| michlieben | 95 | Model | 0.390 | 37% | 0.580 |
| nateandorsky | 17 | A · account's usual level | 0.190 | 33% | 0.352 |
| nateandorsky | 17 | B · usual level × X's published rules | 0.190 | 33% | 0.352 |
| nateandorsky | 17 | Model | 0.120 | 33% | 0.495 |
| nifinet | 33 | A · account's usual level | 0.019 | 29% | 1.086 |
| nifinet | 33 | B · usual level × X's published rules | 0.079 | 29% | 1.050 |
| nifinet | 33 | Model | 0.430 | 43% | 0.910 |
| nikolak47 | 41 | A · account's usual level | -0.340 | 0% | 0.663 |
| nikolak47 | 41 | B · usual level × X's published rules | 0.041 | 12% | 0.742 |
| nikolak47 | 41 | Model | 0.193 | 25% | 0.625 |
| pierreherubel | 32 | A · account's usual level | -0.002 | 0% | 1.002 |
| pierreherubel | 32 | B · usual level × X's published rules | 0.049 | 17% | 1.003 |
| pierreherubel | 32 | Model | 0.244 | 33% | 0.940 |
| vick_mucunski | 14 | A · account's usual level | -0.577 | 0% | 0.687 |
| vick_mucunski | 14 | B · usual level × X's published rules | -0.577 | 0% | 0.687 |
| vick_mucunski | 14 | Model | 0.251 | 33% | 0.585 |
| vukconfidential | 39 | A · account's usual level | -0.161 | 0% | 0.696 |
| vukconfidential | 39 | B · usual level × X's published rules | -0.116 | 0% | 0.742 |
| vukconfidential | 39 | Model | -0.046 | 25% | 0.814 |

Per-client numbers rest on few test posts; read them as direction, not proof.

## What the model leans on (gain)

- log_base: 44%
- log_base_views: 8%
- format: 3%
- n_chars: 3%
- txt9: 3%
- txt2: 2%
- log_gap_h: 2%
- txt0: 2%
- txt11: 2%
- txt5: 2%
- txt1: 2%
- txt4: 2%
