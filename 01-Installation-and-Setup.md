# Installation and Setup

## Install The Add-on
1. Open Blender.
2. Go to `Edit > Preferences > Add-ons`.
3. Click `Install from Disk...`.
4. Select `gta000tools.zip`.
5. Enable `GTA 000 Tools`.

## Open The Panels
1. Open the `3D Viewport`.
2. Press `N` if the right sidebar is hidden.
3. Open either the `Tool` tab or the `GTA 000` tab.
4. Expand the panel you want to use.

## First-Time Setup Notes
On first use, the add-on initializes:
- the default flash pattern library
- the default colour library
- default headlight and taillight patterns set to `Off`
- default vehicle values such as `vehicle_name`, `siren_id`, `BPM`, and scale factor

## Working With A Model
If you already have a vehicle model in the scene:
1. Make sure the siren meshes are present.
2. Make sure the vehicle armature is present if you want bone linking.
3. Set the `Parent Skeleton` before placing siren bones.
4. Use `Auto-Detect Sirens/Bones` if your siren meshes and bones are already named `siren1`, `siren2`, and so on.

## Working Without A Model
You can still use the add-on in a blank scene to:
- import `carcols.meta`
- review siren settings
- edit patterns and colours
- inspect headlight and taillight patterns
- prepare a configuration before linking a real model later

## Updates
The add-on can check the GitHub repository for a newer version from inside Blender.

Use the `Updates` panel to:
- check for updates manually
- install the latest addon zip directly from GitHub
- open the project repository

If `Check for Updates on Startup` is enabled, the add-on can notify you when a newer version is available.
