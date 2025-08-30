# `VerletRopeRigidJoint` Node
This node is used to physically attach a `VerletRopeRigidBody` to other objects in the scene using the engine's physics joints. It is helpful for creating interactive setups, e.g. a platform with swinging rope or a wrecking ball chained to a crane, and any other physical interactions.

It functions by creating internal `PinJoint3D` connections, allowing you to pin either the start, the end, or both points of the rope to the specific `PhysicsBody3D` nodes or static points in the world.

## Export Description

### Actions
| Button Action | How it works |
|--|--|
| Reset Joint (Apply Changes) | Propagates all updated values to the internal logic and resets the joint and connect rope to the initial state. |

### References
| Export variable | How it works |
|--|--|
| Verlet Rope | A `VerletRopeRigidBody` node instance to which join constraints will be applied to. Automatically assigns current parent if it is of needed type and the value is currently unset. |

### Rope Start
| Export variable | How it works |
|--|--|
| Start Body                  | A `PhysicsBody3D` node that will be joined to the start of the Rope - by default `GlobalPosition` is used as connection point for underlying `PinJoint3D`. |
| Start Custom Location       | A custom location for the start of the Rope and corresponding `PinJoint3D`. If `Start Body` is specified, is used as custom joint location for physics calculations - otherwise behaves as simple `PinJoint3D` initial `GlobalPosition`. |

### Rope End
| Export variable | How it works |
|--|--|
| End Body                  | A `PhysicsBody3D` node that will be joined to the end of the Rope - by default `GlobalPosition` is used as connection point for underlying `PinJoint3D`. |
| End Custom Location       | A custom location for the end of the Rope and corresponding `PinJoint3D`. If `End Body` is specified, is used as custom joint location for physics calculations - otherwise behaves as simple `PinJoint3D` initial `GlobalPosition`. |

## Notes
* As this node relies on the internal physics engine, connected physical bodies and the rope will always be affecting each other. If you want to attach rope to something without affecting physics refer to [VerletRopeSimulated](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) and corresponding joint.

## Related Pages
* [VerletRopeRigidBody](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidBody) - is the rope variant this joint applies constraints to.
