# Blender Rigidbody Exporter
This plugin exports the rigidbody world from a Blender project.
It exports to a json-based format that closely resembles the structure of the [bpy API](https://docs.blender.org/api/2.79/).

The main goal of this plugin is to have a straightforward and easy-to-use way to export 2D collision shapes for use in GameMaker:Studio.

## Collision shapes
### Mesh
The mesh is the most versatile collision shape and allows several face loops.

What actually gets exported in this case are [loop cycles](https://archive.blender.org/wiki/index.php/Dev:Source/Modeling/BMesh/Design/#The_Loop_Cycle:_A_circle_of_face_edges_around_a_polygon.).

#### More complex shapes
Some models have a very complex shape.
The requirement for a polygon shape is that it should be convex.
For a more complex concave shape this can be solved by using `Mesh` > `Clean up` > `Split Concave Faces`This may result in polygon shapes with >8 points.
The plugin currently doesn't warn for this or prevent it.

### Convex Hull


### Cone, Cylinder, Capsule, Sphere
These all map to a circle shape in 2D.

### Box
Corresponds to a box shape in 2D.
