In this experiment, we've used Microsoft SEAL and EVA encryption tools. Microsoft EVA is a library written in Python that can be used to compile applications to the Microsoft SEAL framework. The Python programs can be executed using the SEAL framework using this methodology.

During the implementation, we also implemented a raw version of Boruvka's MST algorithm. In each run step, we compare the values between the FHE implementation and raw implementation to make sure that both algorithms working right. Moreover, at the end of this report, we're going to compare the results of these two implementations.

## Comparison Implementation

Probably the hardest part of this experiment is conducting a comparison mechanism between variables. SEAL and EVA's CKKS compiler supports only several mathematical operations. However, for many graph algorithms, comparison between values is something crucial. For this experiment, we had to create a state machine-like environment that supports comparison.

In order to use comparison, we've created a state machine-like system that switches between states. The states can be identified as:

- `CLIENT_CHEAP`: In this state, the client-side searches the cheapest node for each other node using the encrypted graph data.
- `SERVER_CHEAP`: In this state, the server uses the search data coming from the client and applies them to current data.
- `CLIENT_UNION`: In this state, the client searches for components that can be combined with another component using the encrypted graph data.
- `SERVER_UNION`: In this state, the server starts to combine the connected components using the data coming from the clients.

Our implementation automatically switches between these states according to input and outputs. In every cycle, the states are switched between them until there is no other union operation between connected components (i.e. the graph is now an MST).

Since the states are switched, some sections of the algorithm run on the server-side, and some section runs on the client-side. Thus, the input and outputs are passed between these agents during the experiments.

Due to this state implementation, the complexity of the algorithm increased from `O(E log V)` to `O(V^2)`.

## Input Data

For the Microsoft EVA compiler, the input values must be given as a flat float array. The array size is fixed, and cannot be changed. Moreover, since the different sections of the algorithm run both on the server and client-side, we need to implement a mechanism to ensure that the input and outputs are adjusted themselves correctly.

In order to accomplish this task, we've created a compiled function to run on the server-side for our experiments. This compiled function is a common function that can be reused during the experiment. We only need to compile the code when we change the size of the graph.

To make sure that input data is consistent between the state changes, we've introduced a mechanism in which the input data is split into different chunks, and these chunks are not changed during the whole experiment process.

The data organization as follows:

- [0, node_count^2]: This section holds the adjacency matrix of the graph.
- [node_count^2, node_count^2 + node_count}]: This section holds parent relationship (for connected components) of the graph.

The total size of the input vector is not changed during the experiments, and it is fixed to $4096$. This value is necessary enough to hold our data. On a side note, this value is also the minimum size required for the Microsoft EVA compiler.

## Algorithm Implementation

We've implemented Boruvka's MST algorithm by dividing it into sections as stated above. The union operation of the connected components is done on the client-side of the experiment, and calculating the cheapest node for each node is done on the server-side.

With the state machine implementation, we've managed to successfully run Boruvka's algorithm in an FHE environment, with small changes as we've described above.