# `CustomDistanceJoint` Node
This node implements missing built-in distance joint. It is possible to configure distance-like joint using custom configurations of `Generic6DofJoint`, but it doesn't provide needed flexibility and behavior for specific usage - this node is used internally in `Simulated` version of the rope to address this. 

This node works by applying force on both connected bodies at the point of connection when the distance between them exceeds some set value. See properties below that allow to configure this behavior.

## Export Description

### Actions
| Button Action | How it works |
|--|--|
| Reset Joint (Apply Changes) | Propagates all updated values to the internal logic and resets the joint and connect rope to the initial state. |

### References
| Export variable | How it works |
|--|--|
| Verlet Rope | A `VerletRopeSimulated` node instance to which join constraints will be applied to. Automatically assigns current parent if it is of needed type and the value is currently unset. |

### Connection Settings
| Export variable | How it works |
|--|--|
| Body A            | Physical body used in joint calculations, by default `GlobalPosition` is used as connection point. The force will be applied only if it is instance of `RigidBody3D`. |
| Custom Location A | A custom location for `BodyA` distance calculations and force applying. |
| Body B            | A `PhysicsBody3D` node that will be used as part of distance resolving - by default it's `GlobalPosition` is used as connection point. |
| Custom Location B | A custom location for `BodyB` distance calculations and force applying. |

### Movement Settings
| Export variable | How it works |
|--|--|
| Max Distance | The distance before joint force is start being applied. When is set to zero - constraint is not processed. |
| Max Force    | Max physical force that can be applied between connected bodies to reduce the distance between them below specified max value. |
| Force Easing | Determines force easing once it's being applied, is only relevant while force is less than `Max Force` and determines how fast it's rising depending on the distance. |

## Related Pages
* [VerletRopeSimulatedJoint](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulatedJoint) - Simulated joint is using this node internally when corresponding `Distance Joint` settings are enabled.


