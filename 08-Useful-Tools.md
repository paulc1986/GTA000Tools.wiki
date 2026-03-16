# Useful Tools

This page covers the `Useful Tools` panel.

Use this panel for scene-side siren helpers that are not part of the main siren configuration or timeline generation controls.

## Working Siren
The panel shows the current `Working Siren`.

The add-on can resolve this from:
- the currently selected siren in the siren list
- the active object in the scene when it is already linked to a siren

This lets the tools act on the correct siren even if the siren list selection is not current.

## Set Siren Scale (Off)
Use `Set Siren Scale (Off)` to bake the siren into its hidden state based on the current configuration scale factor.

### What It Does
- applies the configured hidden-scale state to the working siren
- keeps the siren origin in place
- avoids scaling linked child parts to the wrong visible size

Use this when you want the siren to match the hidden in-game state.

## Set Siren Scale (On)
Use `Set Siren Scale (On)` to bake the siren into its shown state.

### What It Does
- applies the shown state for the working siren
- keeps the siren origin in place
- prepares the siren so it behaves correctly when shown in game

Use this when you want the siren to match the visible in-game state.

## Set Origin To Selected Object
Use `Set Origin to Selected Object` when the siren mesh needs the origin from a separate helper object.

### Typical Use
1. Assign the siren mesh first.
2. Select the helper object with the correct centred origin.
3. Open `Useful Tools`.
4. Click `Set Origin to Selected Object`.

The add-on copies the helper object's origin onto the working siren mesh while keeping the visible siren geometry in place.

## Reset Active Siren
Use `Reset Active Siren` after preview playback or manual testing if the working siren is left rotated, scaled, or offset from its stored rest state.

## Reset All Sirens
Use `Reset All Sirens` to restore every configured siren to its stored default state.

This is useful after timeline preview testing or bulk simulation work.

## Typical Workflow
1. Configure and link a siren.
2. Use `Set Siren Scale (Off)` or `Set Siren Scale (On)` if you need to prepare the siren mesh state.
3. Use `Set Origin to Selected Object` if the siren origin needs correction.
4. Run preview or simulation tools.
5. Use `Reset Active Siren` or `Reset All Sirens` to restore the default transforms.
