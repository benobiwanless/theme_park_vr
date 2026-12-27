# Walkable Disney — Main Street Edition (V3)

An unofficial geographic walking prototype for Magic Kingdom, using the existing OpenStreetMap footprints and public paths, USGS survey-derived terrain and building heights, and USDA 2025 aerial photography. The initial view starts on Main Street with the camera facing north. Main Street has a new original architectural treatment; the remainder of the park retains the previous coarse LiDAR-based representation.

## Run locally
Open index.html in Chrome, Edge, Firefox or Safari with WebGL2 enabled. The data, photos, renderer and application are embedded, so no map service, API key or network fetch is required. Hardware acceleration is recommended.

## Deploy to GitHub Pages
1. Back up your current site or commit the existing files first.
2. Extract this ZIP.
3. Upload index.html to the same folder that GitHub Pages is publishing (usually the repository root or /docs). Replace the old index.html.
4. Commit the change. Refresh the published page once deployment finishes.
5. If the older version still appears, hard-refresh or use a private browser tab.

## Navigation
- Opens straight into walking view; WASD or arrow keys to move, drag to turn, Shift to run.
- Mobile controls use the paired on-screen joysticks.
- Default aerial panel is centered on Main Street. Select Map for vector map or LiDAR heights for survey coverage.
- Map expands to the whole available view. Pan, zoom, fit or follow the walking marker.
- Click a map location to jump to a nearby mapped walking path, or select a named area.
- 3D opens the orbit mode. Daytime cycles lighting. View toggles the map sidebar.
- If WebGL is unavailable, the embedded geographic map remains accessible through Map.

## Important limitations
This is a geographic preview, not a digital twin. Main Street facades, street furniture, pavement, tree appearance and architecture are approximations created for this project, not exact reproductions. Building elevations are survey estimates from 2018–2019; aerial imagery is 2025 and mapped data was previously collected 27 December 2026. Roof meshes remain coarse. No third-party architectural drawings or copyrighted game assets are embedded. No direct GitHub deployment has been performed.
See DATA-SOURCES.md for attribution and data sources.
