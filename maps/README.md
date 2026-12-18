# FightZone Battle Mode Maps (`.glb`)

All Battle Mode maps are standard **glTF 2.0 Binary (`.glb`)** files paired with a human-editable `.json` metadata file so anyone can **re-use, modify, or replace** maps without touching game code.

## Quick Ways to Modify or Add a Map

### 1. Edit an Existing Map in Blender
1. Open Blender and go to **File → Import → glTF 2.0 (`.glb/.gltf`)**.
2. Pick any map from `public/maps/` (e.g. `depot.glb`, `carpark.glb`, `warehouse.glb`, `museum.glb`, `vault.glb`).
3. Move/add walls, ramps, pillars, or materials.
4. Optional: move or duplicate Empty objects named:
   - `SPAWN_*` (player spawn points; the Empty's Y rotation sets spawn facing)
   - `PICKUP_WEAPON_*` (weapon crate spots)
   - `PICKUP_ARMOR_*` (body armor spawns)
   - `PICKUP_AMMO_*` (ammo crate spawns)
5. Export via **File → Export → glTF 2.0 (`.glb`)** and overwrite the file (or drop it directly into the Battle Mode lobby's **Custom `.glb` Map** picker to test immediately without rebuilding!).

### 2. Import a Level from GoldEditor
[GoldEditor](https://github.com/carnivoroussociety/GoldEditor) exports level geometry as `.obj`:
1. Export room geometry from GoldEditor as `.obj`.
2. In Blender: **File → Import → Wavefront (`.obj`)**, scale so 1 unit ≈ 1 meter (eye height is `1.6m`), clean up materials, and optionally place `SPAWN_*` / `PICKUP_*` Empties.
3. Export as **glTF 2.0 Binary (`.glb`)**.
4. Either:
   - **Instant test**: Open FightZone → **Multiplayer / Battle Mode** → click **Load Custom `.glb` Map** (or drag-and-drop your `.glb` onto the map card), OR
   - **Permanent map**: Save `<my-map>.glb` + `<my-map>.json` into `public/maps/` and add an entry to `public/maps/manifest.json`.

### 3. Regenerate Built-in Maps
```bash
node tools/generate-battle-maps.mjs
```

## Metadata Format (`<id>.json`)
```json
{
  "id": "depot",
  "name": "FACILITY",
  "subtitle": "Maintenance sheds under the city",
  "glb": "/maps/depot.glb",
  "scale": 1,
  "offset": [0, 0, 0],
  "lighting": { "sky": "#182228", "fog": "#1b262e", "fogNear": 18, "fogFar": 62, "ambient": "#8aa4b5", "sun": "#dceeff" },
  "spawns": [{ "position": [-14, 0, -15], "yaw": 0.6 }],
  "pickups": [{ "kind": "armor", "position": [0, 2.6, 15.5] }]
}
```
If a custom `.glb` is loaded without a `.json` file, the loader automatically extracts `SPAWN_*` and `PICKUP_*` nodes from the `.glb`, or generates balanced spawn/pickup points from the map's bounding box.
