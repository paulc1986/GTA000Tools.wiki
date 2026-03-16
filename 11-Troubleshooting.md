# Troubleshooting

## Preview Swatches Look Stuck
Use `Refresh Pattern Previews`.

Wait for the status message:
- `Preview refresh in progress...`
- then `Preview refresh complete`

If the preview still does not restart:
1. check that the pattern is not `Off`
2. check that `Flash Preview` or `Head/Tail Flash Preview` is enabled
3. try importing the file again if you are testing an imported setup

## The Siren Row Has No Status Icon
If a siren is set to an `Off` flash pattern, the siren list hides the status icon for that row.

This is normal.

If the siren is not off and you still see an error icon, hover the icon to see what is missing.

## Place Bone At Selected Origin Does Nothing
Check these requirements:
- a siren is selected in the list
- `Parent Skeleton` is set
- the siren mesh has already been assigned
- you selected a valid non-armature object to use as the origin point

If there are multiple armatures in the scene and no parent skeleton is set, the add-on will ask you to choose one.

## Auto-Detect Does Not Find My Sirens
For best results, make sure the scene already uses names like:
- `siren1`
- `siren2`
- `siren3`

for both meshes and bones.

## Swap Two Sirens Is Not Available Or Fails
Both sirens must already have:
- a linked mesh
- a linked bone

If either one is incomplete, the swap operator cancels.

## Imported Pattern Shows As Unsaved Pattern
This means the imported pattern exists in the file, but is not yet stored in your pattern library.

You can:
- leave it as-is
- click `Save to Library`

## Exported carcols.meta Looks Wrong
Check these items before exporting:
- `vehicle_name`
- `siren_id`
- `BPM`
- headlight and taillight patterns
- siren pattern or rotator settings
- siren colours
- siren linking and active siren count

## Extras Do Not Appear In Car Functions
The `Extras` box only shows extras that the add-on detects in the current scene.

If nothing appears:
- confirm the extra objects are present
- confirm they follow the naming or detection rules already used by the add-on
- reopen the panel after the objects are in the scene if needed

## Update Check Or Install Fails
If the `Updates` panel reports a failed check or install:
- confirm Blender can access the internet
- confirm the GitHub repository is reachable
- try `Check for Updates` again
- restart Blender after a successful install so the new files load

If an install succeeds but the old version still appears, restart Blender. The updated files are installed first, and the new version loads on restart.
