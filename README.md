# Park Atlas — Geographic Edition
A standalone, browser-based geographic walking prototype for Magic Kingdom, Florida.

## Open
Open index.html directly on a modern browser with WebGL 2 support. No server, API key, npm install, map tile requests, or account required. The map and 3D engine are embedded.

## GitHub Pages
1. Create or open your own repository.
2. Upload the contents of this ZIP to the repository root.
3. Open Settings → Pages and select Deploy from a branch, main, / (root), then Save.
4. Open the Pages URL after deployment.

## Controls
WASD / arrow keys move; drag to look, Q/E also turn, Shift runs. Mobile: left joystick moves, right looks. Map clicks snap to a nearby mapped public pedestrian or road segment. Fullscreen and daytime controls are in the header. Map can be enlarged, panned, and zoomed.

## Data and limitations
The embedded geographic dataset was extracted from OpenStreetMap API map bbox -81.586,28.414,-81.577,28.423 on 2026-12-27. The separate data file is the same derived feature data bundled in index.html. It uses local east/south meter coordinates with the origin specified in its JSON. Data includes 303 building footprints, 477 path/road ways, 102 pedestrian plazas, 516 green areas, 31 water features, 18 railway ways, 719 mapped trees. OSM data is licensed ODbL, attribution © OpenStreetMap contributors. See DATA-LICENSE.md.

The 3D representation is not a photorealistic or official park model. Ground elevation is flat; generic building exteriors, plants, and street props are original procedural visualizations. Some building heights, road widths, and tree sizes are estimated. No actual ride assets, interiors, attraction artwork, or proprietary map textures are included. Data may contain omissions or errors.

The 3D engine is three.js r170, MIT License (see LICENSE-THREE.txt). This is an independent project and is not affiliated with or endorsed by Disney.

## Next phase
Use public-domain USGS elevation/LiDAR and USDA aerial imagery where suitable and licensed, then improve the original procedural modeling. Extend the same vector pipeline to other parks after validating the Magic Kingdom area.
