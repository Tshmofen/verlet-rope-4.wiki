# `VerletRopeRigidJoint` Node
This page provides descriptions and notes for each exported variable of `VerletRopeRigidJoint` node and provides additional details for it's overall usage.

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
* As this node relies on the internal physics engine, connected physical bodies will always be affected (and if you just specify custom location, it will not be following as `PinJoint3D` is just created in place). If you want to attach rope to something without affecting physics refer to [VerletRopeSimulated](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) and corresponding joint.

## Related Pages
* [VerletRopeRigidBody](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidBody) - is the rope variant this joint applies constraints to.
