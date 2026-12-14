# Costs and privacy

[Français](Couts-et-confidentialite) · **English**

| Control | Launch setting |
|---|---|
| Visitor quota | Three itineraries per day; edits count as requests |
| Site quota | 15 itineraries per day, reset at midnight in Paris |
| Spending cap | The monthly API workspace spending limit is the hard cap |
| Request size | Up to ten tool rounds, 8,000 tokens per response, 600 input characters and five days |
| Quota exhausted or no model credential | A retry-later message and sample itinerary without a model call |

There is no account, cookie or audience tracking. The description, date, duration and level are sent to the server and then to Anthropic. A date-scoped hash of the IP address counts daily requests and is deleted within 48 hours. Saved trips remain in the browser. IGN and Open-Meteo receive only coordinates and dates. The browser requests tiles directly from OpenTopoMap, which can see the visitor’s IP address. See the app’s legal and privacy page for details.

The API credential stays server-side. The server validates and bounds requests before calling the model. Instructions embedded in a trip description are not treated as commands. Unrelated requests produce a fixed server message rather than open-ended model text. The application receives only the validated itinerary structure.
