***The Wiki is prepared for currently unreleased version 2.0 and so is not yet ready - please refer to [main page `readme.md`](https://github.com/Tshmofen/verlet-rope-4) for up-to-date documentation.***

# Verlet Rope 4
**Welcome to the `Verlet Rope 4` wiki!**  
It is an .NET 8 addon for Godot 4.4+ that introduces useful nodes for creating dynamic rope meshes with realistic behavior that can also affect or be affected by physical objects around them.

## Contents
See pages on the following topics:
* [Installation Guide](/Tshmofen/verlet-rope-4/wiki/Guide-%E2%80%90-Installation) (TBD)
* [How-to-use Guide](/Tshmofen/verlet-rope-4/wiki/Guide-%E2%80%90-How%E2%80%90to%E2%80%90use) (TBD)
* **`Documentation`**
  - `Full-featured Ropes`
    * [`VerletRopeSimulated`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulated) (TBD)
    * [`VerletRopeRigidBody`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidBody) (TBD)
  - `Custom Joints`
    * [`VerletRopeSimulatedJoint`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeSimulatedJoint) (TBD)
    * [`VerletRopeRigidJoint`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeRigidJoint) (TBD)
    * [`CustomDistanceJoint`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-CustomDistanceJoint) (TBD)
  - `Mesh Generation`
    * [`VerletRopeMesh`](/Tshmofen/verlet-rope-4/wiki/Documentation-%E2%80%90-VerletRopeMesh) (TBD)
* [FAQ](/Tshmofen/verlet-rope-4/wiki/Guide-%E2%80%90-FAQ) (TBD)

## Features
**Currently, the addon provides the following features:**
- **Adds `VerletRopeMesh` node** that generates flat-plane mesh using tessellation with Catmull-Rom splines *(Used internally by built-in nodes, but can be accessed directly in the code to generate a mesh manually).*
- **Adds different variants of Rope nodes**:
  * `VerletRopeSimulated` - purely based on [verlet-integration](https://en.wikipedia.org/wiki/Verlet_integration) technique and provides beautiful rope-like movements with support for lightweight external collisions, but doesn't allow rope to affect other physical bodies.
  * `VerletRopeRigidBody` - relies on engine physics for rope movement (using pre-generated bodies and joints) and allows full two-way interaction with the environment, but is less rope-like and is more performance heavy. 
- **Adds different variants of Rope joint nodes**:
  * `VerletRopeSimulatedJoint` - Allows connecting `VerletRopeSimulated` ends to `Node3D` and/or to `PhysicsBody3D` objects. When physics objects are connected, it also allows to create `CustomDistanceJoint` internally (see description below).
  * `VerletRopeRigidJoint` - Allows connecting `VerletRopeRigidBody` ends to `Node3D` and/or to `PhysicsBody3D` objects. Uses engine's built-in `PinJoint3D` internally to connect physics bodies.
  * `CustomDistanceJoint` - General purpose node implementing a distance joint between two physics objects, it is pulling them with specified force when set max distance is exceeded.
- **Exposes many adjustable parameters for ropes**: particle & segment counts; length & width; custom simulation rates; wind & gravity forces; customizable damping; customizable visuals; and other fine-tunning settings specific to each rope variant.
- **Provides `VisibleOnScreenNotifier3D` support** (optional, integrated and automatic) for performance improvement when needed.
- **Implements advanced performance-friendly slide collisions** (for `VerletRopeSimulated`) with static mode `O(n)` and dynamic mode `O(n*m)` raycasts complexity (where `n` - rope particles, `m` - affected dynamic bodies).
- **Provides editor-specific tooling** to make ropes configuration easier, such as: different `[Tool]` buttons for quick joint creation, rope resets, structure copying, quick configuration presets, etc.; internal meta-stamping for ropes duplications/copypaste support; custom editor-collisions for precise rope click-selectors.

## Background
Originally the code was based on [addon from @2nafish117](https://github.com/2nafish117/godot-verlet-rope), so many thanks to the original author!  
* Current codebase is heavily refactored and completely reworked from scratch compared to the original version in both behavior, features and internal structure - so while covering all the original features and adding a lot of new ones, it is not reverse-compatible and all ropes will have to be created from the ground if you plan on migrating from it.