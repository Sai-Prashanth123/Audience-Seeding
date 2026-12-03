# Phase 1 proof · 03 Dec 2026 07:11 UTC

## Trust checks

- ✅ **Our data matches xplatform post by post (same posts; likes/views within 5%)**: 2026-11, UTC days: itsalexvacca 119 posts, MichLieben 356 posts, nifinet 22 posts, VukConfidential 94 posts, nikolak47 142 posts, Vick_Mucunski 6 posts, Kenny_GTM 95 posts, thejcron 2 posts, pierreherubel 156 posts, nateandorsky 5 posts
- ✅ **No client data leaks into what we measure**: hold-out map has no clients; 1C and tracking read the hold-out map
- ✅ **Data is fresh (posts < 36h, daily steps < 36h, weekly < 8 days)**: newest post 1h old; engage 9h ago; content 9h ago; segments 100h ago; seeds 100h ago; backtest 100h ago; live 0h ago; memory 100h ago; forecast-train 100h ago; live-check 0h ago
- ⚠️ **Every claim rests on enough data (weak ones are flagged, not hidden)**: 1A  In-niche vs off-topic accuracy, vs the team's labels (n=1); 1A  Right niche (main or 2nd), vs the team's labels (n=1); 1A  AI reviewer agrees with the team (random audits + disagreements) (n=1); 1B Vick_Mucunski Seed map finds real engagers vs random accounts (lift) (n=15); 1B imrenat Seed map finds real engagers vs random accounts (lift) (n=1); 1B mailankhong Seed map finds real engagers vs random accounts (lift) (n=8); 1B nateandorsky Seed map finds real engagers vs random accounts (lift) (n=2)
- ✅ **1D test uses only posts after the split date**: earliest test post 15 Oct 2026 (split 2026-10-15)
- ⚠️ **AI reviewer stays in line with the team (>= 80% agreement)**: only 1 accounts reviewed by both so far; need 30 to judge
- ✅ **Long-term memory is built and stable**: 16 weeks in memory (4 fading, 29 habit, 13 emerging, 8 new, 6 forgotten); no client's situation changed
- ✅ **Forecasts are honest (80% ranges hold; frozen before results)**: 139 live posts forecast before their results; live 79% inside (95% range 76%-81%, n=819)

## Claims with 95% ranges

| step | client | claim | value | 95% range | n | status |
|---|---|---|---:|---|---:|---|
| 1A |  | In-niche vs off-topic accuracy, vs Claude's hand labels | 91% | 87% – 94% | 353 | proven |
| 1A |  | Right niche (main or 2nd), vs Claude's hand labels | 83% | 76% – 88% | 158 | not yet proven above 80% |
| 1A |  | In-niche vs off-topic accuracy, vs the team's labels | 100% | 21% – 100% | 1 | weak (few labels) |
| 1A |  | Right niche (main or 2nd), vs the team's labels | 100% | 21% – 100% | 1 | weak (few labels) |
| 1A |  | In-niche vs off-topic accuracy, vs the AI reviewer's labels | 95% | 93% – 97% | 623 | proven |
| 1A |  | Right niche (main or 2nd), vs the AI reviewer's labels | 93% | 88% – 96% | 208 | proven |
| 1A |  | AI reviewer agrees with the team (random audits + disagreements) | 100% | 21% – 100% | 1 | weak (few audits) |
| 2A |  | Engage-list posts the AI reviewer judges worth replying to | 57% | 55% – 59% | 2744 | measured |
| 1B | Kenny_GTM | Seed map finds real engagers vs random accounts (lift) | 4.01x | 2.51x – 5.63x | 84 | proven |
| 1B | Kenny_GTM | Share of real engagers in the seed map (baseline niche share) | 27% | 19% – 38% | 84 | measured |
| 1B | MichLieben | Seed map finds real engagers vs random accounts (lift) | 5.98x | 4.44x – 7.77x | 386 | proven |
| 1B | MichLieben | Share of real engagers in the seed map (baseline niche share) | 20% | 16% – 24% | 386 | measured |
| 1B | Vick_Mucunski | Seed map finds real engagers vs random accounts (lift) | 9.52x | 3.20x – 17.21x | 15 | weak (few engagers) |
| 1B | Vick_Mucunski | Share of real engagers in the seed map (baseline niche share) | 33% | 15% – 58% | 15 | measured |
| 1B | VukConfidential | Seed map finds real engagers vs random accounts (lift) | 3.92x | 2.36x – 5.70x | 71 | proven |
| 1B | VukConfidential | Share of real engagers in the seed map (baseline niche share) | 27% | 18% – 38% | 71 | measured |
| 1B | imrenat | Seed map finds real engagers vs random accounts (lift) | 28.57x | 24.00x – 34.88x | 1 | weak (few engagers) |
| 1B | imrenat | Share of real engagers in the seed map (baseline niche share) | 100% | 21% – 100% | 1 | measured |
| 1B | itsalexvacca | Seed map finds real engagers vs random accounts (lift) | 5.50x | 4.23x – 7.03x | 458 | proven |
| 1B | itsalexvacca | Share of real engagers in the seed map (baseline niche share) | 18% | 15% – 22% | 458 | measured |
| 1B | mailankhong | Seed map finds real engagers vs random accounts (lift) | 9.96x | 2.73x – 19.74x | 8 | weak (few engagers) |
| 1B | mailankhong | Share of real engagers in the seed map (baseline niche share) | 38% | 14% – 69% | 8 | measured |
| 1B | nateandorsky | Seed map finds real engagers vs random accounts (lift) | 0.00x | 0.00x – 0.00x | 2 | weak (few engagers) |
| 1B | nateandorsky | Share of real engagers in the seed map (baseline niche share) | 0% | 0% – 66% | 2 | measured |
| 1B | nifinet | Seed map finds real engagers vs random accounts (lift) | 1.89x | 0.95x – 3.20x | 190 | not proven |
| 1B | nifinet | Share of real engagers in the seed map (baseline niche share) | 6% | 4% – 11% | 190 | measured |
| 1B | nikolak47 | Seed map finds real engagers vs random accounts (lift) | 4.22x | 3.36x – 5.19x | 348 | proven |
| 1B | nikolak47 | Share of real engagers in the seed map (baseline niche share) | 27% | 23% – 32% | 348 | measured |
| 1B | pierreherubel | Seed map finds real engagers vs random accounts (lift) | 4.00x | 2.08x – 6.25x | 105 | proven |
| 1B | pierreherubel | Share of real engagers in the seed map (baseline niche share) | 13% | 8% – 21% | 105 | measured |
| 1C | Kenny_GTM | format = article: vs own usual level | 1.46x | 1.01x – 2.22x | 31 | proven better |
| 1C | Kenny_GTM | format = quote post: vs own usual level | 0.61x | 0.38x – 0.90x | 42 | proven worse |
| 1C | Kenny_GTM | topic = gtm / build gtm / complete: vs own usual level | 1.49x | 1.12x – 3.16x | 26 | proven better |
| 1C | MichLieben | format = thread: vs own usual level | 1.87x | 1.52x – 2.58x | 36 | proven better |
| 1C | MichLieben | hook = giveaway / comment-to-get: vs own usual level | 5.34x | 1.45x – 42.94x | 38 | proven better |
| 1C | MichLieben | topic = claude / coldiq / lead: vs own usual level | 1.83x | 1.05x – 2.51x | 58 | proven better |
| 1C | MichLieben | length = 1,000+: vs own usual level | 1.55x | 1.18x – 1.84x | 127 | proven better |
| 1C | MichLieben | length = 100-280: vs own usual level | 0.71x | 0.45x – 0.88x | 79 | proven worse |
| 1C | MichLieben | hour_block = 18-23 UTC: vs own usual level | 0.84x | 0.68x – 0.99x | 176 | proven worse |
| 1C | MichLieben | weekday = Sun: vs own usual level | 1.44x | 1.01x – 1.92x | 29 | proven better |
| 1C | MichLieben | day_slot = 1st post of day: vs own usual level | 1.34x | 1.07x – 1.53x | 219 | proven better |
| 1C | MichLieben | day_slot = 3rd+: vs own usual level | 0.67x | 0.45x – 0.88x | 96 | proven worse |
| 1C | Tycho_luijten | hook = statement: vs own usual level | 0.86x | 0.60x – 1.00x | 48 | proven worse |
| 1C | Tycho_luijten | hour_block = 18-23 UTC: vs own usual level | 0.81x | 0.64x – 1.00x | 28 | proven worse |
| 1C | VukConfidential | weekday = Mon: vs own usual level | 1.83x | 1.02x – 2.34x | 21 | proven better |
| 1C | itsalexvacca | hook = giveaway / comment-to-get: vs own usual level | 8.58x | 2.29x – 19.69x | 37 | proven better |
| 1C | itsalexvacca | hook = number / result: vs own usual level | 0.69x | 0.52x – 0.91x | 77 | proven worse |
| 1C | itsalexvacca | topic = account / clay / signal: vs own usual level | 1.50x | 1.13x – 2.03x | 76 | proven better |
| 1C | itsalexvacca | topic = pov / outbound / outbound playbook: vs own usual level | 0.60x | 0.43x – 0.86x | 60 | proven worse |
| 1C | itsalexvacca | topic = services / software / ai: vs own usual level | 1.33x | 1.03x – 2.14x | 65 | proven better |
| 1C | itsalexvacca | length = 100-280: vs own usual level | 0.65x | 0.49x – 0.87x | 74 | proven worse |
| 1C | itsalexvacca | hour_block = 12-17 UTC: vs own usual level | 1.24x | 1.03x – 1.45x | 254 | proven better |
| 1C | itsalexvacca | weekday = Sun: vs own usual level | 1.34x | 1.17x – 2.35x | 31 | proven better |
| 1C | itsalexvacca | day_slot = 1st post of day: vs own usual level | 1.30x | 1.08x – 1.48x | 219 | proven better |
| 1C | itsalexvacca | day_slot = 3rd+: vs own usual level | 0.59x | 0.44x – 0.85x | 96 | proven worse |
| 1C | mailankhong | format = quote post: vs own usual level | 0.21x | 0.00x – 0.66x | 32 | proven worse |
| 1C | mailankhong | topic = product / growth / company: vs own usual level | 0.31x | 0.16x – 0.77x | 17 | proven worse |
| 1C | mailankhong | length = 100-280: vs own usual level | 0.26x | 0.00x – 0.50x | 27 | proven worse |
| 1C | mailankhong | hour_block = 06-11 UTC: vs own usual level | 0.21x | 0.09x – 0.88x | 19 | proven worse |
| 1C | nateandorsky | hour_block = 12-17 UTC: vs own usual level | 0.18x | 0.00x – 0.89x | 51 | proven worse |
| 1C | nateandorsky | day_slot = 1st post of day: vs own usual level | 0.18x | 0.00x – 0.89x | 51 | proven worse |
| 1C | nifinet | format = article: vs own usual level | 4.84x | 2.31x – 8.54x | 33 | proven better |
| 1C | nifinet | format = quote post: vs own usual level | 0.49x | 0.29x – 0.84x | 98 | proven worse |
| 1C | nifinet | topic = laptop / great / gift: vs own usual level | 0.38x | 0.12x – 0.90x | 32 | proven worse |
| 1C | nifinet | topic = outbound / signal based / based: vs own usual level | 3.96x | 1.74x – 8.57x | 21 | proven better |
| 1C | nikolak47 | format = long-form post: vs own usual level | 1.23x | 1.02x – 1.48x | 109 | proven better |
| 1C | nikolak47 | format = quote post: vs own usual level | 0.58x | 0.43x – 0.97x | 46 | proven worse |
| memory | Kenny_GTM | emerging: format = article (better, own evidence) | 1.42x | 1.14x – 1.88x | 25 | emerging since 2026-11-22 |
| memory | Kenny_GTM | habit: format = quote post (worse, own evidence) | 0.61x | 0.46x – 1.08x | 31 | habit since 2026-09-27 |
| memory | MichLieben | habit: day_slot = 1st post of day (better, own evidence) | 1.32x | 1.06x – 1.49x | 210 | habit since 2026-08-23 |
| memory | MichLieben | habit: day_slot = 3rd+ (worse, own evidence) | 0.65x | 0.46x – 0.84x | 93 | habit since 2026-08-30 |
| memory | MichLieben | habit: format = thread (better, own evidence) | 1.69x | 1.25x – 2.35x | 34 | habit since 2026-09-13 |
| memory | MichLieben | habit: hook = giveaway / comment-to-get (better, own evidence) (reach only - never recommended) | 4.79x | 1.65x – 19.02x | 36 | habit since 2026-10-04 |
| memory | MichLieben | emerging: hour_block = 18-23 UTC (worse, own evidence) | 0.82x | 0.67x – 0.96x | 168 | emerging since 2026-11-22 |
| memory | MichLieben | habit: length = 1,000+ (better, own evidence) | 1.44x | 1.14x – 1.72x | 122 | habit since 2026-09-06 |
| memory | MichLieben | habit: length = 100-280 (worse, own evidence) | 0.73x | 0.46x – 0.90x | 78 | habit since 2026-10-25 |
| memory | VukConfidential | habit: format = article (better, learned from all clients) | 1.61x | 1.06x – 2.18x | 19 | habit since 2026-10-25 |
| memory | imrenat | habit: hook = statement (worse, learned from all clients) | 0.76x | 0.57x – 0.90x | 2 | habit since 2026-08-23 |
| memory | itsalexvacca | emerging: day_slot = 1st post of day (better, own evidence) | 1.27x | 1.05x – 1.44x | 209 | emerging since 2026-11-15 |
| memory | itsalexvacca | habit: day_slot = 3rd+ (worse, own evidence) | 0.58x | 0.45x – 0.74x | 93 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hook = giveaway / comment-to-get (better, own evidence) (reach only - never recommended) | 5.72x | 2.00x – 13.11x | 35 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hook = number / result (worse, own evidence) | 0.75x | 0.60x – 0.94x | 77 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hour_block = 12-17 UTC (better, own evidence) | 1.23x | 1.05x – 1.42x | 246 | habit since 2026-09-06 |
| memory | itsalexvacca | emerging: hour_block = 18-23 UTC (worse, own evidence) | 0.77x | 0.64x – 0.98x | 168 | emerging since 2026-11-22 |
| memory | itsalexvacca | habit: length = 100-280 (worse, own evidence) | 0.70x | 0.43x – 0.88x | 71 | habit since 2026-11-01 |
| memory | itsalexvacca | emerging: topic = pov / finding / free (worse, own evidence) | 0.64x | 0.51x – 0.97x | 65 | emerging since 2026-11-22 |
| memory | itsalexvacca | emerging: topic = pov / free / sauce (worse, own evidence) | 0.64x | 0.43x – 0.99x | 69 | emerging since 2026-11-01 |
| memory | itsalexvacca | emerging: topic = services / software / ai (better, own evidence) | 1.45x | 1.16x – 2.29x | 57 | emerging since 2026-11-15 |
| memory | itsalexvacca | habit: topic = services / software / services software (better, own evidence) | 1.44x | 1.14x – 2.39x | 51 | habit since 2026-08-23 |
| memory | itsivanfalco | emerging: format = quote post (worse, learned from all clients) | 0.57x | 0.37x – 1.06x | 11 | emerging since 2026-11-01 |
| memory | kennyrueter | habit: format = thread (better, learned from all clients) | 2.55x | 1.15x – 4.55x | 10 | habit since 2026-08-23 |
| memory | mailankhong | habit: format = quote post (worse, own evidence) | 0.32x | 0.15x – 0.73x | 32 | habit since 2026-11-08 |
| memory | mailankhong | emerging: hook = statement (worse, own evidence) | 0.53x | 0.33x – 1.24x | 45 | emerging since 2026-11-15 |
| memory | mailankhong | habit: hour_block = 06-11 UTC (worse, learned from all clients) | 0.46x | 0.18x – 0.88x | 19 | habit since 2026-11-22 |
| memory | mailankhong | habit: length = 100-280 (worse, own evidence) | 0.42x | 0.14x – 0.69x | 27 | habit since 2026-11-08 |
| memory | mailankhong | habit: topic = product / growth / company (worse, own evidence) | 0.31x | 0.21x – 0.77x | 17 | habit since 2026-11-08 |
| memory | nateandorsky | emerging: day_slot = 1st post of day (worse, own evidence) | 0.30x | 0.11x – 1.11x | 51 | emerging since 2026-10-18 |
| memory | nateandorsky | emerging: hour_block = 12-17 UTC (worse, own evidence) | 0.30x | 0.12x – 0.96x | 51 | emerging since 2026-11-01 |
| memory | nateandorsky | emerging: length = 281-1,000 (worse, learned from all clients) | 0.37x | 0.27x – 0.97x | 11 | emerging since 2026-11-08 |
| memory | nifinet | habit: format = article (better, own evidence) | 2.98x | 1.75x – 4.59x | 33 | habit since 2026-08-23 |
| memory | nifinet | habit: format = quote post (worse, own evidence) | 0.51x | 0.32x – 0.79x | 98 | habit since 2026-08-30 |
| memory | nifinet | habit: hour_block = 00-05 UTC (worse, learned from all clients) | 0.27x | 0.05x – 0.62x | 12 | habit since 2026-09-20 |
| memory | nifinet | habit: topic = outbound / signal based / based (better, own evidence) | 3.96x | 1.70x – 8.56x | 21 | habit since 2026-11-22 |
| memory | nifinet | habit: topic = outbound / signal based / based outbound (better, own evidence) | 3.40x | 1.90x – 7.37x | 19 | habit since 2026-10-11 |
| memory | nikolak47 | habit: format = long-form post (better, own evidence) | 1.21x | 1.02x – 1.38x | 109 | habit since 2026-10-25 |
| memory | nikolak47 | habit: format = quote post (worse, own evidence) | 0.59x | 0.45x – 0.94x | 46 | habit since 2026-10-11 |
| memory | nikolak47 | habit: topic = claude / choose / death (worse, own evidence) | 0.64x | 0.10x – 0.95x | 19 | habit since 2026-11-22 |
| memory | nikolak47 | emerging: topic = claude / saastanak / launch (worse, own evidence) | 0.46x | 0.13x – 1.12x | 17 | emerging since 2026-10-25 |
| memory | nikolak47 | habit: topic = saas / saas arr / arr (better, own evidence) | 1.93x | 0.91x – 4.22x | 23 | habit since 2026-10-18 |
| 1D |  | Model ranks an account's posts (within-author Spearman) | 0.21 | 0.19 – 0.22 | 973 | measured |
| 1D |  | Model beats the best simple baseline (difference in ranking) | 0.17 | 0.15 – 0.19 | 973 | proven |
| 3 |  | Live forecasts of bookmarks inside their 80% range | 74% | 65% – 81% | 117 | measured |
| 3 |  | Live forecasts of likes inside their 80% range | 78% | 69% – 84% | 117 | measured |
| 3 |  | Live forecasts of quotes inside their 80% range | 85% | 77% – 90% | 117 | measured |
| 3 |  | Live forecasts of replies inside their 80% range | 81% | 73% – 87% | 117 | measured |
| 3 |  | Live forecasts of reposts inside their 80% range | 80% | 72% – 87% | 117 | measured |
| 3 |  | Live forecasts of views inside their 80% range | 74% | 65% – 81% | 117 | measured |
| 3 |  | Live forecasts of xscore inside their 80% range | 79% | 71% – 86% | 117 | measured |
| data | itsalexvacca | Share of replies + quotes X lets us collect | 58% | 55% – 60% | 1294 | measured |
| data | MichLieben | Share of replies + quotes X lets us collect | 51% | 48% – 54% | 1112 | measured |
| data | nifinet | Share of replies + quotes X lets us collect | 45% | 36% – 54% | 121 | measured |
| data | VukConfidential | Share of replies + quotes X lets us collect | 62% | 56% – 68% | 271 | measured |
| data | nikolak47 | Share of replies + quotes X lets us collect | 61% | 58% – 64% | 837 | measured |
| data | Vick_Mucunski | Share of replies + quotes X lets us collect | 44% | 30% – 60% | 36 | measured |
| data | Kenny_GTM | Share of replies + quotes X lets us collect | 44% | 38% – 50% | 273 | measured |
| data | mailankhong | Share of replies + quotes X lets us collect | 18% | 10% – 31% | 50 | measured |
| data | pierreherubel | Share of replies + quotes X lets us collect | 56% | 49% – 62% | 217 | measured |
| data | nateandorsky | Share of replies + quotes X lets us collect | 75% | 30% – 95% | 4 | measured |
| data | imrenat | Share of replies + quotes X lets us collect | 100% | 21% – 100% | 1 | measured |
