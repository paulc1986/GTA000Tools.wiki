# Troubleshooting

## The Add-on Is Installed But I Cannot Find The Panels
Check `Edit > Preferences > Add-ons > GTA 000 Tools > Panel Location`.

The add-on can be shown in:
- `GTA 000`
- `Tool`
- both tabs

## Sollumz Warning Is Showing
Some features need Sollumz.

If you want wheel preview or polygon Light ID workflows:
- install Sollumz
- enable Sollumz
- restart Blender if needed

## Siren Previews Are Not Moving
Check these first:
- `Show All Flash Previews` is enabled
- the `Non-ELS Sirens` section is expanded
- the `Siren Previews` section is expanded
- `Start Preview` has been clicked

## Timeline Preview Is Slow
Try this order:
1. Turn off `Auto Rebuild`
2. Stop shared siren preview
3. Collapse preview-heavy sections
4. Test with heavy vehicle meshes hidden

## Asset Library Is Empty
Make sure you have:
- added one or more library roots
- enabled those roots
- scanned the libraries

You can manage roots in Preferences or in `Updates and Information > Asset Library Path`.

## Light ID Tools Are Disabled
Switch to:
- `Edit Mode`
- face selection mode

## Body Opening Preview Does Not Match What I Rotated Manually
`Set Closed Position` and `Set Open Position` capture the current linked mesh transform by default.

If you want to capture the pose bone instead, select the linked pose bone in `Pose Mode` before capturing.
