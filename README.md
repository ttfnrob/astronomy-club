# Watling Astronomy Club

A collection of browser-based astronomy tools for the Friday astronomy club at Watling Academy in Milton Keynes. The club runs from October to February. The homepage is a short welcome and a list of the tools.

**Live hub:** https://club.orbitingfrog.com/ (GitHub Pages origin: https://ttfnrob.github.io/astronomy-club/).

## Infrared photo gallery

The homepage gallery shows thermal-camera snapshots from the club session on 27 November 2026. Optimized WebP images live in `assets/infrared/`; clicking a thumbnail opens it in an accessible dialog. To add later photos, place optimized WebP files in that folder and add a matching `<figure class="infrared-photo">` entry to the `.infrared-grid` in `index.html`. Give each image useful alt text and its button a caption and distinct `aria-label`. Re-encode originals without camera metadata before adding them.

## Club links and books

The page at `links/` collects astronomy websites shared by club members and books brought in to share. It is a static, manually curated list: it does not collect submissions or visitor data. Its preview artwork is original, locally bundled SVG, so the page does not depend on third-party screenshot servers or remote image requests. External links go directly to NASA, Neal.fun, Scale of the Universe, and the book publisher.

## Projects

### Earth, Moon and Sun

The teaching model at `tools/earth-moon-sun/` gives the Sun a fixed position at the centre, moves Earth on an annual circular orbit, and keeps Earth’s axis fixed in inertial space at a 23.44° tilt. The Moon is placed relative to Earth, with its phase and illuminated fraction derived from the Sun–Earth–Moon geometry and a mean 29.53-day cycle. Scrub or play the date slider to explore seasons, sunlight and lunar phases. Distances and sizes are schematic; this is not a precision ephemeris. NASA Earth and Moon textures are bundled locally. The interactive view uses WebGL, with a readable HTML fallback when WebGL is unavailable.

### Exoplanet Drawing Board

Browse confirmed planetary systems as orbital sketches. Search by star or planet, sort and filter the catalogue, open a system in 3D or 2D, and simulate transits by changing the viewing angle. The app includes A4 print layouts for a board sheet and an individual system sheet.

The catalogue is embedded in the page as a dated snapshot, so browsing does not call a live astronomy API. Its source is the [Extrasolar Planets Encyclopaedia (exoplanet.eu)](https://exoplanet.eu/); the current snapshot is dated 10 November 2026. The drawings are illustrative, not to scale: planet sizes are enlarged and orbital distances compressed. Orbit phases are arbitrary and do not show where planets are now. The original standalone edition remains at [orbitingfrog.com/exoplanets](https://orbitingfrog.com/exoplanets).

### ISS Pass Predictor

The static tool at `tools/iss-passes/` predicts visible ISS passes for Milton Keynes or a place the visitor chooses. It uses SGP4 with current TLE data from CelesTrak, with a bundled fallback, and shows pass times, sky tracks, visibility filters, and estimated brightness. A 3D view explores why a pass can be visible after sunset and disappear in Earth’s shadow, with views from the side, from the observer, and around the whole Earth. The map and place search use OpenStreetMap services only when opened; precise device location is requested only after the visitor presses **Use my location**. Settings and the latest TLE stay in browser local storage. See `tools/iss-passes/README.md` for data, privacy, limitations, and attribution.

### Mission Explorer

The general-purpose Mission Explorer at `tools/mission-explorer/` replays seven missions step by step in 3D: BepiColombo, Artemis II, Apollo 11, Apollo 13, Voyager 1, Voyager 2, and Beagle 2. Visitors choose a mission, follow its illustrated timeline and spacecraft path, and open credited mission photographs. The page is a self-contained static HTML app apart from Three.js and optional Google Fonts loaded from their CDNs. It does not send visitor data to an API or store it in the browser. See `tools/mission-explorer/README.md` for provenance, trajectory caveats, image licensing, and local rebuild instructions. The homepage card uses the real interface screenshot at `assets/mission-explorer-preview.png`.

### The Scale of the Universe

Zoom from the Planck length to the edge of the observable universe, with everything drawn to scale around a central focal point. Tap any object for its size and a short note. It uses British spelling and mostly British and European examples, from a 1p coin and a red phone box to Ben Nevis, the Channel Tunnel and the Danube. Inspired by Scale of the Universe by Cary and Michael Huang; the layout, drawings and text are new. Most objects use photos from Wikimedia Commons, cut out and stored locally; sizes are typical or approximate. The page is under `tools/scale-of-the-universe/`; see `tools/scale-of-the-universe/README.md` for image credits and licences.

## Run locally

This is a static site with no build step or server-side code. Open `index.html` directly, or serve the repository root with any static HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/astronomy-club/` if serving the parent directory, or `http://localhost:8000/` if serving this repository itself. The standalone tools are under `tools/earth-moon-sun/`, `tools/exoplanet-drawing-board/`, `tools/iss-passes/`, `tools/mission-explorer/`, and `tools/scale-of-the-universe/`. The club links page is at `links/`.

The homepage is static HTML and CSS. The Earth, Moon and Sun model is a standalone page with vanilla WebGL and no JavaScript libraries; its NASA textures and tool-card screenshots are bundled locally. There are no analytics, accounts, or server-side data collection. The ISS tool bundles satellite.js, three.js, and Leaflet locally; it contacts CelesTrak for orbit data and OpenStreetMap for optional map tiles and place search. The Mission Explorer embeds its trajectory data and photographs and makes no live astronomy data/API requests or user-data collection; it loads Three.js from cdnjs for WebGL and optional fonts from Google Fonts. The Scale of the Universe page bundles its images locally, uses system fonts, and makes no network requests.

### Image credits

- Earth: NASA Blue Marble: Next Generation, January 2004 global base map (equirectangular, downsampled locally to 4096 × 2048 for WebGL compatibility). [NASA Earth Observatory source](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-map/); [image file](https://assets.science.nasa.gov/content/dam/science/esd/eo/images/bmng/bmng-base/january/world.200401.3x5400x2700.jpg).
- Moon: Lunar Reconnaissance Orbiter Wide Angle Camera global colour mosaic (NASA/GSFC/Arizona State University), supplied via NASA Goddard Scientific Visualization Studio's [CGI Moon Kit](https://svs.gsfc.nasa.gov/4720/). The mosaic is adapted from the LROC team's Hapke Normalized WAC Mosaic and is optimized for visualization, not scientific measurement; [2K texture file](https://svs.gsfc.nasa.gov/vis/a000000/a004700/a004720/lroc_color_2k.jpg).
- Mission Explorer photographs: NASA public-domain and ESA CC BY-SA 3.0 IGO material, plus the Beagle 2 replica under CC BY-SA 4.0. Individual authors, source links and licences are listed in `tools/mission-explorer/src/image-credits.json` and displayed in the app.
- The Scale of the Universe: photos from Wikimedia Commons under CC0, public domain, CC BY, CC BY-SA and GFDL licences. Each image is credited in the app and listed in `tools/scale-of-the-universe/README.md`.

The Earth, Moon and Sun model is a teaching visualization, not a precision ephemeris. It uses a circular, Sun-centred Earth orbit, a fixed 23.44° axial tilt, an average 29.53-day lunar cycle, and simplified lunar orbital geometry. The Moon’s phase and Earth’s seasonal sunlight change with the date control; orbital distances and apparent sizes are schematic, not to scale.

## Publishing

GitHub Pages serves the repository root from the `main` branch. The hub is static and has no site-wide build step; Pages publishes its HTML, images, and local tool assets as-is. The ISS predictor’s standalone page is built from `tools/iss-passes/src/` with `python3 tools/iss-passes/tools/build.py`. The `.nojekyll` marker disables Jekyll processing, which this static site does not need.
