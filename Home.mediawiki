= Notes on the kernel k_forward =
The objective of this kernel was to provide the feed-forward part of a feed-forward back propagation neural network simulator. 

This version of the kernel was more about getting something running rather than making it particularly fast or efficient. It allows for neural networks of arbitrary width and depth but is limited to the following:

* Sigmoid is the only transition function
* All node inputs are assumed to be linear
* No unary input to layers
* All layers are fully connected

== Dividing up the task ==
Each core (currently assumed to be 1 of 16) receives a certain number of derived nodes (hidden or output) to calculate. If the number of nodes is not even divisible by the number of cores, the first ''N'' cores get an extra node where ''N'' is the modulus of nodes divided by cores.

This has the effect that some cores are busier than others.

== Kernel Arguments ==
Arguments to the kernel passed in two ways. Static attributes, those that do not change from one data set to the next are passed via a dynamically written include file which becomes part of the input to the JIT compiler. These are used to declare local (__private) variables to ensure that the kernel has enough space to process the data that is about to be passed to it. These are:

* CORECOUNT : the number of cores doing the processing (hard wired to 16)
* LAYERCOUNT : the number of layers
* OUTPUTLAYER : the index of the output layer (LAYERCOUNT - 1)
* MAXWEIGHTTOLAYER : the largest number of weights between any two layers
* LARGESTDERIVEDLAYER : the largest derived layer (hidden or output layer)
* LARGESTINPUTLAYER : the largest layer providing input to the next derived layer (input layer or hidden layer)
* INITWIDTHARRAY : a string to initialise the width array containing the widths of each layer

The dynamic attributes are passed via the conventional kernel arguments. These are:

* inVals : the input to the network
* outVals : the output of the network
* debug : space for passing back intermediate values
* nodeBiases : the bias values of each node (one array contains biases for all nodes)
* weights : the weights for the whole network ordered by input node, derived node then layer



