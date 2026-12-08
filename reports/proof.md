# Phase 1 proof · 08 Dec 2026 21:58 UTC

## Trust checks

- ✅ **Our data matches xplatform post by post (same posts; likes/views within 5%)**: 2026-11, UTC days: itsalexvacca 119 posts, MichLieben 356 posts, nifinet 22 posts, VukConfidential 94 posts, nikolak47 142 posts, Vick_Mucunski 6 posts, Kenny_GTM 95 posts, thejcron 2 posts, pierreherubel 156 posts, nateandorsky 5 posts
- ✅ **No client data leaks into what we measure**: hold-out map has no clients; 1C and tracking read the hold-out map
- ✅ **Data is fresh (posts < 36h, daily steps < 36h, weekly < 8 days)**: newest post 5h old; engage 10h ago; content 10h ago; segments 67h ago; seeds 67h ago; backtest 66h ago; live 0h ago; memory 66h ago; forecast-train 66h ago; live-check 0h ago
- ⚠️ **Every claim rests on enough data (weak ones are flagged, not hidden)**: 1A  In-niche vs off-topic accuracy, vs the team's labels (n=1); 1A  Right niche (main or 2nd), vs the team's labels (n=1); 1A  AI reviewer agrees with the team (random audits + disagreements) (n=1); 1B Vick_Mucunski Seed map finds real engagers vs random accounts (lift) (n=14); 1B imrenat Seed map finds real engagers vs random accounts (lift) (n=1); 1B mailankhong Seed map finds real engagers vs random accounts (lift) (n=4); 1B nateandorsky Seed map finds real engagers vs random accounts (lift) (n=2)
- ✅ **1D test uses only posts after the split date**: earliest test post 15 Oct 2026 (split 2026-10-15)
- ⚠️ **AI reviewer stays in line with the team (>= 80% agreement)**: only 1 accounts reviewed by both so far; need 30 to judge
- ✅ **Long-term memory is built and stable**: 17 weeks in memory (31 habit, 3 fading, 12 emerging, 7 forgotten, 9 new); no client's situation changed
- ✅ **Forecasts are honest (80% ranges hold; frozen before results)**: 173 live posts forecast before their results; live 80% inside (95% range 77%-82%, n=1099)

## Claims with 95% ranges

| step | client | claim | value | 95% range | n | status |
|---|---|---|---:|---|---:|---|
| 1A |  | In-niche vs off-topic accuracy, vs Claude's hand labels | 91% | 88% – 94% | 353 | proven |
| 1A |  | Right niche (main or 2nd), vs Claude's hand labels | 81% | 75% – 87% | 156 | not yet proven above 80% |
| 1A |  | In-niche vs off-topic accuracy, vs the team's labels | 100% | 21% – 100% | 1 | weak (few labels) |
| 1A |  | Right niche (main or 2nd), vs the team's labels | 100% | 21% – 100% | 1 | weak (few labels) |
| 1A |  | In-niche vs off-topic accuracy, vs the AI reviewer's labels | 95% | 93% – 96% | 725 | proven |
| 1A |  | Right niche (main or 2nd), vs the AI reviewer's labels | 91% | 87% – 94% | 247 | proven |
| 1A |  | AI reviewer agrees with the team (random audits + disagreements) | 100% | 21% – 100% | 1 | weak (few audits) |
| 2A |  | Engage-list posts the AI reviewer judges worth replying to | 57% | 55% – 58% | 3104 | measured |
| 1B | Kenny_GTM | Seed map finds real engagers vs random accounts (lift) | 3.56x | 2.33x – 5.01x | 95 | proven |
| 1B | Kenny_GTM | Share of real engagers in the seed map (baseline niche share) | 25% | 18% – 35% | 95 | measured |
| 1B | MichLieben | Seed map finds real engagers vs random accounts (lift) | 5.30x | 4.03x – 6.88x | 404 | proven |
| 1B | MichLieben | Share of real engagers in the seed map (baseline niche share) | 21% | 17% – 25% | 404 | measured |
| 1B | Vick_Mucunski | Seed map finds real engagers vs random accounts (lift) | 8.32x | 2.06x – 15.96x | 14 | weak (few engagers) |
| 1B | Vick_Mucunski | Share of real engagers in the seed map (baseline niche share) | 29% | 12% – 55% | 14 | measured |
| 1B | VukConfidential | Seed map finds real engagers vs random accounts (lift) | 4.60x | 3.16x – 6.06x | 98 | proven |
| 1B | VukConfidential | Share of real engagers in the seed map (baseline niche share) | 33% | 24% – 42% | 98 | measured |
| 1B | imrenat | Seed map finds real engagers vs random accounts (lift) | 29.13x | 24.39x – 35.29x | 1 | weak (few engagers) |
| 1B | imrenat | Share of real engagers in the seed map (baseline niche share) | 100% | 21% – 100% | 1 | measured |
| 1B | itsalexvacca | Seed map finds real engagers vs random accounts (lift) | 4.31x | 3.25x – 5.49x | 527 | proven |
| 1B | itsalexvacca | Share of real engagers in the seed map (baseline niche share) | 17% | 14% – 21% | 527 | measured |
| 1B | mailankhong | Seed map finds real engagers vs random accounts (lift) | 21.84x | 7.42x – 32.98x | 4 | weak (few engagers) |
| 1B | mailankhong | Share of real engagers in the seed map (baseline niche share) | 75% | 30% – 95% | 4 | measured |
| 1B | nateandorsky | Seed map finds real engagers vs random accounts (lift) | 0.00x | 0.00x – 0.00x | 2 | weak (few engagers) |
| 1B | nateandorsky | Share of real engagers in the seed map (baseline niche share) | 0% | 0% – 66% | 2 | measured |
| 1B | nifinet | Seed map finds real engagers vs random accounts (lift) | 5.60x | 2.36x – 9.43x | 36 | proven |
| 1B | nifinet | Share of real engagers in the seed map (baseline niche share) | 22% | 12% – 38% | 36 | measured |
| 1B | nikolak47 | Seed map finds real engagers vs random accounts (lift) | 4.23x | 3.35x – 5.29x | 347 | proven |
| 1B | nikolak47 | Share of real engagers in the seed map (baseline niche share) | 28% | 23% – 33% | 347 | measured |
| 1B | pierreherubel | Seed map finds real engagers vs random accounts (lift) | 2.88x | 1.44x – 4.59x | 105 | proven |
| 1B | pierreherubel | Share of real engagers in the seed map (baseline niche share) | 11% | 7% – 19% | 105 | measured |
| 1C | Kenny_GTM | format = quote post: vs own usual level | 0.56x | 0.32x – 0.90x | 45 | proven worse |
| 1C | Kenny_GTM | topic = gtm / build gtm / complete: vs own usual level | 1.61x | 1.22x – 3.60x | 24 | proven better |
| 1C | MichLieben | format = thread: vs own usual level | 1.80x | 1.41x – 2.04x | 38 | proven better |
| 1C | MichLieben | hook = giveaway / comment-to-get: vs own usual level | 5.23x | 1.40x – 37.22x | 39 | proven better |
| 1C | MichLieben | topic = list / claude / data: vs own usual level | 1.53x | 1.01x – 1.92x | 91 | proven better |
| 1C | MichLieben | topic = outbound / ai / agent: vs own usual level | 0.53x | 0.38x – 0.89x | 30 | proven worse |
| 1C | MichLieben | length = 1,000+: vs own usual level | 1.53x | 1.18x – 1.84x | 131 | proven better |
| 1C | MichLieben | length = 100-280: vs own usual level | 0.71x | 0.46x – 0.88x | 80 | proven worse |
| 1C | MichLieben | hour_block = 18-23 UTC: vs own usual level | 0.84x | 0.68x – 1.00x | 180 | proven worse |
| 1C | MichLieben | weekday = Sun: vs own usual level | 1.44x | 1.01x – 1.92x | 29 | proven better |
| 1C | MichLieben | day_slot = 1st post of day: vs own usual level | 1.33x | 1.06x – 1.50x | 224 | proven better |
| 1C | MichLieben | day_slot = 3rd+: vs own usual level | 0.67x | 0.46x – 0.88x | 98 | proven worse |
| 1C | Tycho_luijten | hook = statement: vs own usual level | 0.86x | 0.60x – 1.00x | 48 | proven worse |
| 1C | Tycho_luijten | hour_block = 18-23 UTC: vs own usual level | 0.81x | 0.64x – 1.00x | 28 | proven worse |
| 1C | VukConfidential | weekday = Mon: vs own usual level | 1.83x | 1.02x – 2.34x | 21 | proven better |
| 1C | itsalexvacca | hook = giveaway / comment-to-get: vs own usual level | 8.58x | 2.26x – 19.69x | 37 | proven better |
| 1C | itsalexvacca | hook = number / result: vs own usual level | 0.69x | 0.52x – 0.91x | 77 | proven worse |
| 1C | itsalexvacca | topic = ai / services / software: vs own usual level | 1.42x | 1.07x – 2.30x | 54 | proven better |
| 1C | itsalexvacca | length = 1,000+: vs own usual level | 1.33x | 1.07x – 1.66x | 134 | proven better |
| 1C | itsalexvacca | length = 100-280: vs own usual level | 0.63x | 0.47x – 0.88x | 75 | proven worse |
| 1C | itsalexvacca | hour_block = 12-17 UTC: vs own usual level | 1.24x | 1.01x – 1.43x | 258 | proven better |
| 1C | itsalexvacca | weekday = Sun: vs own usual level | 1.34x | 1.17x – 2.32x | 31 | proven better |
| 1C | itsalexvacca | day_slot = 1st post of day: vs own usual level | 1.30x | 1.08x – 1.49x | 223 | proven better |
| 1C | itsalexvacca | day_slot = 3rd+: vs own usual level | 0.59x | 0.43x – 0.81x | 98 | proven worse |
| 1C | mailankhong | format = quote post: vs own usual level | 0.21x | 0.00x – 0.66x | 32 | proven worse |
| 1C | mailankhong | topic = product / growth / company: vs own usual level | 0.31x | 0.16x – 0.77x | 17 | proven worse |
| 1C | mailankhong | length = 100-280: vs own usual level | 0.26x | 0.00x – 0.50x | 27 | proven worse |
| 1C | mailankhong | hour_block = 06-11 UTC: vs own usual level | 0.21x | 0.09x – 0.88x | 19 | proven worse |
| 1C | nateandorsky | hour_block = 12-17 UTC: vs own usual level | 0.18x | 0.00x – 0.89x | 51 | proven worse |
| 1C | nateandorsky | day_slot = 1st post of day: vs own usual level | 0.18x | 0.00x – 0.89x | 51 | proven worse |
| 1C | nifinet | format = article: vs own usual level | 4.84x | 2.31x – 8.54x | 33 | proven better |
| 1C | nifinet | format = quote post: vs own usual level | 0.43x | 0.25x – 0.79x | 101 | proven worse |
| 1C | nifinet | topic = outbound / signal based / based: vs own usual level | 3.38x | 1.70x – 8.54x | 21 | proven better |
| 1C | nikolak47 | format = long-form post: vs own usual level | 1.23x | 1.02x – 1.48x | 109 | proven better |
| 1C | nikolak47 | format = quote post: vs own usual level | 0.58x | 0.43x – 0.97x | 46 | proven worse |
| memory | Kenny_GTM | emerging: format = article (better, own evidence) | 1.41x | 0.94x – 1.91x | 29 | emerging since 2026-11-22 |
| memory | Kenny_GTM | habit: format = quote post (worse, own evidence) | 0.61x | 0.41x – 0.94x | 41 | habit since 2026-09-27 |
| memory | MichLieben | habit: day_slot = 1st post of day (better, own evidence) | 1.32x | 1.06x – 1.45x | 217 | habit since 2026-08-23 |
| memory | MichLieben | habit: day_slot = 3rd+ (worse, own evidence) | 0.66x | 0.47x – 0.86x | 95 | habit since 2026-08-30 |
| memory | MichLieben | habit: format = thread (better, own evidence) | 1.70x | 1.26x – 2.34x | 36 | habit since 2026-09-13 |
| memory | MichLieben | habit: hook = giveaway / comment-to-get (better, own evidence) (reach only - never recommended) | 3.84x | 1.41x – 17.22x | 37 | habit since 2026-10-04 |
| memory | MichLieben | emerging: hour_block = 18-23 UTC (worse, own evidence) | 0.85x | 0.71x – 0.99x | 173 | emerging since 2026-11-22 |
| memory | MichLieben | habit: length = 1,000+ (better, own evidence) | 1.46x | 1.15x – 1.73x | 127 | habit since 2026-09-06 |
| memory | MichLieben | habit: length = 100-280 (worse, own evidence) | 0.73x | 0.48x – 0.89x | 79 | habit since 2026-10-25 |
| memory | VukConfidential | habit: format = article (better, learned from all clients) | 1.61x | 0.99x – 2.09x | 19 | habit since 2026-10-25 |
| memory | imrenat | habit: hook = statement (worse, learned from all clients) | 0.77x | 0.51x – 0.86x | 2 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: day_slot = 1st post of day (better, own evidence) | 1.27x | 1.15x – 1.45x | 216 | habit since 2026-11-29 |
| memory | itsalexvacca | habit: day_slot = 3rd+ (worse, own evidence) | 0.59x | 0.43x – 0.76x | 96 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hook = giveaway / comment-to-get (better, own evidence) (reach only - never recommended) | 5.16x | 1.56x – 10.97x | 37 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hook = number / result (worse, own evidence) | 0.74x | 0.61x – 0.96x | 77 | habit since 2026-08-23 |
| memory | itsalexvacca | habit: hour_block = 12-17 UTC (better, own evidence) | 1.24x | 1.13x – 1.42x | 252 | habit since 2026-09-06 |
| memory | itsalexvacca | emerging: hour_block = 18-23 UTC (worse, own evidence) | 0.78x | 0.67x – 1.04x | 173 | emerging since 2026-11-22 |
| memory | itsalexvacca | habit: length = 100-280 (worse, own evidence) | 0.70x | 0.51x – 0.96x | 73 | habit since 2026-11-01 |
| memory | itsalexvacca | emerging: topic = pov / finding / free (worse, own evidence) | 0.64x | 0.51x – 0.97x | 65 | emerging since 2026-11-22 |
| memory | itsalexvacca | emerging: topic = pov / free / sauce (worse, own evidence) | 0.64x | 0.43x – 0.99x | 69 | emerging since 2026-11-01 |
| memory | itsalexvacca | emerging: topic = services / software / ai (better, own evidence) | 1.45x | 1.16x – 2.29x | 57 | emerging since 2026-11-15 |
| memory | itsalexvacca | habit: topic = services / software / services software (better, own evidence) | 1.44x | 1.14x – 2.39x | 51 | habit since 2026-08-23 |
| memory | itsivanfalco | emerging: format = quote post (worse, learned from all clients) | 0.57x | 0.38x – 0.99x | 11 | emerging since 2026-11-01 |
| memory | kennyrueter | habit: format = thread (better, learned from all clients) | 2.55x | 0.99x – 4.68x | 10 | habit since 2026-08-23 |
| memory | mailankhong | habit: format = quote post (worse, own evidence) | 0.32x | 0.15x – 0.69x | 32 | habit since 2026-11-08 |
| memory | mailankhong | habit: hour_block = 06-11 UTC (worse, learned from all clients) | 0.46x | 0.20x – 0.94x | 19 | habit since 2026-11-22 |
| memory | mailankhong | habit: length = 100-280 (worse, own evidence) | 0.42x | 0.13x – 0.72x | 27 | habit since 2026-11-08 |
| memory | mailankhong | habit: topic = product / growth / company (worse, own evidence) | 0.31x | 0.16x – 0.74x | 17 | habit since 2026-11-08 |
| memory | nateandorsky | emerging: day_slot = 1st post of day (worse, own evidence) | 0.30x | 0.12x – 0.96x | 51 | emerging since 2026-10-18 |
| memory | nateandorsky | emerging: format = long-form post (worse, own evidence) | 0.14x | 0.13x – 0.83x | 39 | emerging since 2026-11-29 |
| memory | nateandorsky | habit: hour_block = 12-17 UTC (worse, own evidence) | 0.30x | 0.12x – 0.95x | 51 | habit since 2026-11-29 |
| memory | nateandorsky | emerging: length = 281-1,000 (worse, learned from all clients) | 0.37x | 0.25x – 1.01x | 11 | emerging since 2026-11-08 |
| memory | nifinet | habit: format = article (better, own evidence) | 2.98x | 1.83x – 4.21x | 33 | habit since 2026-08-23 |
| memory | nifinet | habit: format = quote post (worse, own evidence) | 0.51x | 0.35x – 0.82x | 98 | habit since 2026-08-30 |
| memory | nifinet | habit: hour_block = 00-05 UTC (worse, learned from all clients) | 0.27x | 0.05x – 0.80x | 12 | habit since 2026-09-20 |
| memory | nifinet | emerging: length = 100-280 (worse, own evidence) | 0.57x | 0.29x – 0.96x | 51 | emerging since 2026-11-29 |
| memory | nifinet | habit: topic = outbound / signal based / based (better, own evidence) | 3.38x | 1.74x – 8.56x | 21 | habit since 2026-11-22 |
| memory | nifinet | habit: topic = outbound / signal based / based outbound (better, own evidence) | 3.40x | 1.90x – 7.37x | 19 | habit since 2026-10-11 |
| memory | nikolak47 | habit: format = long-form post (better, own evidence) | 1.20x | 1.02x – 1.38x | 109 | habit since 2026-10-25 |
| memory | nikolak47 | habit: format = quote post (worse, own evidence) | 0.59x | 0.46x – 0.92x | 46 | habit since 2026-10-11 |
| memory | nikolak47 | habit: topic = claude / choose / death (worse, own evidence) | 0.64x | 0.15x – 0.95x | 19 | habit since 2026-11-22 |
| memory | nikolak47 | emerging: topic = claude / saastanak / launch (worse, own evidence) | 0.46x | 0.13x – 1.12x | 17 | emerging since 2026-10-25 |
| memory | nikolak47 | habit: topic = saas / saas arr / arr (better, own evidence) | 1.93x | 0.91x – 4.22x | 23 | habit since 2026-10-18 |
| 1D |  | Model ranks an account's posts (within-author Spearman) | 0.20 | 0.19 – 0.22 | 1053 | measured |
| 1D |  | Model beats the best simple baseline (difference in ranking) | 0.16 | 0.14 – 0.17 | 1053 | proven |
| 3 |  | Live forecasts of bookmarks inside their 80% range | 77% | 70% – 83% | 157 | measured |
| 3 |  | Live forecasts of likes inside their 80% range | 80% | 73% – 86% | 157 | measured |
| 3 |  | Live forecasts of quotes inside their 80% range | 84% | 78% – 89% | 157 | measured |
| 3 |  | Live forecasts of replies inside their 80% range | 80% | 73% – 85% | 157 | measured |
| 3 |  | Live forecasts of reposts inside their 80% range | 82% | 75% – 87% | 157 | measured |
| 3 |  | Live forecasts of views inside their 80% range | 73% | 65% – 79% | 157 | measured |
| 3 |  | Live forecasts of xscore inside their 80% range | 82% | 75% – 87% | 157 | measured |
| data | itsalexvacca | Share of replies + quotes X lets us collect | 54% | 51% – 57% | 1299 | measured |
| data | MichLieben | Share of replies + quotes X lets us collect | 49% | 46% – 52% | 1157 | measured |
| data | nifinet | Share of replies + quotes X lets us collect | 40% | 31% – 49% | 106 | measured |
| data | VukConfidential | Share of replies + quotes X lets us collect | 54% | 48% – 60% | 259 | measured |
| data | nikolak47 | Share of replies + quotes X lets us collect | 65% | 62% – 69% | 782 | measured |
| data | Vick_Mucunski | Share of replies + quotes X lets us collect | 48% | 33% – 65% | 33 | measured |
| data | Kenny_GTM | Share of replies + quotes X lets us collect | 40% | 35% – 46% | 303 | measured |
| data | mailankhong | Share of replies + quotes X lets us collect | 12% | 5% – 26% | 41 | measured |
| data | pierreherubel | Share of replies + quotes X lets us collect | 56% | 49% – 62% | 216 | measured |
| data | nateandorsky | Share of replies + quotes X lets us collect | 75% | 30% – 95% | 4 | measured |
| data | imrenat | Share of replies + quotes X lets us collect | 100% | 21% – 100% | 1 | measured |
