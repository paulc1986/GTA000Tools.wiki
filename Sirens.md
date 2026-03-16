# Sirens

This page covers the `Non-ELS Sirens` section.

## Siren List
Each siren row can show:
- a status icon
- the siren name
- a live preview swatch

### Status Icons
- `Light` means the siren has valid mesh and bone links
- `Error` means something is missing

Hover the error icon to see what is missing.

### When The Icon Is Hidden
If the siren's flash pattern is effectively `Off`, the status icon is hidden for that row.

This keeps inactive sirens from showing an error or a linked-state icon when they are intentionally off.

### List Preview Toggle
The eye button in the `Non-ELS Sirens` header toggles the live preview swatches on or off in the siren list.

## Siren Actions
Open `Siren Actions` to:
- `Add 20 Sirens`
- `Add 32 Sirens`
- `Add 12 Additional (21-32)`
- `Remove Sirens 21-32`
- `Remove All Sirens`
- `Swap Two Sirens`

## Configure A Flasher
1. Select a siren from the list.
2. Set `siren_type` to `Flasher`.
3. Choose `Pattern`.
4. Choose `Colour`.
5. Enable or disable `Flash Preview`.
6. Set `Direction`.
7. Choose whether `sync_to_bpm` should stay enabled.

If the pattern does not exist in the library, the siren shows `Unsaved Pattern`.

You can then:
- use it as-is
- click `Save to Library`
- edit its custom bits
- use `Repeat to 32`
- use `Generate Opposite`

## Configure A Rotator
1. Select a siren.
2. Set `siren_type` to `Rotator`.
3. Choose the BPM-based speed mode.
4. If needed, choose `CUSTOM` and enter your own percent.
5. Set `Clockwise Rotation` on or off.
6. Choose the colour.
7. Check the preview swatch.

## Direction
The siren `Direction` field supports:
- preset directions such as front, back, driver side, and passenger side
- `Custom` direction values

If the siren already has a linked bone, changing the direction also updates the linked bone direction.

## Other Configurations
Expand `Other Configurations` to edit advanced siren values such as:
- `flash`
- `light`
- `spot_light`
- `cast_shadows`
- `light_group`
- `start_delay`
- `light_speed`
- `light_multiples`
- corona settings
- light intensity settings

## Swap Two Sirens
Use `Swap Two Sirens` when two sirens are correctly placed in the scene, but the siren numbers are assigned to the wrong physical lights.

### Requirements
Both sirens must already have:
- a linked mesh
- a linked bone

### What It Swaps
The swap changes the scene-side assignment by swapping:
- the mesh names
- the bone names
- linked child bone references

The siren configuration rows themselves stay in place.

### Typical Use
1. Open `Siren Actions`.
2. Click `Swap Two Sirens`.
3. Choose the first siren.
4. Choose the second siren.
5. Confirm the swap.

After the swap, the physical sirens in the scene trade siren numbers, while the configuration values in the siren list stay with their original slots.
