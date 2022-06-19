---
bibliography:
- references.bib
---

In this report, we've studied the Microsoft EVA compiler powered by
Microsoft's homomorphic encryption library SEAL. With these tools, we've
implemented, tested, and benchmarked Boruvka's Algorithm for Minimum
Spanning Trees. We've analyzed the results and compared the speed of raw
Boruvka's algorithm with the EVA compiler version, and created a
conclusion about homomorphic encryption libraries. We've discussed each
metric we measure during the experiments and compare them together with
raw implementation.

Introduction
============

Fully Homomorphic Encryption is a considerably new topic in Computer
Science, which is introduced by Craig Gentry in 2010
[@gentry2010computing]. Although the subject is mentioned a way before
in 1978 [@rivest1978data], using homomorphic encryption in a real-world
model was not possible before.

Fully Homomorphic Encryption can be described as \"with fully
homomorphic encryption you can actually *process* your data without
*accessing* it\" [@gentry2010computing]. With FHE libraries and
frameworks, providers can introduce systems that can process data
without actually knowing the contents of them. Imagine that one can
train an AI model which can classify cat and dog images, without the
actual images but the encrypted data. A real-world example can be
private computing, where the data of users are processed in the cloud in
a privacy-oriented way.

With the increasing demand for the internet and communication these
days, concepts such as private computing and edge cloud are started to
become wanted and needed. With the expanding popularity of wireless
technologies, new topics such as Software Defined Networks (SDNs) or
Virtual Network Functions (VNFs) have been introduced. As the demand
increases, the providers have to use and research these technologies.
Moreover, providers have to accomplish creating virtual networks for
their customers, and resource optimization and organization have started
to become a hot topic [@ordonez2017network].

Much like many other virtual overlay networks, the SDNs also use a very
similar data structure for us, graphs. In order to create and reserve
resources, many graph algorithms have to be run on the architecture.
However, as the companies want more reliable, secure, privacy-oriented,
and on-premise solutions, accomplishing these tasks have started to
become harder than ever [@ordonez2017network].

By applying Fully Homomorphic Encryption to graph algorithms, these
problems can be solved. FHE provides us an elegant interface such that
the algorithms can run on the network without knowing the actual
topology. By leveraging the benefits of homomorphic encryption, running
shortest-path or MST can be possible.

In this report, we're going to introduce one of the oldest algorithms
for computing Minimum Spanning Trees, Boruvka's Algorithm in an FHE
framework. With the power of many FHE libraries and tools, we're going
to compute MST on a network graph without actually knowing the topology
or the layout.

The rest of this report is organized as follows; section 2 gives
background information about FHE and Boruvka's MST algorithm, together
with previous work done. Section 3 introduces the algorithm implemented
in Microsoft's FHE library SEAL, and section 4 gives the analysis of the
results and discussion of the work. Lastly, section 5 gives a conclusion
about the subject.

Background and Related Work
===========================

Background
----------

Fully Homomorphic Encryption (FHE) is a concept that mentioned and
introduced in 1978 [@rivest1978data], but has not been possible until
2010 when Craig Gentry introduced a scheme for FHE in 2010
[@gentry2010computing]. It's started to become a hot topic. Even, a
standard document about FHE has been published on November 1, 2018
[@fhe_standart].

Homomorphic encryption can be thought of as a logical circuit that
processes data. The circuits compute complex tasks that use components
such as addition, multiplication, etc. In order to use these techniques,
several homomorphic structures have been introduced such as partially
homomorphic encryption, somewhat homomorphic encryption, or fully
homomorphic encryption [@armknecht2015guide].

In the homomorphic encryption world, we've two agents, i.e. client and
server. These two agents can communicate freely with each other. One of
the agents (possibly the server) has no access to the plaintext data and
has only access to encrypted ones. There is no secret key shared between
these agents. Thus, the server has to accomplish the tasks on the
encrypted data. With fully homomorphic encryption, this is something
possible [@armknecht2015guide]. The clients encrypt the data and send
the cloud, cloud processes the encrypted data and sent back an encrypted
result to clients, which can be decrypted by them. This process can be
seen in Figure [1](#fig:fhe_diagram){reference-type="ref"
reference="fig:fhe_diagram"}.

![FHE Diagram taken from
[@j2kun2013]](Figures/fhe-diagram.png){#fig:fhe_diagram width="70%"}

Since we're going to implement a graph algorithm over a network, we have
to accomplish some complex tasks. That is one of the reasons we've used
an FHE library, Microsoft's SEAL library. Microsoft's SEAL is one of the
well-supported and used libraries. In this project, we're also using
Microsoft's EVA compiler for SEAL, which helps us to directly write our
algorithms in Python without any other step.

Related Work
------------

### Microsoft SEAL and EVA

Microsoft SEAL is an FHE library that supports two types of different
FHE schemes, BFV and CKKS. BFV is a scheme that is more suitable for
integer-based problems, and CKKS is more suitable for floating
number-based problems [@armknecht2015guide]. Although our problem is
more like an integer-based problem, the EVA compiler we use to talk with
SEAL is not supporting the BFV scheme. Thus we've used the CKKS scheme
during our experiment.

Microsoft SEAL is an FHE library that can be found
[here](https://github.com/microsoft/SEAL). The library itself provides
an interface to talk with the underlying engine and accomplishes most of
the tasks for us. However, SEAL is not providing native language support
for our experiments. Thus, Microsoft created the EVA compiler for the
SEAL library.

Microsoft's EVA compiler is a Python compiler that compiles Python code
to SEAL's interface. With that feature, we can directly write Python
code without thinking about any FHE concept. More information about EVA
compiler can be found [here](https://github.com/microsoft/EVA).

### Boruvka's Minimum Spanning Tree Algorithm

Many algorithms have been developed using FHE libraries and frameworks.
In this report, we're going to use Boruvka's Minimum Spanning Tree
Algorithm [@boruuvka1926jistem] [@nevsetvril2001otakar]. Boruvka's
algorithm is a greedy algorithm very similar to Prim's or other MST
computing algorithms. The algorithm runs on weighted undirected graphs
and tries to find a minimum weight MST. Moreover, it finds the minimum
spanning tree in $O(E \; log \; V)$ time, in which $E$ is the number of
edges and $V$ is the number of vertices.

Boruvka's algorithm is one of the oldest algorithms for MST, which is
introduced in 1926 [@boruuvka1926jistem]. The algorithm is designed for
constructing electrical networks at that time being
[@nevsetvril2001otakar].

![A MST of Figure
[\[fig:boruvka_before\]](#fig:boruvka_before){reference-type="ref"
reference="fig:boruvka_before"} After Boruvka's
Algorithm](Figures/boruvka_graph_before.png){#fig:boruvka_after
width="\\textwidth"}

![A MST of Figure
[\[fig:boruvka_before\]](#fig:boruvka_before){reference-type="ref"
reference="fig:boruvka_before"} After Boruvka's
Algorithm](Figures/boruvka_graph_after.png){#fig:boruvka_after
width="\\textwidth"}

An example graph can be seen in Figure
[\[fig:boruvka_before\]](#fig:boruvka_before){reference-type="ref"
reference="fig:boruvka_before"}. The result of Boruvka's algorithm can
be seen in Figure [3](#fig:boruvka_after){reference-type="ref"
reference="fig:boruvka_after"}.

$S \leftarrow \; \text{empty set of edges}$ Find the cheapest edge from
$v$ outside of the current connected component and add it $S$ Add the
cheapest edge to current connected component group

Combine connected component groups to a bigger component

The pseudocode of the algorithm can be find in Figure
[\[fig:boruvka_p\_algo\]](#fig:boruvka_p_algo){reference-type="ref"
reference="fig:boruvka_p_algo"}.

Main Contributions
==================

In this experiment, we've used Microsoft SEAL and EVA encryption tools.
Microsoft EVA is a library written in Python that can be used to compile
applications to the Microsoft SEAL framework. The Python programs can be
executed using the SEAL framework using this methodology.

During the implementation, we also implemented a raw version of
Boruvka's MST algorithm. In each run step, we compare the values between
the FHE implementation and raw implementation to make sure that both
algorithms working right. Moreover, at the end of this report, we're
going to compare the results of these two implementations.

Comparison Implementation
-------------------------

Probably the hardest part of this experiment is conducting a comparison
mechanism between variables. SEAL and EVA's CKKS compiler supports only
several mathematical operations. However, for many graph algorithms,
comparison between values is something crucial. For this experiment, we
had to create a state machine-like environment that supports comparison.

In order to use comparison, we've created a state machine-like system
that switches between states. The states can be identified as:

-   `SERVER_CHEAP`: In this state, the client-side searches the cheapest
    node for each other node using the encrypted graph data.

-   `CLIENT_CHEAP`: In this state, the server uses the search data
    coming from the client and applies them to current data.

-   `SERVER_UNION`: In this state, the client searches for components
    that can be combined with another component using the encrypted
    graph data.

-   `CLIENT_UNION`: In this state, the server starts to combine the
    connected components using the data coming from the clients.

Our implementation automatically switches between these states according
to input and outputs. In every cycle, the states are switched between
them until there is no other union operation between connected
components (i.e. the graph is now an MST).

Since the states are switched, some sections of the algorithm run on the
server-side, and some section runs on the client-side. Thus, the input
and outputs are passed between these agents during the experiments.

Due to this state implementation, the complexity of the algorithm
increased from $O(E \; log \; V)$ to $O(V^2)$.

Input Data
----------

For the Microsoft EVA compiler, the input values must be given as a flat
float array. The array size is fixed, and cannot be changed. Moreover,
since the different sections of the algorithm run both on the server and
client-side, we need to implement a mechanism to ensure that the input
and outputs are adjusted themselves correctly.

In order to accomplish this task, we've created a compiled function to
run on the server-side for our experiments. This compiled function is a
common function that can be reused during the experiment. We only need
to compile the code when we change the size of the graph.

To make sure that input data is consistent between the state changes,
we've introduced a mechanism in which the input data is split into
different chunks, and these chunks are not changed during the whole
experiment process.

The data organization as follows:

-   $[0, {node\_count^2}]$: This section holds the adjacency matrix of
    the graph.

-   $[{node\_count^2}, {node\_count^2 + node\_count}]$: This section
    holds parent relationship (for connected components) of the graph.

The total size of the input vector is not changed during the
experiments, and it is fixed to $4096$. This value is necessary enough
to hold our data. On a side note, this value is also the minimum size
required for the Microsoft EVA compiler.

Algorithm Implementation
------------------------

We've implemented Boruvka's MST algorithm by dividing it into sections
as stated above. The union operation of the connected components is done
on the client-side of the experiment, and calculating the cheapest node
for each node is done on the server-side.

With the state machine implementation, we've managed to successfully run
Boruvka's algorithm in an FHE environment, with small changes as we've
described above.

Results and Discussion
======================

Methodology
-----------

For the simulations, we've used a 2019 model MacBook Pro 16 with 32 GiB
RAM and Intel i7 CPU. The experimentation environment is actually a
Docker image which can be found
[here](https://hub.docker.com/r/oznakn/ceng519). The image sets up the
necessary components required for running Microsoft EVA and SEAL, while
also installing some other helpful components.

### Example Graphs

An example graph used during the experiments can be found in Figure
[4](#fig:random_graph){reference-type="ref"
reference="fig:random_graph"}.

![Example Watts Strogatz
Graph](Figures/example_ws_graph.png){#fig:random_graph
width="\\textwidth"}

Results
-------

### FHE Results

![Average Key Generation
Time](Figures/compilation_time.png){#fig:avg_keygen_time
width="\\textwidth"}

![Average Key Generation
Time](Figures/keygen_time.png){#fig:avg_keygen_time width="\\textwidth"}

![Average Execution Time](Figures/enc_time.png){#fig:avg_exe_time
width="\\textwidth"}

![Average Execution Time](Figures/execute_time.png){#fig:avg_exe_time
width="\\textwidth"}

![Average Reference Time](Figures/dec_time.png){#fig:avg_ref_time
width="\\textwidth"}

![Average Reference Time](Figures/ref_time.png){#fig:avg_ref_time
width="\\textwidth"}

![Average MSE](Figures/mse.png){#fig:avg_mse width="\\textwidth"}

### Results with Comparison of Raw and FHE Implementations

![Average Total Execution Time with
Comparison](Figures/out.png){#fig:avg_total_exe width="\\textwidth"}

Discussion
----------

### Compilation Time

As we can see in Figure
[\[fig:avg_compile_time\]](#fig:avg_compile_time){reference-type="ref"
reference="fig:avg_compile_time"}, the compilation time increases as we
increase the node count. This is not something directly related with the
node count or input size, it is related to the output size. When we
increase the node count, we also have to increase the number of outputs
in the code due to the state implementation of the algorithm. This is
why the compilation time increases.

### Key Generation Time

As we can see in Figure [6](#fig:avg_keygen_time){reference-type="ref"
reference="fig:avg_keygen_time"}, the key generation time increases as
we increase the node count. This value is directly related the number of
outputs as in compilation time.

### Encryption Time

As we can see in Figure
[\[fig:avg_enc_time\]](#fig:avg_enc_time){reference-type="ref"
reference="fig:avg_enc_time"}, the encryption time stays very similar
when we increase the node count. This is because the encryption time
depends on the input size, and we do not increase the input size while
changing the number of nodes. The input size is $4096$ for all
experiments.

### Execution Time

As expected, the execution time increases as we increase the node size.
Although The complexity of Boruvka's Algorithm is $O(E \; log \; V)$,
due to how the algorithm is implemented in Microsoft's EVA compiler, the
complexity has increased to $O(V^2)$. We can also see this time change
in Figure [8](#fig:avg_exe_time){reference-type="ref"
reference="fig:avg_exe_time"}.

### Decryption Time

As we can see in Figure
[\[fig:avg_dec_time\]](#fig:avg_dec_time){reference-type="ref"
reference="fig:avg_dec_time"}, the decryption time increases as we
increase the node size. This is expected since we also increase the
output size when we increase the node size. Moreover, the output size
also depends on edge size, and the number of edges is increased when we
increase the node count.

### Reference Time

Similar to decryption time, the reference time also depends on output
size. Thus, we can see the same pattern of decryption time in the Figure
[10](#fig:avg_ref_time){reference-type="ref"
reference="fig:avg_ref_time"} too.

### MSE

As expected, MSE did not change as we can increase the node count. The
changes in Figure [11](#fig:avg_mse){reference-type="ref"
reference="fig:avg_mse"} is very small and can be ignored.

### Overall Comparison with Raw Implementation

As we look at the Figure [12](#fig:avg_total_exe){reference-type="ref"
reference="fig:avg_total_exe"}, we can easily see that both the Raw
implementation and the FHE implementation have a very similar increase
pattern. This is something expected due to the complexity of the
algorithm.

The raw implementation performed better results than the FHE
implementation, and again it's expected since we encrypt and decrypt
inputs and outputs inside the FHE framework, and this operation comes
with a cost.

Conclusion
==========

In conclusion, we introduced the implementations of Boruvka's MST
algorithm, one raw implementation, and one FHE implementation. The raw
implementation is done using Python, and the FHE implementation is done
using Microsoft's EVA compiler and runs inside Microsoft's SEAL FHE
library. Although the complexity of the algorithm changed due to the
limitations of the FHE framework, the total execution time numbers are
still in an acceptable range.

If we look at it from the FHE angle, due to the limitations of many FHE
frameworks, a lot of pre-computations have to be done by clients.
Although this decreases the privacy of the system, all of the queries
and lookups for the graph are done on the server-side, without even
knowing the topology of the graphs.

As a result, we can say that the implementation works fine with
Microsoft's SEAL framework. However, there are many other tools for FHE,
and some of them support table lookups that can do the comparison on the
server-side, such as [Zama's
Concrete](https://github.com/zama-ai/concrete). In my opinion, although
the graph algorithm implementations will work fine in Microsoft's SEAL
and EVA, the algorithms can perform better results and privacy reports
if they done in other FHE tools.
