# Functionalization

Once a node has been abstracted into a graph, that graph can be functionalized. This validates the graph in preparation to be executed as a function by moe.

Functionalizing a graph adds an input and output node outside of that graph.

* Input **node**

* **Edge** from input node to input of function

* **Graph**
  - input node
  - output node


* **Edge** from function to output

* Output **node**


Function Types:
* Pass - Sends input unchanged to output
* Task - Sends changed input to output
* Choice - More than one output
* Wait - function contains cyclic graph
