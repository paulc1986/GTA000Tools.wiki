# Body Openings

Use the `Body Openings` panel to set up bonnet, boot, hinged doors, and sliding doors.

## What It Covers
- `bonnet`
- `boot`
- `door_dside_f`
- `door_pside_f`
- `door_dside_r`
- `door_pside_r`

## Opening Types
- `Hinged`: use this for normal doors, bonnet, and boot panels that rotate around a pivot.
- `Sliding`: use this for doors or panels that move along one or more axes.

## Setup Workflow
1. Open the `Body Openings` panel.
2. Pick the opening from the list.
3. Set `Type` to `Hinged` or `Sliding`.
4. Enable the rotation axes or slide travel axes that apply to that opening.
5. In `Object/Bone Linking`, assign the mesh.
6. If needed, match the mesh origin to a helper object.
7. Choose a parent skeleton and place the body-opening bone.
8. Move the linked mesh or pose bone to the closed state and click `Capture Closed`.
9. Move it to the open state and click `Capture Open`.
10. Use `Preview Closed` or `Preview Open` to test the captured states.

## Notes
- Placed body-opening bones always point to vehicle front (`Y+`).
- `Rotation Axes` are intended for hinged openings.
- `Slide Travel Axes` are intended for sliding openings.
- The panel shows both captured transforms and the delta between closed and open.

## Manual Editing
You can position the door, boot, bonnet, or sliding panel manually before capture.
The captured closed and open transforms become the reference states used by the preview buttons.
