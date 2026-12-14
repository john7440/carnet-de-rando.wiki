# Routes and measurements

[Français](Traces-et-mesures) · **English**

The model proposes waypoints. The server calculates distance, ascent, descent, duration, elevation and temperature independently.

1. IGN pedestrian routing connects the start, one to four waypoints and the finish.
2. A route more than three times the straight-line distance is treated as an implausible detour; the result is marked as a conservative straight-line estimate multiplied by 1.3.
3. Waypoints within 50 m of the preceding point or finish are dropped to avoid artificial backtracking.
4. An 8 m simplification tolerance keeps the geometry light without losing switchbacks.

Elevation comes from IGN RGE ALTI, with an Open-Meteo fallback. Changes under 3 m are ignored through hysteresis so noise does not inflate ascent. The profile is resampled at regular intervals, with up to 200 points for the chart and GPX. The simplified Swiss walking-time method assumes 4 km/h on the flat, 300 m/h uphill and 500 m/h downhill, excluding stops.

The forecast is sampled at the stage’s highest point and includes temperature, precipitation and probability, and wind. Beyond 16 days, the app says the forecast will become available later. The SVG profile uses a color per day, links pointer and keyboard movement to the same map point, and includes a landmark table for screen readers.

[[images/etape.webp|alt=Stage elevation profile at kilometer seven with a weather panel warning of snow pellets and frost]]
