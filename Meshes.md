# Overview

The mesh is a component which defines the shape of an object. In other words the mesh is the skeleton of an object. Meshes can be used to render images of objects (as they are associated with [Materials](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Materials)) or can be used with [Colliders](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Colliders).

# Types of meshes

The types of meshes implemented are shown below:

* **CircularMesh** - is defined by a radius
* **PolygonalMesh** - is defined by points and a pivot point to apply tranforms

All the meshes have a material and a render method which defines how to render the mesh.