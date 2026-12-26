# Map_Making

**Walk & Map** is a beginner-friendly tool for mapping a physical space (a house plot, garden or room) without GPS or measuring instruments. You measure with your body (steps, arm spans, fists at arm's length), a knotted rope and a stick, and the app turns those measurements into an accurate map.

It is a single HTML file that runs fully offline in any modern browser (Chrome or Firefox recommended, on phone or computer).

## How to use

1. Download `walk-and-map.html` and open it in a browser. No install or internet needed.
2. A short welcome explains the idea, then the app opens on the map. The tabs at the bottom are:
   - **Map**: the map itself. Add points, join them into shapes (with areas in m², cents and sq ft) and run accuracy checks. Lists and saving are in the drawer under the map.
   - **Massing**: a simple 3D view of your plot. Give existing buildings floors, add proposed blocks (size, turn, floors, drag to place), play the sun through any month to see shadows for your latitude, and read footprint, floor area, coverage, FAR and distance to the boundary.
   - The Massing tab also holds a **massing brief**: 22 questions in 8 groups (needs, site and rules, sun/rain/wind, open space, neighbours, arrival, cost, how to judge options), saved with each map and included in the spreadsheet export.
   - **Guide**: the core idea, cards for making each tool from rope, sticks, stones and paper, and calculators for far distances, tree height and conversions.
   - **Me**: measure your own step, fist and phone holding height once, plus advanced settings.
   - **Drive**: a separate g-force and speed recorder for car journeys.

## Features

- Four ways to place points: two distances, walking from a known point, along a line then sideways, and two angle sightings.
- Slope correction for hilly ground, with optional phone slope measurement (lay the phone on a stick along the slope, or sight a helper's eyes).
- Optional phone compass for "Walk from a known point": direction from north, or the angle between a known point and the new one.
- Optional phone tilt distance: aim the camera at where an object meets the ground and the tilt gives the distance (best at 2–6 m; calibrate once against a known distance).
- Drive g-force: with the phone fixed in a car mount, a dial shows braking, acceleration and cornering forces next to GPS speed. Tap Record to save force, speed and location on the device. Each recording opens as a route coloured by force or speed, on a map you can zoom, with GPS gaps shown as dashed lines and both charts lined up, and exports as a spreadsheet (CSV). Street maps from OpenStreetMap load only if you ask for them. Needs the web link, not a downloaded file, on most phones.
- Tap points on the map to choose them in forms, and an optional one-question-at-a-time mode for beginners.
- Notes and observation dates on each point.
- Accuracy checks graded by percentage error.
- Export as a picture (PNG), print, spreadsheet (CSV) of every measurement, or a JSON backup.
- Data, including drive locations, is stored only in the browser on your device. Make backup files regularly.
