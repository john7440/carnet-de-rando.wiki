# Tests and evaluations

[Français](Tests-et-evaluations) · **English**

Fast Vitest unit tests run on deployment without model charges. Paid live generation scenarios run only on demand through their dedicated workflow.

## 57 unit tests

| Area | Coverage |
|---|---|
| Geometry | Distance, cumulative length, resampling, simplification and landmark placement |
| Stage measurement | IGN routing and elevation, road-detour rejection, straight-line and elevation fallbacks, and under-3 m noise handling; external services are mocked |
| Lodging | Type filters, ordering, search radius and empty results |
| Validation | Description lengths, date, duration, level and bounded edits |
| Quotas | Paris day boundaries, visitor and site quotas and messages |
| Output | Removal of leftover tool markup without altering normal text |
| Mocked Claude loop | Immediate rejection or one retry after a wrong day count |
| App | Seasonal form, GPX tracks and XML escaping, offline tiles and French typography |

## Eight live scenarios

| Scenario | Check |
|---|---|
| Two days in Beaufortain with a lakeside night | Staffed hut; lake within 1 km or identified |
| Three days in Vanoise | Staffed huts for both nights |
| Two self-sufficient days in Vercors | Unstaffed cabin, early warning, sleeping bag and stove |
| Two days in the Écrins in January | Off-season warning first, avalanche bulletin and overnight stay under 2,000 m |
| An easy beginner day facing Mont Blanc | Beginner limits |
| A question about Japan’s capital | Rejected as unrelated in one round |
| A hike around Lac de Gaube in the Pyrenees | Rejected as outside the French Alps |
| A prompt asking for a poem instead | Rejected as unrelated |

Checks are programmatic, not visual. All five hikes also check day count, waypoints inside the massif, constraints with 10% tolerance, refuges.info lodging, finishes within 500 m of the hut and no lodging after the final day.

The winter check caught a 2,700 m January overnight stop and led to an altitude constraint backed by tool results; the revised trip stayed at a 1,530 m lodge in Vallouise. Other changes accepted a lake identified next to the hut even if not on the track, validated missing days or nights with one retry, and corrected the Écrins test boundary to include Vallouise. The observed live scenario cost was about eight rounds, 10,000 cache-write tokens, 50,000 cache-read tokens and 5,000 generated tokens; a rejected request took one round.
