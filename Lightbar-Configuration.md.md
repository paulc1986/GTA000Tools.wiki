# Lightbar Configuration

This panel controls the vehicle-wide settings for the add-on.

## Configuration Row
At the top of the panel you can manage Blender-side saved configurations.

### Fields
- `Saved`: choose an existing saved Blender-side configuration
- load button: load the selected saved configuration
- `config_name`: the name used when saving a Blender-side configuration

### Configuration Actions Menu
The menu beside the load button contains:
- `Save Configuration`
- `Reset Current to Default`
- `Delete Saved Configuration`
- `Export Configuration`
- `Import Configuration`
- `Import carcols.meta`

## Main Vehicle Fields
### `vehicle_name`
This becomes the `<name>` value in `carcols.meta`.

### `siren_id`
This becomes the `<id value="..."/>` value in `carcols.meta`.

Use the refresh button beside it to generate a new siren ID automatically.

### `BPM`
This is the master beats-per-minute value used for:
- siren pattern timing
- preview swatches
- rotator speed calculations
- headlight and taillight preview timing

### `Scale Factor`
This is the shared scale factor used for siren simulation and export logic.

You can:
- choose a preset scale factor
- choose `Custom`
- enter your own custom scale factor value

## Headlight And Taillight Flash Patterns
Use these fields to choose separate left and right patterns for:
- headlights
- taillights

The colour previews to the right of each field show the current flash state.

## Head/Tail Flash Preview
Enable this to animate the headlight and taillight preview swatches.

If the swatches stop updating:
1. click `Refresh Pattern Previews`
2. wait for the status message to change from `Preview refresh in progress...` to `Preview refresh complete`

## Advanced Configurations
Expand `Advanced Configurations` to edit the shared carcols light settings such as:
- `use_real_lights`
- `time_multiplier`
- `light_falloff_max`
- `light_falloff_exp`
- `light_inner_angle`
- `light_outer_angle`
- `light_offset`
- `texture_name`
- headlight and taillight multiples

Use these when you need to adjust the exported non-ELS light behaviour globally for the vehicle.
