## Version notes ##

* Sage graph object overridden as of [d63f71c](https://github.com/DiscreteZOO/DiscreteZOO-sage/commit/d63f71c27954b60dd702d8df5fa065acf825bad8).

## Setup ##

* Copy folder `discretezoo` into the working folder.
* `data/example.s6` contains first eight CVT graphs in `sparse6` format.
* Upon import, the graphs are stored in a SQLite file `.discretezoo/discretezoo.db` in the home directory.
    - A database containing all CVT graphs of order at most 1280 is available for [download](http://baza.fmf.uni-lj.si/discretezoo.db).

```sage
import discretezoo
discretezoo.entities.cvt.import_cvt("data/example.s6") # to import the sample data
discretezoo.DEFAULT_DB.importDB("/path/to/discretezoo.db") # to import the downloaded database
```

* It is possible to import only selected functions and objects.

```sage
from discretezoo.entities.cvt import CVTGraph # import only the CVTGraph constructor.
G = CVTGraph(10, 3)
```

## User functions ##

The `discretezoo` package contains all *DiscreteZOO*-related functionality.

### Constructors ###

`discretezoo.cvt.CVTGraph()` accepts parameters `n` and `k` and returns the graph of order `n` and index `k` in the CVT census.

### Querying ###

For each data class there is an object `info` in the same module which provides the following functions (as of [3ae245b](https://github.com/DiscreteZOO/DiscreteZOO-sage/commit/3ae245b3c0037b72ca39ddc46809aa1b58f61bc8)):

* `count(groupby = [], ...)` - Returns the number of objects in the database matching the criteria. If a property name (or a list or set of them) is given for the `groupby` argument, counting is done for each value of the specified properties.

* `all(orderby = [], limit = None, offset = None, ...)` - Returns a generator returning all objects in the database matching the criteria, sorted by the values of the properties specified in the `orderby` argument with an optional offset. Sorting order for each property can be specified by passing a tuple of the form `(prop, bool)` as an element of `orderby`, where `prop` is the name of the property and `bool` is a boolean value specifying the sort order (`True` for ascending, `False` for descending).

* `one(orderby = [], offset = None, ...)` - Returns the first object matching the specified criteria. `orderby` and `offset` work as above.

* `props(orderby = [], limit = None, offset = None, ...)` - Returns a generator returning data on all objects in the database matching the criteria as a dictionary. `orderby`, `limit` and `offset` work as above.

The criteria can be specified either as a `key = value` parameter, or as an expression of type `discretezoo.query.Expression`. These can be constructed from one such expression using usual arithmetic operators and comparisons with other expressions or raw values (where strings are taken to be column names, and numbers are taken for their value). `discretezoo.C` and `discretezoo.V` are provided as aliases of `discretezoo.query.Column` and `discretezoo.query.Value`.

### Examples ###

```sage
from discretezoo.entities.cvt import CVTGraph

G = CVTGraph(10, 3) # Petersen graph
# This returns a CVTGraph object with cached properties returned from the database
G.is_isomorphic(graphs.PetersenGraph()) # True
G.girth() # Returns the girth of G from the database.
G.is_cayley() # Returns whether G is a Cayley graph

from discretezoo.entities.cvt import info # The object providing query methods
from discretezoo.entities.cvt.fields import * # The fields relevant for CVT graphs
from discretezoo.db.query import * # Additional objects useful for querying

info.count() # The number of CVT graphs in the database
info.count(diameter == 5) # The number of CVT graphs with diameter 5
info.count(diameter == 5, girth == 7) # The number of CVT graphs with diameter 5 and girth 7
info.count(diameter == 5, groupby = girth) # The number of CVT graphs with diameter 5 broken down by girth
info.count(groupby = [girth, diameter]) # The number of CVT graphs for each (girth, diameter) pair
info.count(order < 500) # The number of CVT graphs of order less than 500
info.count(V(500) > order) # Same as above - note that an Expression must appear on the left side of a comparison!
info.count(girth + diameter == 10) # The number of CVT graphs whose girth and diameter sum to 10
info.count((girth == 8) | (diameter == 10)) # The number of CVT graphs with girth 8 or diameter 10 - note that | has high precedence, so parentheses must be used
info.count((girth == 8) | ((diameter == 10) & (order < 100))) # In nested expressions, & should be used for conjunction

gen = info.all(girth == 5, orderby = order) # CVT graphs with girth 5 ordered by their order
G1 = next(gen) # CVT(10, 3) = Petersen graph
G2 = next(gen) # CVT(20, 6) = Dodecahedron
G3 = next(gen) # CVT(30, 10)
F1, F2 = info.all(girth + diameter == order) # both CVT graphs with the order equal to the sum of girth and diameter

# The list of all CVT graphs of diameter 6, sorted first by descending girth and then by ascending order
L = list(info.all(diameter == 6, orderby = [Desc(girth), Asc(order)]))

H1 = info.one(order = 288, orderby = Desc(girth)) # A CVT graph of order 288 with largest girth
H2 = info.one(order = 288, orderby = Desc(girth), offset = 1) # A second such graph
H3 = info.one(girth >= 6, diameter == 4) # A graph with girth at least 6 and diameter 4

L = list(info.props(~is_cayley, girth == 13)) # the data on non-Cayley CVT graphs with girth 13
H = CVTGraph(L[0]) # constructing a graph from the data

from discretezoo import info # discretezoo.info is an alias for discretezoo.entities.zoograph.info
info.count() # The number of all graphs in the database
```
