# `VerletRopeSimulatedJoint` Node
This node is used to attach a `VerletRopeSimulated` rope to both physical and non-physical objects in the scene. It is intended to be used for visual elements like draping cables, moving hooks or tethers where only start and end positions are important for visuals and simulation.

By default it provides a one-way constraint, meaning the rope will follow the connected bodies, but it will not physically affect them, resulting in purely visual behavior. It also possible to enable `Distance Joint` allowing to configure additional constraint on connected `PhysicsBody3D` nodes providing illusion of rope preventing the bodies from separating.

## Export Description

### Actions
| Button Action | How it works |
|--|--|
| Reset Joint (Apply Changes) | Propagates all updated values to the internal logic and resets the joint and connect rope to the initial state. |

### References
| Export variable | How it works |
|--|--|
| Verlet Rope | A `VerletRopeSimulated` node instance to which join constraints will be applied to. Automatically assigns current parent if it is of needed type and the value is currently unset. |

### Rope Start
| Export variable | How it works |
|--|--|
| Start Body                  | A `PhysicsBody3D` node that will be joined to the start of the Rope - by default `GlobalPosition` is used as connection point. |
| Start Custom Location       | A custom location for the start of the Rope. If `Start Body` is specified, is used as custom joint location for physics calculations - otherwise behaves as simple start particle constraint for `GlobalPosition`. |
| Ignore Start Body Collision | Determines whether rope will collide with the connected `Start Body`. |

### Rope End
| Export variable | How it works |
|--|--|
| End Body                  | A `PhysicsBody3D` node that will be joined to the end of the Rope - by default `GlobalPosition` is used as connection point. |
| End Custom Location       | A custom location for the end of the Rope. If `End Body` is specified, is used as custom joint location for physics calculations - otherwise behaves as simple end particle constraint for `GlobalPosition`. |
| Ignore End Body Collision | Determines whether rope will collide with the connected `End Body`. |

### Distance Joint End
| Export variable | How it works |
|--|--|
| Joint Max Distance | The distance before joint force is start being applied. When is set to zero - constraint is not applied. |
| Joint Max Force    | Max physical force that can be applied between connected bodies to reduce their distance below specified max value. |
| Joint Force Easing | Determines force easing once it's applied, is only relevant while force is less than `Max Force` and determines how fast it's rising depending on the distance. |

## Notes
* Currently Godot physics engine doesn't have a preset distance joint implementation and custom configurations of `Generic6DofJoint` doesn't provide needed flexibility and behavior - so `CustomDistanceJoint` is implemented and used internally to address this. 

## Related Pages
* [VerletRopeSimulated](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) - is the rope variant this joint applies constraints to.
* [CustomDistanceJoint](https://github.com/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-CustomDistanceJoint) - is used internally by this node to apply distance constraint.
