* If possible, override Sage graph object.

## User functions ##

Let `db` be the database object.


```
#!python

g = db.cubic_vt_graph(n,k)
# This returns a Graph object

g.is_cayley() # Returns True if g is a Cayley graph and False otherwise.
g.is_spx() # Returns True if g is a split Praeger-Xu graph and False otherwise.
g.girth() # Returns the girth of g from the database.
```
