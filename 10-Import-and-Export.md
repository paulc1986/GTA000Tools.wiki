# Import and Export

## Import carcols.meta
Importing a `carcols.meta` file can populate:
- vehicle name
- siren ID
- BPM
- scale factor
- headlight and taillight patterns
- siren patterns, colours, and related settings

After import, review the siren links in Blender because import fills configuration data, not scene object links.

## Export carcols.meta
Export writes the current lightbar configuration back out to `carcols.meta`.

Export uses:
- lightbar setup values
- siren configuration values
- head and tail patterns
- active library data where relevant

## Pattern Library File
`Flash Patterns` also has its own import and export path for the JSON-based pattern library.
