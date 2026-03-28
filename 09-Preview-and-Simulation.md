# Preview and Simulation

## UI Flash Previews
The UI has two preview systems:
- head and tail swatches in `Lightbar Setup`
- the shared `Siren Previews` panel in the siren section

Tips:
- `Show All Flash Previews` controls whether swatches are shown
- the shared siren preview only runs while expanded
- `Start Preview` and `Stop Preview` control the shared siren preview

## Simulation Panel
`General > Simulation` is for scene and timeline preview.

Main controls:
- active siren selector
- `Simulate Siren Off`
- `Simulate Siren On`
- `Simulate All Sirens Off`
- `Simulate All Sirens On`
- `Auto Rebuild`
- `Clear Timeline`
- `Preview Active`
- `Preview All`

## Performance Notes
Timeline preview is heavier than UI swatches.

If the scene feels slow:
- collapse preview-heavy panels
- turn off `Auto Rebuild`
- stop the shared siren preview when you do not need it
- hide heavy meshes if you are testing only the lightbar

## Important Behaviour
Siren filters only affect the siren configuration panel and the shared siren preview. They do not limit `Preview All` in the viewport.
