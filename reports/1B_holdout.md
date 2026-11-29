# 1B hold-out test: are clients' real engagers in the seed map?

Seed map built **without any client-touching edge**. Engagers: last 60 days of replies + quotes from xplatform `x_engagements` (likes/retweets are not collectable).
Baseline: 3,000 random accounts from the 54,554-account corpus.

| client | segments | engagers | in seed map | random baseline | lift |
|---|---|---:|---:|---:|---:|
| itsalexvacca | b2b | 458 | 18.3% | 3.3% | 5.5x |
| MichLieben | b2b | 386 | 19.9% | 3.3% | 6.0x |
| nifinet | b2b | 190 | 6.3% | 3.3% | 1.9x |
| VukConfidential | b2b+ai | 71 | 26.8% | 6.8% | 3.9x |
| nikolak47 | tech+b2b | 348 | 27.0% | 6.4% | 4.2x |
| Vick_Mucunski | tech | 15 | 33.3% | 3.5% | 9.5x |
| itsivanfalco | b2b | 0 | 0.0% | 3.3% | 0.0x |
| Kenny_GTM | ai+b2b | 84 | 27.4% | 6.8% | 4.0x |
| mailankhong | ai | 8 | 37.5% | 3.8% | 10.0x |
| Tycho_luijten | b2b | 0 | 0.0% | 3.3% | 0.0x |
| thejcron | tech | 0 | 0.0% | 3.5% | 0.0x |
| kennyrueter | tech | 0 | 0.0% | 3.5% | 0.0x |
| pierreherubel | b2b | 105 | 13.3% | 3.3% | 4.0x |
| nateandorsky | ai+b2b | 2 | 0.0% | 6.8% | 0.0x |
| imrenat | tech | 1 | 100.0% | 3.5% | 28.6x |

In seed map = share of the client's distinct engagers who appear in the seed map of the client's segment(s). This is also the client's **baseline niche share** for later phases.
