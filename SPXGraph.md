# The `SPXGraph` class

This class represents split Praeger-Xu (SPX) graphs.

The *SPX*(2, *r*, *s*) graph is defined as the graph with vertices (v, n, ±), where *v* ∈ ℤ<sub>2</sub><sup>s</sup> and *n* ∈ ℤ<sub>r</sub>. Adjacency is defined as follows:

* (*v*, *n*, +) ~ (*v*, *n*, −) (*v* ∈ ℤ<sub>2</sub><sup>s</sup>, *n* ∈ ℤ<sub>r</sub>)
* (*xw*, *n*, +) ~ (*wy*, *n*+1, −) (*x*, *y* ∈ ℤ<sub>2</sub>, *w* ∈ ℤ<sub>2</sub><sup>s-1</sup>, *n* ∈ ℤ<sub>r</sub>)

## Properties

* `spx_r` (integer) - the *r* parameter of SPX graphs
* `spx_s` (integer) - the *s* parameter of SPX graphs
