# Offline use

[Français](Hors-reseau) · **English**

Plan online, then consult the saved trip without a connection. The installed app shell is cached by the service worker; up to 30 saved trips stay on the device. Their elevation profiles, recorded weather and advice remain available. Map tiles along the route are cached for 90 days.

Saving a trip calculates the tiles in a corridor around the route between zoom levels 11 and 16. Caching is capped at 300 tiles per trip to limit load on the volunteer OpenTopoMap service. Finer zoom levels stop before the cap. Downloads start after the itinerary appears, four tiles at a time; already-cached tiles are not fetched again. The app shows download progress and confirms availability.

GPX export provides a track with elevations and landmark waypoints for each day, either separately or for the whole trip. The printable route book includes stages, profiles, weather, equipment and warnings. It leaves out the online map; use GPX or an IGN paper map for navigation.
