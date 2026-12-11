# RAGE LAB — Finals Week

Intro to AI final project by Reid and Alan. Browser-based proof of concept combining photogrammetry and AI-assisted game development.

## Run
Serve this directory via HTTP (e.g. `python -m http.server 8000`), then open http://localhost:8000. Desktop browser with WebGL and internet access for pinned CDN dependencies required.

## Controls
WASD: move; mouse: look; E: grab/drop; left click: throw; R: reset; Esc: release pointer.

## Scan handoff
Put textured GLB files in `assets/`. Set `assets/models.json` to an array such as `[{"url":"./assets/mug.glb"}]`. Up to five models replace the placeholder cubes in order. Models are normalized to a 45 cm maximum dimension with approximate box colliders; this is not accurate fracture simulation. Missing/failed models fall back to cubes.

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
Initial implementation committed; browser runtime and GitHub Pages deployment not yet verified. Player movement is bounded by walls but does not yet collide with furniture. Destruction uses generic fragments, not mesh fracturing. Do not publish identifiable classroom photos or sensitive information.
