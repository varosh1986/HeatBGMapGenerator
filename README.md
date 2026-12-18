# HeatBGMapGenerator

HeatBGMapGenerator is a web-based tool for generating, editing, and exporting racing track maps, designed for use with the game "Heat: Pedal to the Metal".

**Use it online:** https://varosh1986.github.io/HeatBGMapGenerator/

## Features

- **SVG Track Import**: Load an SVG whose first path is the track's centerline.
- **Interactive Editing**: Pan, zoom, move segment lines, mark curves with speed limits, and add kerbs or white lines.
- **Visual Customization**: Adjust segment numbers, speed limits, track width, colors, and more.
- **Export Options**: Export the whole track as SVG, or as PNG at a chosen width, regardless of the current zoom.
- **Session Management**: Your work is kept in the browser and restored on your next visit.
- **Track Data Management**: Save and load track data in JSON format for further editing or sharing.

## Project Structure

- `index.html` — Main web interface for the track generator.
- `src/track-generator.js` — Core JavaScript logic for track editing and generation.
- `assets/` — Sign images used in the track and exports.
- `assets/tracks/` — Example SVG centerlines to try.

## Running Locally

The app is plain static files, but it has to be served over HTTP (opening `index.html` directly from disk
prevents the sign images from being embedded in exports):

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

The site is served by GitHub Pages from the `main` branch root; pushing to `main` updates it.

---

Feel free to contribute or suggest improvements!


## Additional Heat map elements

The map editor includes optional Heat-style annotations:
- **Start / Finish:** click the track to place a transverse start/finish line and a 12-car, two-column starting grid. Choose whether pole position (1) is on the inside or outside in the Track panel.
- **Weather:** click to add a rectangular weather-token placement area.
- **Chicane:** click to add a stylized chicane symbol.
- **Legend:** click a segment line before a corner to toggle its orange legend-mode marker.
- Curve speed-limit markers use the blue variant of the speed-limit sign.

These annotations are included in SVG/PNG exports, JSON track files, and browser session persistence.


## Recent editing tools

- **Chicane mode:** click a curve's segment divider to toggle its blue speed marker; click an individual kerb hit area to toggle only that kerb side to blue/white. Click a weather station to toggle it between white and blue.
- **Weather stations:** new stations are white by default and use the Heat-style board layout (large left compartment, three stacked right compartments) with a dark offset backing. They can be placed on straights or corners.
- **Eraser mode:** click a placed weather station or the start/finish annotation to remove it.
- **Start/finish:** placement snaps to the nearest actual segment divider; the 12 grid boxes are drawn behind that divider on the track.


### Target field count and fixed field geometry

When `Target fields` is greater than 0, the generator scales and simplifies the centerline to approach the requested number of spaces. The configured `Space length` and `Track width` are intentionally not scaled: the longitudinal spacing and road width of the generated fields remain at their configured values so the vehicle footprint is not made smaller. Very aggressive reductions can make bends tighter; inspect the generated track for overlapping borders or unusually tight corners before using it.


### Automatic curve smoothing for overlapping track borders

When a target field count is used, the generator now checks the generated left and
right track borders for self-intersections and crossings between the two sides.
If fixed-width borders overlap, it applies progressively stronger, conservative
centerline smoothing and checks again. Track width, field dimensions, and car
footprints are not scaled. If the borders still overlap after the safety limit,
generation stops with an explanatory error instead of silently creating invalid
track geometry. In that case, use a higher target field count (less compression).
