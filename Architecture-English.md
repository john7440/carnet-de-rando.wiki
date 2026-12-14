# Architecture

[Français](Architecture) · **English**

| Layer | Technology | Role |
|---|---|---|
| Application | React 19, TypeScript, Vite | Form, progress updates, itinerary and saved trips |
| Map | Leaflet and OpenTopoMap | Daily routes, landmarks and linked elevation cursor |
| Installable app | Workbox service worker | Offline app and map tiles |
| Server | Cloudflare Workers | Validation, quotas, tool loop and final calculations |
| Model | Claude Haiku, Anthropic API | Stage and lodging choices; advice |
| Data | IGN Géoplateforme, refuges.info, Open-Meteo | Places, paths, elevations, lodging and forecasts |
| Counters | Cloudflare KV | Daily visitor and site quotas |

## Request lifecycle

1. The application sends the description, date, duration and level to `POST /api/plan`. The Worker validates the request and checks quotas.
2. In up to ten rounds, the Worker supplies Claude with instructions, tools and prior exchanges. The Worker executes geocoding, lodging, forecast and stage measurement calls.
3. The server streams one JSON line per event. The app displays tool progress, then the finished itinerary. The visitor can cancel.
4. Claude submits a strict JSON itinerary. The server recalculates routes, elevation profiles and forecasts for each day, then returns the result.

The credential and model instructions stay on the server. Visitor input is treated as a trip description, not a way to rewrite the instructions. Distances, elevation, durations, altitude and forecasts shown in the app are calculated by the server.

## Adjustments and deployment

For requests such as “shorter” or “a different hut,” the app sends a summary of the existing trip and the change. The server limits it to five days, six points per stage, a 300-character edit and validated coordinates. Claude keeps the suitable parts and revises the rest.

The same Cloudflare Worker serves static files and handles `/api/*`. The deployment automation initializes quota storage on first run, tests, builds and deploys. Separate automation can withdraw the public address without deleting the deployment. When no model credential is configured, a demonstration route is returned without model charges.
