# Park Atlas — Magic Kingdom LiDAR Edition

## Update your GitHub Pages site
Replace the existing index.html at your repository root with the index.html in this ZIP. The HTML is self-contained. It embeds the map, terrain, survey heights, roof meshes, aerial image and Three.js; no additional dependencies, map service, or API key is necessary. The data/ file is an optional standalone copy of the embedded geographic dataset for future development.

## Features
- Walk at measured bare-earth ground elevations. Current OSM geometry controls building footprints, footpaths, water, gardens and geographic labels.
- Map | Aerial | LiDAR Heights: switch between current OSM vector geometry, May 2025 aerial imagery, and survey-support overlay. In survey mode, click on a building to inspect height/source and choose Walk Nearby.
- 3D button: overhead survey view. Drag to orbit, scroll or use +/- to zoom. Click again to return to walking.
- Desktop: WASD/arrow keys to walk, drag to look, Shift to run. Mobile: separate move/look joysticks.
- Day/golden hour/night, full-screen and map expansion.

## Data snapshot
- OpenStreetMap contributors, current downloaded map on 27 Dec 2026, ODbL. 332 building footprints, 584 path/road ways, 107 pedestrian plazas, 680 green areas, 32 water features, 18 railway ways, 1,048 mapped tree points.
- USGS 3DEP bare-earth DEM, retrieved 27 Dec 2026 from the 3DEP elevation ImageServer, nominal ~1 m input raster sampled into a 2.5 m grid. Ground elevations 22.08–47.58 m across the dataset, relative scene origin 22 m. Survey model covers expanded Magic Kingdom area, including Space Mountain and TRON footprints. At any outer raster edge the closest raster cell is used.
- USGS QL1 project FL_Peninsular_FDEM_Orange_2018: 4 Dec 2018 to 12 Apr 2019. 177 Entwine Point Tiles at depths 0–9, 6,681,733 filtered/cropped returns.
- 294 building footprints have survey-supported approximate height; 156 have coarse (4 m interior sampling) triangulated roof surfaces. 38 use an OSM height or generic estimate instead, including 14 survey/OSM conflicts. Height is generally upper quartile of elevated returns inside footprint, not guaranteed peak height. 954 mapped trees have estimated heights; 463 further canopy proxies were inferred from LiDAR peaks and aerial vegetation color. These are approximate canopy positions, not exact trunks.
- USDA NAIP aerial center tile m_2808136_sw_17_030_20250517 (17 May 2025), georeferenced export, aligned to the map extent and resampled to a 1900 × 1800 JPG. Photo predates new development in some areas; vector map is newer.
- Three.js r170 MIT license.

## Limitations
This is a geographic visualization, not an official park model. The earlier survey and aerial photo may not reflect new rides, construction, vegetation changes or updated roads. Heights are estimates inferred from classified and unclassified laser returns; roof meshes are coarse and may contain mismatches. Building facades, some heights, landscaping and furniture are original generic procedural representations. Bridges and collisions are approximate. No protected proprietary game models or textures from third-party park sites are included. Magic Kingdom is the initial park; additional parks require their own OSM, DEM, LiDAR and aerial extracts.

See DATA-SOURCES.md for provenance and attribution.
