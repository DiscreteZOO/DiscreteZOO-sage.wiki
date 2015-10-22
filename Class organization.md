Classes in *graphzoo* are used to represent objects containing both data and metadata. Each class may have one or more subclasses. The organization of classes at different levels (PostgreSQL/SQLite database, Sage, ...) should closely follow the model presented here.

The model will be implemented in Scala.

# Guidelines

Each class should have only those properties and methods that are applicable to all (or at least a vast majority) of its members. Properties and methods that are only applicable to a subset of the members should belong to a subclass. All properties should be optional (i.e., a missing value meaning that the value has not been computed).

For instance, a member of the `Graph` class may have a (boolean) property `is_cayley`, but only those graphs for which this property is true may have properties which only make sense for Cayley graphs, such as the underlying group (identified by the second part of the GAP id, as the first part is the order of the graph) and (perhaps optionally) the generating set.