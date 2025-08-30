# `VerletRopeRigidBody` Node
This node implements rope fully relying on the engine's built-in physics system, allowing it to cover cases when the rope needs to physically interact with and exert forces on other objects in the scene, such as pushing crates or swinging into characters.

It implements a physics-based rope by connecting a chain of internal `RigidBody3D` nodes using `PinJoint3D`s. However, this reliance on rigid bodies results in a less smooth and more computationally expensive simulation compared to the `VerletRopeSimulated` node. It offers fewer direct simulation controls and can appear more "crude" in its movement, trading nicer visual for robust physical interactions with the environment.

## Export Description

### Actions
| Button Action | How it works |
|--|--|
| Reset Rope (Apply Changes) | Propagates all updated values to the internal logic and recreates the rope with the initial state. |
| Clone Rigid Bodies         | Clones internal physics configuration of the rope into editable sibling of the rope. |
| Add Rigid Joint            | Adds a child `VerletRopeRigidJoint` to the current rope node in the edited scene. |

### Simulation
| Export variable | How it works |
|--|--|
| Simulation Segments | Determines amount of separate physical segments used in simulation, formally total particles amount for mesh visuals is `SimulationSegments` + 1. |

### Physics - Collision
| Export variable | How it works |
|--|--|
| Collision Width Margin     | Adjusts the radius of rope segment collision. Final collision width equals to `RopeWidth` + `CollisionWidthMargin`. |
| Collision Layer            | The collision layer that will be propagated to internal physics of each segment. |
| Collision Mask             | The collision mask that will be propagated to internal physics of each segment. |
| Is Continuous Collision    | Determines whether internal physics using continuous collision checks. |
| Show Collision Shape Debug | Renders meshes with the same shape and size as internal `CollisionShape3D`-s used in segments physics. |

### Physics - Segments
| Export variable | How it works |
|--|--|
| Total Rope Mass           | Determines overall mass of the rope, each segment will have weight equal to `TotalRopeMass` divided by `SimulationSegments` count. |
| Gravity Scale             | The gravity scale that will be propagated to internal physics of each segment. |
| Physics Material Override | Engine physics material that will be propagated to internal physics of each segment, if not specified default engine values are used. |
| Linear Damp Mode          | Determines `Linear Damp Mode` value for each separate internal `RigidBody3D`. |
| Linear Damp               | Determines `Linear Damp` value for each separate internal `RigidBody3D`. If value is zero - uses `Default Linear Damp` from project settings.  |
| Angular Damp Mode         | Determines `Angular Damp Mode` value for each separate internal `RigidBody3D`. |
| Angular Damp              | Determines `Angular Damp` value for each separate internal `RigidBody3D`. If value is zero - uses `Default Angular Damp` from project settings. |

### Physics - Joints
| Export variable | How it works |
|--|--|
| Is Start Pinned   | Creates additional `PinJoint3D` at the start of the first segment when enabled. |
| Pin Bias          | Determines `Bias` for each separate `PinJoint3D` internal object. Does not change anything with `Jolt` physics. |
| Pin Damping       | Determines `Damping` for each separate `PinJoint3D` internal object. Does not change anything with `Jolt` physics. |
| Pin Impulse Clamp | Determines `Impulse Clamp` for each separate `PinJoint3D` internal object. Does not change anything with `Jolt` physics. |

### Visuals
This section is inherited from [VerletRopeMesh](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeMesh) node.
| Export variable | How it works |
|--|--|
| Rope Length                    | Determines total target length of the rope, it is just a base value and actual length might be different depending on physics and configured behavior. |
| Rope Width                     |  Determines visual width of the rope, does not affect rope behavior. Ropes are flat, but always look at the camera, so width effectively behaves as a diameter.|
| Subdivision Lod Distance       | If distance to the particle is greater than this value, the corresponding segment is not subdivided for rendering. |
| Use Debug Particles            | Draws orientation axis from every actual particle positions when enabled. |
| Use Visible On Screen Notifier | Creates a child `VisibleOnScreenNotifier3D` for the rope when enabled. Is only triggered on `_Ready` calls. |
| Material Override              | Propagates custom material for internal `VerletRopeMesh` rendering. |

## Notes
* If you do not need to affect other bodies physically - refer to [VerletRopeSimulated](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) node for better visuals and rope behavior.

## Related Pages
* [VerletRopeRigidJoint](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidJoint) - is being created by embed `Add Rigid Joint` tool button and is used to connect this rope instance to other bodies.
* [VerletRopeMesh](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeMesh) - is used internally by this node to render the actual rope mesh.