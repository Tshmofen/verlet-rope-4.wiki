This page provides descriptions and notes for each exported variable of `VerletRopeMesh` node and provides additional details for it's overall usage.

## Export Variables

### Visuals
This section is inherited from [VerletRopeMesh](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeMesh) node.
| Export variable | How it works |
|--|--|
| Rope Length                    | Determines total target length of the rope, it is just a base value and actual length might be different depending on physics and configured behavior. |
| Rope Width                     |  Determines visual width of the rope, does not affect rope behavior. Ropes are flat, but always look at the camera, so width effectively behaves as a diameter.|
| Subdivision Lod Distance       | If distance to the particle is greater than this value, the corresponding segment is not subdivided for rendering. |
| Use Debug Particles            | Draws orientation axis from every actual particle positions when enabled. |
| Use Visible On Screen Notifier | Creates a child `VisibleOnScreenNotifier3D` for the rope when enabled. Is only triggered on `_Ready` calls. |

## Programmatic Access
(TBD)

## Notes
* This node is just an util used to generate rope-like meshes from the set of points - all actual physics/movement logic have to be handled outside of it and just passed in on each update frame.

## Related Pages
* [VerletRopeSimulated](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) - `VerletRopeMesh` is being used internally for visuals rendering.
* [VerletRopeRigidBody](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidBody) - `VerletRopeMesh` is being used internally for visuals rendering.

