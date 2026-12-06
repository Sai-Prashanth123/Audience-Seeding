# 1B hold-out test: are clients' real engagers in the seed map?

Seed map built **without any client-touching edge**. Engagers: last 60 days of replies + quotes from xplatform `x_engagements` (likes/retweets are not collectable).
Baseline: 3,000 random accounts from the 61,213-account corpus.

| client | segments | engagers | in seed map | random baseline | lift |
|---|---|---:|---:|---:|---:|
| itsalexvacca | b2b | 527 | 17.1% | 4.0% | 4.3x |
| MichLieben | b2b | 404 | 21.0% | 4.0% | 5.3x |
| nifinet | b2b | 36 | 22.2% | 4.0% | 5.6x |
| VukConfidential | b2b+ai | 98 | 32.7% | 7.1% | 4.6x |
| nikolak47 | tech+b2b | 347 | 27.7% | 6.5% | 4.2x |
| Vick_Mucunski | tech | 14 | 28.6% | 3.4% | 8.3x |
| itsivanfalco | b2b | 0 | 0.0% | 4.0% | 0.0x |
| Kenny_GTM | ai+b2b | 95 | 25.3% | 7.1% | 3.6x |
| mailankhong | ai | 4 | 75.0% | 3.4% | 21.8x |
| Tycho_luijten | b2b | 0 | 0.0% | 4.0% | 0.0x |
| thejcron | tech | 0 | 0.0% | 3.4% | 0.0x |
| kennyrueter | tech | 0 | 0.0% | 3.4% | 0.0x |
| pierreherubel | b2b | 105 | 11.4% | 4.0% | 2.9x |
| nateandorsky | ai+b2b | 2 | 0.0% | 7.1% | 0.0x |
| imrenat | tech | 1 | 100.0% | 3.4% | 29.1x |

In seed map = share of the client's distinct engagers who appear in the seed map of the client's segment(s). This is also the client's **baseline niche share** for later phases.
