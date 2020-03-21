# Hyperbolic geometry

## Minkowski hyperboloid model

## Dodecahedral nodes and cubic chunks

The world of Hypermine can be understood as hyperbolic 3-space with the [order-4 dodecahedral honeycomb](https://en.wikipedia.org/wiki/Order-4_dodecahedral_honeycomb) as the underlying honeycomb. The cells of this honeycomb are dodecahedra whose sides have a dihedral angle of 90 degrees, with the angles at each vertex within a side also being 90 degrees. There are four dodecahedra around each edge and eight dodecahedra around each vertex. The centre of each dodecahedron is called a node. Every dodecahedral cell of hyperbolic 3-space can be represented as a path from an origin node to that cell's node.

The dual of this honeycomb is the [order-5 cubic honeycomb](https://en.wikipedia.org/wiki/Order-5_cubic_honeycomb), and the cells of the dual honeycomb make up the chunks of the Hypermine world.

![](https://media.discordapp.net/attachments/658520864630767616/690491233843281940/dodecahedron.png)

This diagram depicts a single dodecahedral cell. A dodecahedron can be carved up into twenty subcubes corresponding to each of its vertices (four are outlined in the picture). Consider the eight dodecahedra around a single dodecahedron vertex and perform the carving for each. The eight subcubes around that dodecahedron vertex make up a chunk. Each cube vertex is a different node. There is always one unique cube vertex that represents the node closest to the origin node.

### Sizes of cells, sides, edges, and angles

**Dodecahedron**
* Angles
  * Dihedral angle is Pi/2 radians or 90 degrees, as there are four dodecahedra around an edge.
  * Angle at vertex of a face is Pi/2 radians or 90 degrees, as vertex figure is an octahedron.
  * Solid angle subtended at vertex is Pi/2 steradians or 1/8 of a sphere's area, as there are eight dodecahedra around a vertex.
* Measures
  * (Edge length in absolute units)
  * (Face area in multiples of ideal triangle's area)
  * (Volume in multiples of ideal tetrahedron's volume)
  * (Distance from face midpoint to dodecahedron centre in absolute units)
  * (Distance from edge midpoint to dodecahedron centre in absolute units)
  * (Distance from vertex to dodecahedron centre in absolute units)
* Counts
  * 12 face-neighbours
  * 30 edge-neighbours (1 for each edge)
  * 20 vertex-neighbours (1 for each vertex)

**Cube**
* Angles
  * Dihedral angle is 2Pi/5 radians or 72 degrees, as there are five cubes around an edge.
  * Angle at vertex of a face is 2*arcsin(1/sqrt(phi^2 + 1)) radians or about 63.435 degrees ([source](https://www.kjmaclean.com/Geometry/Icosahedron.html)), as vertex figure is an icosahedron.
  * Solid angle subtended at vertex is Pi/5 steradians or 1/20 of a sphere's area, as there are twenty cubes around a vertex.
* Measures
  * (Edge length in absolute units)
  * (Face area in multiples of ideal triangle's area)
  * (Volume in multiples of ideal tetrahedron's volume)
  * (Distance from face midpoint to cube centre in absolute units)
  * (Distance from edge midpoint to cube centre in absolute units)
  * (Distance from vertex to cube centre in absolute units)
* Counts
  * 6 face-neighbours
  * 24 edge-neighbours (2 for each edge)
  * 80 vertex-neighbours (10 for each vertex)

## Graph structure used for the honeycomb

A spanning tree graph derived from a [Cayley graph](https://en.wikipedia.org/wiki/Cayley_graph) is used. Cayley graphs represent the structure of groups. Nodes in the Cayley graph are elements of the group, and given a set of generators for the group, a link exists between two nodes if one graph node can be reached from the other by applying a single one of the generators. In the context of Hypermine, the nodes of the graph correspond to the dodecahedral cells in the order-4 honeycomb, and pairs of nodes corresponding to dodecahedra sharing a face are linked. The group in question is the symmetry group of the order-4 honeycomb, and the generators correspond to reflections in a dodecahedron's side and rotations around the dodecahedron's centre. Two group elements that differ by only a rotation correspond to the same node. Two group elements that differ by a single reflection correspond to linked nodes.

The graph used by Hypermine differs from what is described because links are removed to ensure there is only one path between any pair of nodes. In the Cayley graph describing the symmetry group, there are many paths that correspond to the same node relative to some origin node, and the problem is to exhaustively list the paths and choose a single one. Done correctly, this creates a spanning tree.

(Why is this desirable? Easy to query neighbours of a node, easy to apply procedural generation, etc. Expand on this.)

### Representation of nodes as strings

If the set of generators is represented as an alphabet of characters, then the origin node may be represented as an empty string of characters and nodes reachable from the origin via a sequence of group operations may be represented by sequences of characters---strings. The cost of storing a node's information is then linear in the distance of the node to the origin node. By applying simplification rules to strings, a set of strings corresponding to the same node relative to the origin can be mapped to the same string. This ensures that there are never two paths to the same node from the origin node, yielding a spanning tree of the Cayley graph. 

Choosing the correct simplification rules is a difficult task. There is an algorithm called the [Knuth-Bendix algorithm](http://haskellformaths.blogspot.com/2010/05/string-rewriting-and-knuth-bendix.html) that can sometimes turn a complete list of equivalence rules into a set of simplification rules.

### Group elements as matrices

# Light
### Flux
Regardless of the geometry, physics tell us that the illuminace an object provides at a distance _d_ is the luminosity of the object divided the area of the surface formed by all points distance _d_ from the object.

In other words, how good a lamp is would be at lighting you up is how bright the lamp is, times how big the lamp looks.

### Ideal points/disks
Light emanating from an object becomes exponentially dimmer as the distance from the object grows linearly, making sun-like illumination difficult. Unlike in Euclidean space, a disk would appear grow or shrink in size as the player moved towards or away from it. Additionally, traveling across the ground will cause the ideal point/disc to dip down into the horizion.

### Equidistant canopy

A uniformly luminous equidistant surface above a hyperbolic plane could, in theory, give the impression of a patch of light that stays above the player's head. (Or would it? Regions of the canopy further away would be exponentially dimmer, but the area they would take up in the field of view would be exponentially smaller. A constant solid angle in the field of view would contain exponentially more canopy area as the canopy moved further away, exactly cancelling out the exponential dimming of a given area of canopy. Euclidean space is the same, except with quadratic dimming instead of exponential. See [this discussion of illuminance and luminance](https://www.handprint.com/HP/WCL/color18a.html#geometry).)  
If the canopy only shone light within a few degrees of the normal, a distinct sun-like impression would be formed. However, the "sun" would still appear to grow exponentially as the player's elevation increased like the ideal disc method.

# Procedural generation

## Noise functions

## Finite state machines

Used for generating large-scale structures by restricting the state a node may be in based on the states of its neighbouring nodes.

A state machine for generating half-spaces of solid ground in empty sky:

![](https://cdn.discordapp.com/attachments/655980043780227072/673665604351426610/unknown.png)