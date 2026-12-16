# weather-globe
this is an all weather app for the lilygo t-embed cc1101
What it is

A weather and world-clock app written in plain ES5 JavaScript for the LilyGO T-Embed running Bruce firmware. It draws on the 320×170 screen and is controlled by the rotary encoder: rotate, press and Esc. It combines a rendered Earth globe, a world city weather list, a regional radar map, a details dashboard and a 7-day forecast.

Controls
Input	Action
Rotate	Change page, scroll the city list, or step through the simulation
Press	Context action (reload, select city, open radar menu, next view)
Esc	Options menu, or back out of a sub-screen
The pages

Pages cycle in this order: Globe → City list → Radar → Details → back to Globe. The 7-day forecast is reached from the Details page.

Globe
A shaded land/ocean globe with a day/night terminator and the Sun's position, computed from the date and time.
Two views: Sphere (centred on your location) or Polar map (north-pole view, ice ring for Antarctica).
Coast and border outlines, city markers with temperatures, and a side panel with the clock, your temperature and conditions, the hi/lo and the selected "Area".
City list ("World Weather")
20 built-in cities plus HERE (your location) and a Search slot.
Each row shows temperature, conditions and the city's local time, with DST rules for the US, EU, Australia and Egypt.
Pressing a city makes it the Area and jumps to its details.
Regional radar
A real map (land, coastlines, borders) centred on the selected Area.
Layers: Rain, Snow, Wind (with arrows), Heat and Cloud.
Five zoom levels: Region (~60° wide), State/Province, Local, City (~50 km) and Block (~10 km).
A 12-hour simulation animates the forecast, with adjustable speed (0.5–4 h/sec) and redraw smoothness. It only repaints cells that changed, to stay fast on the small display.
The radar menu can set the Area from your WiFi IP location or from a city/town search (any country).
Details dashboard
Tiles for wind (with a compass), dew point, pressure (with a gauge and trend) and visibility.
A second view shows the sunrise/sunset arc, with the Sun's current position and total daylight.
7-day forecast: daily conditions, hi/lo, precipitation chance and max wind.
Options menu (Esc)
View: globe type, area, theme (Earth, Neon, Mono, Light), auto light/dark by time of day, brightness, refresh rate, outlines, detail level.
Weather: refresh interval (5–60 min), °C/°F, 12/24 h clock.
Location: find by WiFi IP, type lat/lon, or search any city.
Network: WiFi connect, auto updates, "update now".
Settings: save to /WeatherGlobe.cfg (SD or LittleFS), auto-save on exit, exit.
How it gets data
Weather and radar: Open-Meteo (batched requests for all cities, a grid of points for radar), with wttr.in as a fallback.
Search: Open-Meteo geocoding.
Location: ip-api.com, ipwho.is or ipapi.co.
Time sync: Cloudflare, Akamai, timeapi.io, worldtimeapi or NIST, whichever answers first.
It needs WiFi, but the globe, sun and clock still work offline from internal astronomy math.
Notable engineering
The land is a compact bitmap in hex strings, with outlines stored as delta-encoded polylines.
The globe only redraws when something changes, which fixed the v2/v3 flicker and endless-refresh bug.
Radar memory is released when you leave that page, and gc() is called regularly.
Network jobs run one at a time in the background (time sync, then location, then weather) with failure back-off.
The WiFi password prompt is left blank so Bruce's saved credentials can be used.
