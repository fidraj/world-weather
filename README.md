# Rainwatch

A personal rain-radar dashboard: pin the places where your family and friends live and see, at a glance, who's getting rained on right now.

## Run it

Open `index.html` in any browser — that's it. No build step, no server, no API keys. Data comes from free public APIs, so you just need an internet connection.

## What it does

- **Live radar map** — [RainViewer](https://www.rainviewer.com/) radar tiles over a dark world map, with a timeline scrubber for the past ~2 hours (plus a short nowcast when available). **LIVE** mode always follows the newest frame.
- **Split view** — the MAP / SPLIT toggle in the header switches to a grid of mini radar maps, one per person, all synchronized to the same timeline. Each panel can be zoomed independently (remembered), recentered by clicking its name chip, or expanded back to the full map with ⤢.
- **Place images** — each pin and card avatar shows a photo of the place from Wikipedia (the city's article image, or the nearest landmark's), with the person's color as a ring; falls back to a colored initial when no photo exists.
- **Person cards** — search for a town, name the card after the person, and it shows their current conditions from [Open-Meteo](https://open-meteo.com/): rain status, rate in mm/h, temperature, when rain is expected to start or clear, and a 4-hour precipitation strip in 15-minute steps.
- **Always fresh** — radar re-syncs every 60 s, weather every 5 min, and both refresh immediately whenever the tab regains focus. The header shows the radar timestamp and the sync countdown.
- **Persistent** — your places are saved in the browser's localStorage (per browser/device).

## Notes

- Radar frames are published by RainViewer roughly every 10 minutes; the 60 s sync just makes sure you get each new frame as soon as it exists.
- Rain status thresholds: drizzle < 1 mm/h ≤ raining < 4 mm/h ≤ heavy; thunderstorm and snow are detected from the WMO weather code.
