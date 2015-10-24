# The `Graph` class

This class is the main class for all simple undirected graph objects. Its methods and properties should be relevant to all simple undirected graphs.

## Properties

* `automorphism_group` ([`Group`](Group)) - the automorphism group of the graph
* `average_degree` (real) - the average degree of the vertices of the graph
* `average_distance` (real) - the average distance between vertices of the graph
* `data` (text) - graph data in graph6, sparse6, [auto6](https://github.com/jaanos/gap-graphs/blob/master/auto6.md) or some other format
    - The above formats are distinguished by the first character. If other formats are to be supported, an
additional field specifying the format may be required.
    - The data should give the graph for some canonical labelling. A field determining which labelling has been used will be necessary.
* `diameter` (integer) - the diameter of the graph
    - A special value (infinity or -1) should be used for disconnected graphs.
* `girth` (integer) - the girth of the graph
* `is_regular` (boolean) - true if the graph is regular
* `name` (text) - a common name for the graph
* `vertices` (integer) - the order of the graph (i.e., the number of vertices)
