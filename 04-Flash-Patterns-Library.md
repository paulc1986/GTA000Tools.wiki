# Flash Patterns Library

This panel manages the reusable flash pattern library.

## What A Pattern Contains
Each pattern stores:
- `name`
- `bits`: the 32-bit on/off sequence
- `Sequencer`: the numeric value used by the game

The `bits` and `Sequencer` fields stay linked:
- changing `bits` updates `Sequencer`
- changing `Sequencer` updates `bits`

## Add A Pattern
1. Click `+`.
2. Select the new entry in the list.
3. Set the pattern name.
4. Enter the bit string or the sequencer value.
5. If needed, use `Repeat to 32`.

## Duplicate A Pattern
1. Select an existing pattern.
2. Click the duplicate button.
3. Rename the copy if needed.

## Remove A Pattern
1. Select the pattern.
2. Click `-`.

## Repeat A Short Pattern To 32 Bits
If you only know part of the pattern:
1. Enter the shorter bit string.
2. Click `Repeat to 32`.
3. The add-on repeats the sequence until it reaches 32 bits.

## Generate The Opposite Pattern
Use `Opposite Pattern` to invert the bit sequence.

Example:
- `0101` becomes `1010`

## Duplicate Name Warnings
If two patterns share the same name, the list shows a warning or info state.

When a duplicate is selected, you can:
- `Keep Both`
- `Keep Selected Only`
- `Warn Again`

Use this if you intentionally want two patterns with the same display name.

## Pattern Library File
The panel includes a `Pattern Library File` path.

Use it to:
- `Export Library` to JSON
- `Import Library` from JSON

This is separate from `carcols.meta` export.

## Unsaved Pattern From Imported carcols
If an imported siren pattern does not already exist in the library:
- the siren will show `Unsaved Pattern`
- the pattern remains usable on that siren
- you can click `Save to Library` from the siren settings to store it permanently
