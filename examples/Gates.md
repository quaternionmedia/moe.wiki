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
0. Right click on bg, add new node
1. edit node name to buffer gate
2. Abstract that node into a graph
3. Functionalize that graph as a pass type
4. Enter 1 to input node
5. Evaluate function
6. Receive 1 from output node

## Making a Not gate:

0. Right click on bg, add new node
1. edit node name to binary not gate
2. Abstract that node into a graph
3. Functionalize that graph as a task type
4. Define task as mapping:

| Input | Output |
| ------| -------|
| 0     | 1      |
| 1     | 0      |

5. Enter 0 to input node
6. Evaluate function
7. Receive 1 from output node

## Making an And gate:

0. Right click on bg, add new node
1. edit node name to and gate
2. Abstract that node into a graph
3. Functionalize that graph as a task type
4. Define task as mapping:

| Input | Output |
| ------| -------|
| (0, 0)| 1      |
| (0, 1)| 0      |
| (1, 0)| 0      |
| (1, 1)| 1      |

5. Enter (0, 0) to input node
6. Evaluate function
7. Receive 1 from output node
