# Node - Description

A Node in Prima Play is simply a stage of processing. A node can have inputs and outputs which allow it to link to other nodes, creating a "tree" structure.
***
# Classes and Interfaces

##Interfaces

* INodeHasInput
* INodeHasOutput

These 2 interfaces define a node with either inputs or outputs. These are generally not used unless you need special linking functionality. For most cases you should use the implemented classes;

* NodeHasInput
* NodeHasOutput
* NodeInOut

These classes define the 3 types of Node described in the next section. For more details on how to use these classes to create your own nodes, see [TODO](Creating a Node).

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

A MapGenNode generates "Maps". The easiest way to understand the idea of a Map is to think of a 2D coordinate graph:

[img to be added later, imagine it for now :smiley:]

For each pixel, the map generator will return a Vector matching the coordinate that pixel would fall on the graph. You can define which coordinates the map generator will use when you construct the node, e.g `new MapGenNode(new Vector2(0,0), new Vector2(1,1))`, which would make a map bounded between [0,0] and [1,1]. Useful primarily for visualising mathematical functions, and how they look when mapped to a 2D graph. It is also the starting point for most images.
***
### NoiseGenNode
(0 in, 1 out)

A very simple node, generates a random number for every pixel, resulting in noise.
***
### ImageInputNode
(0 in, 1 out)

Although this node technically takes input in the form of an image from the filesystem, it still counts as a Generative node because the data is not from another node. Simply outputs an Image to a processing node.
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

Basic transform, uses a `Function<Vector2,Vector2>` object to define how the input Vector is transformed. An example would be applying a `Math.sin` operation on both the X and Y operators. There are some pre-defined formulas stored as static final fields in the TransformNode class, or you can apply your own using the `setFunction(Function<Vector2,Vector2> func)` method.
***
### CombineNode
(2 in, 1 out)

Combines 2 Vectors together using a `BiFunction<Vector2, Vector2, Vector2>`, in other words a function that takes 2 inputs and produces an output. There are some pre-defined formulas stored as static final fields in the CombineNode class, or you can apply your own by using the `setFunction(BiFunction<Vector2, Vector2, Vector2> func)` method.
***
### KaliedoNode
(1 in, 1 out)

This node takes a Vector and conditionally rotates it in order to create a Kaliedoscope effect. The details of this process are outside the scope of a general explanation, please see the KaliedoNode page for more information.
***
### MandelNode
(1 in, 1 out)

This node treats the input Vector as a number on the complex plane and applies the Mandelbrot transformation iteratively, then returns a result depending on whether the Vector escaped the iterative function or not. The result of this node is a Mandelbrot Fractal given a map bounded between **[-2,-2]** and **[2,2]**.
***