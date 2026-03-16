# Import and Export

This page covers the file operations used by the add-on.

## Three Different File Types
The add-on works with three different kinds of files:

### 1. Blender-Side Saved Configurations
These are the add-on's own saved profiles.

Use them when you want to save and reload work inside Blender.

Actions:
- `Save Configuration`
- `Load` from the `Saved` dropdown
- `Reset Current to Default`
- `Delete Saved Configuration`

### 2. Configuration JSON Files
These are portable Blender-side exports of the current add-on configuration.

Actions:
- `Export Configuration`
- `Import Configuration`

Use these when you want to move Blender-side configurations between files or machines.

### 3. GTA V `carcols.meta`
This is the game-facing file.

Actions:
- `Import carcols.meta`
- `Export carcols.meta`

Use this when you want to move data between Blender and the game configuration.

## Import carcols.meta
Use `Import carcols.meta` from `Configuration Actions`.

### What It Imports
- `vehicle_name`
- `siren_id`
- `BPM`
- shared scale factor
- headlight and taillight patterns
- siren flashers and rotators
- colours
- advanced siren values

### What Happens With Unknown Patterns
If a siren pattern from the imported file does not already exist in the library:
- it appears as `Unsaved Pattern`
- you can still use it immediately
- you can save it to the library later

### Importing Into A Blank Scene
This is supported.

You do not need a model in the scene just to import and edit the configuration data.

## Export carcols.meta
Use the `Export` section at the bottom of `Lightbar Configuration`.

### Export Path
The default export path is the user's `Downloads` folder.

You can change it before exporting.

### What The Export Includes
- vehicle-wide settings
- headlight and taillight patterns
- active siren settings
- inactive siren default entries where needed
- siren comments such as `<!-- siren1 -->` and inactive siren comments where applicable

## Pattern Library Import And Export
The flash pattern library can also be imported or exported as JSON from the `Flash Patterns Library` panel.

This is separate from both Blender-side configuration JSON and `carcols.meta`.
