# Carnet de rando · technical wiki

[Français](Home) · **English**

Plan hikes in the French Alps with an integrated Claude Haiku assistant. Describe your trip in a sentence; the assistant chooses stages and huts, checks the weather at each stage’s highest point, and plots the route on IGN trails.

The application source is private. This wiki explains the design and measurements without reproducing the source.

| Page | What it covers |
|---|---|
| [Architecture](Architecture-English) | Components, request lifecycle and hosting |
| [Assistant and tools](Assistant-and-Tools) | How Claude plans an itinerary and what it cannot do |
| [Routes and measurements](Routes-and-Measurements) | IGN routes, elevation, duration and weather |
| [Tests and evaluations](Tests-and-Evaluations) | 57 unit tests, eight generation scenarios, and fixes |
| [Performance and Lighthouse](Performance-and-Lighthouse) | Scores, measurement method and improvements |
| [Accessibility and interface](Accessibility-and-Interface) | Contrast, keyboard use, day colors and French typography |
| [Offline use](Offline-Use) | Installable app, saved trips, offline maps, GPX and print |
| [Costs and privacy](Costs-and-Privacy) | Quotas, spending controls and data handling |

Claude chooses the route and writes advice. The server recalculates displayed figures from IGN and Open-Meteo data. The app uses React 19 and Leaflet; Cloudflare Workers runs the backend and executes Claude Haiku’s tools. The measured home page scored 100 in all four Lighthouse categories on desktop and on simulated mobile, and the accessibility checks detected no axe violations within their scope.

[[images/itineraire.webp|alt=Itinerary page showing the two-day route, totals, map and elevation profile]]
