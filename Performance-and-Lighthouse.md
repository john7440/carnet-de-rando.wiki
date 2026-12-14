# Performance and Lighthouse

[Français](Performance-et-Lighthouse) · **English**

These results are from 9 December 2026 using Lighthouse 13.7 on a Brotli-compressed production build. Mobile was a simulated Moto G Power on slow 4G with 4× CPU slowdown. Scores are performance, accessibility, best practices, SEO.

| Page or step | Mobile | Desktop |
|---|---|---|
| Home, legal and home with a saved trip | 100 · 100 · 100 · 100 | 100 · 100 · 100 · 100 |
| Open saved trip (performance, best practices) | 83–90 · 95 | 100 · 100 |
| Displayed itinerary (accessibility, best practices, SEO) | 100 · 100 · 100 | 100 · 100 · 100 |

| Home metric | Mobile | Desktop |
|---|---|---|
| FCP | 0.8 s | 0.2 s |
| LCP | 1.8 s | 0.5 s |
| TBT | 0 ms | 30 ms |
| CLS | 0 | 0 |

The itinerary has no separate URL. The measurement flow loads the home page with a saved trip, opens it, then audits the displayed view.

[[images/lighthouse-mobile.webp|alt=Mobile Lighthouse results for the three-step saved-trip flow]]

[[images/lighthouse-ordinateur.webp|alt=Desktop Lighthouse results for the three-step saved-trip flow]]

| Finding | Change | Measured effect |
|---|---|---|
| Missing robots.txt | Added robots.txt | SEO 92 → 100 |
| Font shifted the desktop form | Preloaded it from HTML | CLS 0.14 → 0 |
| Hero image discovered late on mobile | Preloaded it and served a 1,200 px small-screen version | LCP 3.4 s → 1.8 s |
| Oversized destination thumbnails | Added 480 px alternatives | 57–159 KB → 18–50 KB each |
| Tiles competed with opening the trip | Started offline downloads after display | 147 → 6 tile requests during opening |
| English-formatted figures | Used French locale | 12,9 km and 1 045 m |

Leaflet initialization forces layout across the page (~200 ms on simulated mobile). Delaying it did not measurably help. OpenTopoMap only offers 256 px tiles, resulting in mobile best practices of 95 during opening. Identical runs varied between 270 and 390 ms of blocking time, so mobile performance is reported as a range.

Home JavaScript is 82 KB compressed; the itinerary bundle including Leaflet is 53 KB, loaded separately during idle time. Photos use two WebP sizes and the app uses one variable DM Sans font.
