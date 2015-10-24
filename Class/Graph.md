# The `Graph` class

This class is the main class for all simple undirected graph objects. Its methods and properties should be relevant to all simple undirected graphs.

## Properties

* `automorphism_group` ([`Group`](Group)) - the automorphism group of the graph
* `average_degree` (rational) - the average degree of the vertices of the graph
* `average_distance` (rational) - the average distance between vertices of the graph
* `chromatic_index` (integer) - the chromatic index of the graph
* `chromatic_number` (integer) - the chromatic number of the graph
* `clique_number` (integer) - the clique number of the graph
* `data` (text) - graph data in graph6, sparse6, [auto6](https://github.com/jaanos/gap-graphs/blob/master/auto6.md) or some other format
    - The above formats are distinguished by the first character. If other formats are to be supported, an
additional field specifying the format may be required.
    - The data should give the graph for some canonical labelling. A field determining which labelling has been used will be necessary.
* `diameter` (integer) - the diameter of the graph
    - A special value (infinity or -1) should be used for disconnected graphs.
* `edge_connectivity` (integer) - the edge connectivity of the graph
* `fractional_chromatic_index` (integer) - the fractional chromatic index of the graph
* `girth` (integer) - the girth of the graph
* `is_arc_transitive` (boolean) - true if the graph is arc-transitive
* `is_asteroidal_triple_free` (boolean) - true if the graph has no asteroidal triples
* `is_bipartite` (boolean) - true if the graph is bipartite
* `is_cartesian_product` (boolean) - true if the graph is a cartesian product
* `is_cayley_graph` (boolean) - true if the graph is distance-transitive
* `is_distance_regular` (boolean) - true if the graph is distance-regular
* `is_distance_transitive` (boolean) - true if the graph is distance-transitive
* `is_edge_transitive` (boolean) - true if the graph is edge-transitive
* `is_even_hole_free` (boolean) - true if the graph has no even holes
* `is_forest` (boolean) - true if the graph is a forest
* `is_line_graph` (boolean) - true if the graph is a line graph
* `is_long_antihole_free` (boolean) - true if the graph has no antiholes of size at least 5
* `is_long_hole_free` (boolean) - true if the graph has no holes of size at least 5
* `is_odd_hole_free` (boolean) - true if the graph has no odd holes
* `is_overfull` (boolean) - true if the graph is overfull
* `is_perfect` (boolean) - true if the graph is perfect
* `is_prime` (boolean) - true if the graph is prime
* `is_regular` (boolean) - true if the graph is regular
* `is_split` (boolean) - true if the graph is a split graph
* `is_strongly_regular` (boolean) - true if the graph is strongly regular
* `is_tree` (boolean) - true if the graph is a tree
* `is_triangle_free` (boolean) - true if the graph is triangle-free
* `is_vertex_transitive` (boolean) - true if the graph is vertex-transitive
* `is_weakly_chordal` (boolean) - true if the graph is weakly chordal
* `lovasz_theta` (real) - the Lovász number of the graph
* `maximum_average_degree` (rational) - the average degree of the densest subgraph
* `name` (text) - a common name for the graph
* `odd_girth` (integer) - the odd girth of the graph
* `treewidth` (integer) - the tree-width of the graph
* `vertex_connectivity` (integer) - the vertex connectivity of the graph
* `vertices` (integer) - the order of the graph (i.e., the number of vertices)
    - We avoid the name `order` as it is a keyword in SQL.
