# RAGE LAB — Finals Week

Intro to AI final project by Reid and Alan. Browser-based proof of concept combining photogrammetry and AI-assisted game development.

## Run
Serve this directory via HTTP (e.g. `python -m http.server 8000`), then open http://localhost:8000. Desktop browser with WebGL and internet access for pinned CDN dependencies required.

## Controls
WASD: move; mouse: look; E: grab/drop; left click: throw; R: reset; Esc: release pointer.

## Scan handoff
Put textured GLB files in `assets/`. Set `assets/models.json` to an array such as `[{"url":"./assets/mug.glb"}]`. An empty manifest preserves the original five-cube room. A nonempty manifest defines the entire asset set (maximum 30 entries). Missing/failed GLBs fall back to colored cubes. Each model is normalized to its configured maximum dimension, with approximate box colliders; this is not accurate fracture simulation.

## Scope
1. Basic playable room and destruction (prototype).
2. Integrate at least one real scan, ideally 3–5; collect reconstruction screenshots and photos.
3. Optional recognizable classroom recreation using reusable geometry.
4. Full-room scan is a stretch experiment only.

## Acceptance checks
- Start and exit pointer lock.
- Move and look around.
- Grab a nearby cube and throw it against a wall.
- Verify debris and destruction counter.
- Reset and repeat.
- Load a real GLB and verify fallback for missing assets.

## Status
Missions 001 and 002 were playtested by Reid on GitHub Pages. Mission 003 is committed and awaiting browser regression tests and real GLB validation. Player movement is bounded by walls and approximate furniture footprints. Destruction uses generic fragments, not mesh fracturing. Do not publish identifiable classroom photos or sensitive information.

## Mission 003 asset configuration

Each entry accepts `name`, `url` (optional), `x`, `y`, `z` (center position in meters), `size` (largest dimension in meters), `mass` (kg), `rotation` (yaw in degrees), `color` (hex string), `material` (`wood`, `glass`, `ceramic`, `plastic`), `fixed` (true for permanent scenery), and `breakable` (false for throwable but indestructible props). Fixed props cannot be picked up. Press F to toggle an approximate FPS readout. Audio profiles are synthetic, not recorded material samples.

See `assets/models.example.json` for a test configuration. To test it, copy its contents into `assets/models.json`; restore `[]` to return to the original room. The example does not require GLB files. Real scans can be added with a relative URL such as `./assets/mug.glb`. For larger objects, place their centers sufficiently high above the floor or tabletop. Rotation is yaw only, and player collision for fixed models uses their approximate axis-aligned bounds.
