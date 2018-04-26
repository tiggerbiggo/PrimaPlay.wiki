# Node

A Node in Prima Play is simply a stage of processing. A node can have inputs and outputs which allow it to link to other nodes, creating a "tree" structure. The tree is strictly one-directional, and does not allow self referencing, e.g you cannot link a node to itself, or any node linked to any of its inputs. This is to avoid circular references and stack overflows.

## Generative Nodes

Nodes that have only outputs are called **Generative nodes**. A generative node does not rely on other nodes to give it data, it either generates data itself (e.g random noise) or takes data from an external source such as an image file.

* [MapGenNode](#MapGenNode)
* [NoiseGenNode](#NoiseGenNode)

***
### MapGenNode
A MapGenNode generates "Maps" (duh). The easiest way to understand the idea of a Map is to think of a 2D graph:

[img to be added later, imagine it for now :smiley:]

For each pixel, the map generator will return a Vector matching the coordinate that pixel would fall on the graph. You can define which coordinates the map generator will use when you construct the node, e.g `new MapGenNode(new Vector2(0,0), new Vector2(1,1))`, which would make a map bounded between [0,0] and [1,1]. Useful primarily for visualising mathematical functions, and how they look when mapped to a 2D graph. It is also the starting point for most images.
***
### NoiseGenNode
A very simple node, generates a random number for every pixel, resulting in noise.
***
## Processing Nodes

Nodes that have both inputs and outputs are called **Processing nodes**. They take data in, transform it in some way and move it along to the next stage. Most nodes you use will likely be processing nodes.
