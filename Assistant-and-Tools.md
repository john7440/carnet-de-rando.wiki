# Assistant and tools

[Français](Assistant-et-outils) · **English**

Claude does not supply current trail, lodging or weather facts from memory. It chooses the area, huts and waypoints using server-executed tools and writes advice.

| Tool | Source | Result |
|---|---|---|
| `geocode` | IGN Géoplateforme | Named places and their types |
| `find_refuges` | Local refuges.info copy (1,746 Alpine lodgings) | Nearby lodging filtered by type, with distance, altitude and capacity |
| `get_weather` | Open-Meteo | Daily forecast up to 16 days; an advisory beyond that |
| `route_stats` | IGN pedestrian routing and elevations | Trail distance, climb, descent, duration, elevation range and routing status |
| `submit_itinerary` | Strict JSON schema | Final validated itinerary |
| `reject_request` | Server-defined response | Rejects unrelated requests or trips outside the French Alps |

## Planning rules

Beginner, intermediate and experienced limits are about 700 m/5 h, 1,100 m/6 h and 1,500 m/8 h of ascent and walking time per day, respectively. A stage exceeding its limit by over 10% is shortened before return. The app avoids glacier travel, climbing and sections requiring rope or crampons. Staffed huts are preferred; valley lodges are allowed and unstaffed cabins are suggested only for explicit self-sufficiency, with a warning and equipment list. A lakeside stay is checked against a geocoded lake within 1 km. From November through April, the whole itinerary is kept below roughly 2,000 m, with an off-season warning first and a reminder to check the avalanche bulletin.

Unrelated prompts and trips outside the French Alps are rejected, normally in one round, with fixed server text. A vague or nearby request (such as snowshoeing, bivouac or an overly technical summit) receives the closest suitable hike.

## Execution

The loop allows up to ten rounds, usually four to eight. Stages for the same trip are measured in parallel within a round. A free-text answer gets one reminder to submit structured output. If the trip has the wrong number of days, lacks overnight lodging, or adds a night after the final day, the model gets one correction pass. Stray tool markup is removed.

Claude Haiku runs at medium reasoning effort with up to 8,000 tokens per response. Caching typically serves two thirds to 85% of input tokens; a typical generation writes about 10,000 tokens to cache, reads 30,000–50,000 cached tokens and generates around 5,000. The final trail, elevations, metrics and high-point forecast are recalculated as described in [Routes and measurements](Routes-and-Measurements).

[[images/ajuster.webp|alt=Adjust itinerary options for distance, elevation, lodging and number of days]]
