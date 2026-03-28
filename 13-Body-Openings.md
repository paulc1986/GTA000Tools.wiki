# Body Openings

Use `Vehicle > Body Openings` for bonnet, boot, hinged doors, and sliding doors.

Each opening has its own expandable section.

## Supported Types
- `Hinged`
- `Sliding`
- `Hinged + Sliding`

The controls shown depend on the type.

`Hinged` shows rotation controls.

`Sliding` shows position controls.

`Hinged + Sliding` shows both.

## Typical Setup
1. Link the parent skeleton.
2. Link or auto-detect the mesh.
3. Link or auto-detect the bone.
4. Choose the opening type.
5. Enable the axes that should move.
6. Put the opening in its closed state and click `Set Closed Position`.
7. Put the opening in its open state and click `Set Open Position`.
8. Use `Preview Closed` and `Preview Open` to replay the stored values.

## Important Notes
- The opening pivot is the linked parent bone, not the object origin.
- Child bones and child meshes follow through the hierarchy.
- Mesh capture is the normal workflow.
- If you capture while a linked pose bone is actively selected in `Pose Mode`, the bone transform is used instead.
