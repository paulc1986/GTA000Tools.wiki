# Preview and Simulation

This page covers the visual preview tools in the add-on.

## Swatch Previews
The add-on can show live preview swatches for:
- headlight patterns
- taillight patterns
- sirens in the list
- the active siren

## Refresh Pattern Previews
Use `Refresh Pattern Previews` when:
- imported swatches appear stuck
- you changed patterns and want the preview clock restarted
- the preview colours do not look current

### What To Expect
When you trigger a refresh:
1. the add-on shows `Preview refresh in progress...`
2. the swatches restart
3. the status changes to `Preview refresh complete`

If the refresh takes a little time, the status message stays visible while it is happening.

## Siren Flash Preview
Each siren has a `Flash Preview` checkbox.

When enabled:
- the siren preview swatch animates
- the current pattern or rotator behaviour is shown

When disabled:
- the swatch shows the solid colour state instead of the animated flash behaviour

## Head/Tail Flash Preview
Use the `Head/Tail Flash Preview` checkbox in `Lightbar Configuration` to enable or disable the headlight and taillight preview swatches.

## Simulate Siren On And Off
In `Simulation Preview` you can:
- `Simulate Siren Off`
- `Simulate Siren On`
- `Simulate All Sirens Off`
- `Simulate All Sirens On`

These commands use the current scale factor and siren settings to preview the shown and hidden states in the scene.

## Timeline Preview
Use:
- `Generate Individual Siren Preview`
- `Generate All Sirens Preview`
- `Clear Timeline`
- `Auto Rebuild Timeline`

### Generate Individual Siren Preview
This creates timeline keyframes for the active siren only.

### Generate All Sirens Preview
This creates timeline keyframes for all sirens.

### Clear Timeline
This removes the generated siren preview keyframes.

### Auto Rebuild Timeline
Enable `Auto Rebuild Timeline` if you want the add-on to clear and regenerate preview keyframes automatically when preview-affecting values change.

This is useful when you are tuning:
- siren flash patterns
- siren colours
- siren direction
- headlight patterns
- taillight patterns

If you prefer to rebuild previews manually, leave this option off and use the timeline buttons when needed.

## Scale Factor Display
The `Simulation Preview` panel shows the scale factor being used from the current configuration.

This is useful for checking whether the hidden/shown simulation is using the value you expect before you export.

## Useful Tools
See also [[08-Useful-Tools|Useful Tools]].

Use the separate `Useful Tools` panel for transform helpers that support preview work but are not part of the timeline controls.

Available actions:
- `Set Siren Scale (Off)`
- `Set Siren Scale (On)`
- `Set Origin to Selected Object`
- `Reset Active Siren`
- `Reset All Sirens`

`Set Siren Scale (Off)` and `Set Siren Scale (On)` apply the configured hidden or shown state to the working siren. If the siren list selection is not current, the add-on can resolve the siren from the active object.

Use the reset actions after simulation or timeline testing if a siren stops in a rotated or scaled state and you want to restore the saved default transforms.
