# Logic Gates
Logic gates are task functions defined by truth tables specific to boolean logic.

### Single input gates

* Buffer - binary implementation of pass function
* Not - binary implementation of task function

### Two input gates
* And
* Or
* Nand
* Nor
* Xor
* Xnor



## Making a Buffer gate:
0. Right click on bg -> edit -> new node
1. Right click on node -> edit -> name 'buffer gate'
2. Right click on 'buffer gate' -> abstract to abstract into a graph
3. Right click on graph to functionalize
4. Enter 1 to input node
5. Right click on function -> abstract -> evaluate
6. Receive 1 from output node

## Making a Not gate:

0. Right click on bg, add new node
1. Right click on node name to edit to 'not gate'
2. Right click on 'not gate' node to abstract into a graph
3. Right click on graph to functionalize
4. Right click on edge in graph to functionalize
5. Define function as mapping:

| Input | Output |
| ------| -------|
| 0     | 1      |
| 1     | 0      |

6. Enter 0 to input node
7. Right click on function -> abstract -> evaluate
8. Receive 1 from output node

## Making an And gate:

0. Right click on bg, add new node
1. Right click on node name to edit to 'and gate'
2. Right click on 'and gate' node to abstract into a graph
3. Right click on graph to functionalize
4. Right click on edge in graph to functionalize
5. Define function as mapping:

| Input | Output |
| ------| -------|
| (0, 0)| 1      |
| (0, 1)| 0      |
| (1, 0)| 0      |
| (1, 1)| 1      |

5. Enter (0, 0) to input node
6. Right click on function -> abstract -> evaluate
7. Receive 1 from output node
