# Node - Description

A Node in Prima Play is simply a stage of processing. A node can have inputs and outputs which allow it to link to other nodes, creating a "tree" structure. The tree is strictly one-directional, and does not allow self referencing, e.g you cannot link a node to itself, or any node linked to any of its inputs. This is to avoid circular references and stack overflows.
***
# List of Nodes

* [Generative Nodes](#generative-nodes)
* [Processing Nodes](#processing-nodes)
* [Render Nodes](#render-nodes)

## Generative Nodes

Nodes that have only outputs are called **Generative nodes**. A generative node does not rely on other nodes to give it data, it either generates data itself (e.g random noise) or takes data from an external source such as an image file.

* [MapGenNode](#mapgennode)
* [NoiseGenNode](#noisegennode)
* [ImageInputNode](#imageinputnode)

***
### MapGenNode
(0 in, 1 out)

A MapGenNode generates "Maps" (duh). The easiest way to understand the idea of a Map is to think of a 2D graph:

[img to be added later, imagine it for now :smiley:]

For each pixel, the map generator will return a Vector matching the coordinate that pixel would fall on the graph. You can define which coordinates the map generator will use when you construct the node, e.g `new MapGenNode(new Vector2(0,0), new Vector2(1,1))`, which would make a map bounded between [0,0] and [1,1]. Useful primarily for visualising mathematical functions, and how they look when mapped to a 2D graph. It is also the starting point for most images.
***
### NoiseGenNode
(0 in, 1 out)

A very simple node, generates a random number for every pixel, resulting in noise.
***
### ImageInputNode
(0 in, 1 out)

Although this node technically takes input in the form of an image from the filesystem, it still counts as a Generative node because the data is not from another node. Simply outputs an Image type.
***
## Processing Nodes

Nodes that have both inputs and outputs are called **Processing nodes**. They take data in, transform it in some way and move it along to the next stage. The majority of nodes defined in the program are Processing nodes.

* [TransformNode](#transformnode)
* [CombineNode](#combinenode)
* [KaliedoNode](#kaliedonode)
* [MandelNode](#mandelnode)

***
### TransformNode
(1 in, 1 out)

Basic transform, uses a `Function<Vector2,Vector2>` object to define how the input Vector is transformed. An example would be applying a `Math.sin` operation on both the X and Y operators.
***
### CombineNode
(2 in, 1 out)
***
### KaliedoNode
(1 in, 1 out)
***
### MandelNode
(1 in, 1 out)
***