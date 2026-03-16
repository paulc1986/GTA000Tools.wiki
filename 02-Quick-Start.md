# Quick Start

## New Setup From Scratch
1. Open `Lightbar Configuration`.
2. Set:
   - `vehicle_name`
   - `siren_id`
   - `BPM`
   - `Scale Factor`
3. Open `Flash Patterns Library` and confirm the patterns you need exist.
4. Open `Colours` and confirm the colours you need exist.
5. Open `Siren Actions` and add the required siren count.
6. Configure each siren.
7. Link each siren to its mesh and bone.
8. Use `Useful Tools` to set hidden or shown scale states, copy an origin from a helper object if needed, and reset transforms after testing.
9. Test the setup with the preview and simulation tools.
10. Export `carcols.meta`.

## Existing Setup From carcols.meta
1. Open `Configuration Actions` in `Lightbar Configuration`.
2. Click `Import carcols.meta`.
3. Check the imported values.
4. Use `Refresh Pattern Previews` if the swatches need to restart.
5. Save any `Unsaved Pattern` entries you want to keep.
6. If you have a model, link or auto-detect the siren meshes and bones.
7. Use `Useful Tools` if you need to copy origins, set hidden or shown siren scale, or restore default transforms.
8. Export `carcols.meta` when finished.

## Existing Blender-Side Configuration
If you already saved a Blender-side configuration before:
1. Use the `Saved` dropdown.
2. Click the load button beside it.
3. Continue editing.

If you want to keep the current setup as a reusable Blender-side profile:
1. Set `config_name`.
2. Open `Configuration Actions`.
3. Click `Save Configuration`.
