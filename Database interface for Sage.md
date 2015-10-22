* If possible, override Sage graph object. DONE as of d63f71c

## User functions ##

The `graphzoo` package contains all *graphzoo*-related functionality.


```
#!python

from graphzoo.cvt import CVTGraph
g = CVTGraph(n, k)
# This returns a CVTGraph object with cached properties returned from the database

g.is_cayley() # Returns True if g is a Cayley graph and False otherwise.
g.is_spx() # Returns True if g is a split Praeger-Xu graph and False otherwise.
g.girth() # Returns the girth of g from the database - DONE.
```
