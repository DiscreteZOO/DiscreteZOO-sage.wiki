## Version notes ##

* Sage graph object overridden as of [d63f71c](https://bitbucket.org/katjabercic/graphzoo/commits/d63f71c27954b60dd702d8df5fa065acf825bad8).

## Setup ##

* Copy folder `graphzoo` into the working folder.
* `data/example.s6` contains first eight CVT graphs in `sparse6` format.
* Upon import, the graphs are stored in a SQLite file `.graphzoo/graphzoo.db` in the home directory.

```
#!python
import graphzoo
graphzoo.cvt.import_cvt("data/example.s6")
```

* It is possible to import only selected functions.

```
#!python
from graphzoo.cvt import CVTGraph # import only the CVTGraph constructor.
G = CVTGraph(10, 3)
```

## User functions ##

The `graphzoo` package contains all *graphzoo*-related functionality.

### Constructors ###

`graphzoo.cvt.CVTGraph()` accepts parameters `n` and `k` and returns the graph of order `n` and index `k` in the CVT census.

### Examples ###

```
#!python

from graphzoo.cvt import CVTGraph

G = graphzoo.cvt.CVTGraph(10, 3) # Petersen graph
# This returns a CVTGraph object with cached properties returned from the database
G.is_isomorphic(graphs.PetersenGraph()) # True
G.girth() # Returns the girth of G from the database.
```

## TODO ##

```
#!python
g.is_cayley() # Returns True if g is a Cayley graph and False otherwise.
g.is_spx() # Returns True if g is a split Praeger-Xu graph and False otherwise.
```