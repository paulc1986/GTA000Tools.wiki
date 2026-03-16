# Object and Bone Linking

This page covers the `Object/Bone Linking` box inside each siren.

## Parent Skeleton
`Parent Skeleton` is the armature that should receive the siren bones.

If you want to place bones from the add-on, set this first.

## Auto-Detect Sirens/Bones
Use `Auto-Detect Sirens/Bones` when:
- the scene already contains siren meshes named `siren1`, `siren2`, and so on
- the armature already contains siren bones named `siren1`, `siren2`, and so on
- you imported a model and want the add-on to pick up existing links automatically

## Assign Selected Object To Siren
Use this to mark the selected mesh as the active siren.

### Steps
1. Select the siren you want in the siren list.
2. Select the mesh object in the viewport or outliner.
3. Click `Assign Selected Object to Siren`.

The add-on renames the object to the correct `sirenX` name and links it to the active siren slot.

## Place Bone At Selected Origin
Use this to create or move the siren bone to the origin of another selected object.

### Steps
1. Select the siren you want in the siren list.
2. Make sure `Parent Skeleton` is set.
3. Make sure the siren mesh is already assigned.
4. Select the object whose origin you want to use as the placement point.
5. Click `Place Bone at Selected Origin`.

The add-on creates or updates the matching `sirenX` bone and parents the siren mesh to that bone.

## Set Origin To Selected Object
Use `Set Origin to Selected Object` from `Useful Tools` when the siren mesh needs to inherit the centred origin of a separate helper object.

### Steps
1. Make sure the siren mesh is already assigned.
2. Select the helper object that has the origin you want to copy.
3. Leave the helper object selected or active.
4. Open `Useful Tools`.
5. Click `Set Origin to Selected Object`.

The add-on copies the helper object's origin onto the working siren mesh while keeping the visible siren geometry in the same world position.

## Mesh And Bone Fields
The `Mesh` and `Bone` fields show the current linked object and bone names.

These are useful for checking whether the siren is already linked correctly.

## Direction Warning
If a siren has a mesh but no linked bone, the add-on shows an inline warning under the `Bone` field.

This warning is specific to the active siren.

## Changing Direction After Linking
If a linked siren has a valid bone, changing the siren `Direction` updates the linked bone direction automatically.

The add-on treats:
- front as `+Y`
- driver side as `-X`
- passenger side as `+X`
- back as `-Y`

## If Something Gets Deleted
If a linked mesh, anchor object, or siren bone is deleted from the scene, the add-on clears the missing association automatically.
