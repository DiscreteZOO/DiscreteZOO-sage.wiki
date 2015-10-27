Classes in *graphzoo* are used to represent objects containing objects, families, parameters and metadata. Each class may have one or more subclasses. The organization of classes at different levels (PostgreSQL/SQLite database, Sage, ...) should closely follow the model presented here.

The model will be implemented in Scala.

# Guidelines

Each class should have only those properties and methods that are applicable to all (or at least a vast majority) of its members. Properties and methods that are only applicable to a subset of the members should belong to a subclass, an exception being subsets characterized by a single property. All properties should be optional (i.e., a missing value meaning that the value has not been computed). An object may belong to several classes as long as they share a common ancestor.

For instance, a member of the `Graph` class may have a (boolean) property `is_cayley`, but only those graphs for which this property is true may have properties which only make sense for Cayley graphs, such as the underlying group (identified by the second part of the GAP id, as the first part is the order of the graph) and (perhaps optionally) the generating set. The Petersen graph will then be member of both `CVTGraph` and `DistanceRegularGraph` classes (since they descend from `Graph`, of which it is also a member), but will not be a `CayleyGraph`.

# Classes

Classes are given in bulleted lists below, with indented bullets representing subclasses.

## Objects

Any member of a class in this category uniquely represents a discrete object.

* [`Graph`](Class:Graph) - basic graphs
    - [`CVTGraph`](Class/CVTGraph) - cubic vertex-transitive graphs
    - [`CayleyGraph`](Class/CayleyGraph) - Cayley graphs
    - [`DistanceRegularGraph`](Class/DistanceRegularGraph) - strongly regular and distance-regular graphs
    - [`SPXGraph`](Class/SPXGraph) - split Praeger-Xu graphs
* [`Group`](Class/Group) - basic groups

## Families

* [`GraphFamily`](Class/GraphFamily) - families of graphs

## Parameters

Members of this class are parameter sets, which may not uniquely define an object, or may correspond to no object at all.

* [`GraphParameters`](Class/GraphParameters) - a common superclass for parameter sets with a variable number of parameters
    - [`AmplyRegularParameters`](Class/AmplyRegularParameters) - λ and μ for amply regular graphs (including strongly regular and distance-regular graphs)
    - [`ClassicalParameters`](Class/ClassicalParameters) - *b*, α and β for *Q*-polynomial distance-regular graphs with classical parameters
* [`GraphFamilyParameters`](Class/GraphFamilyParameters) - a common superclass for parameter sets with a variable number of parameters
    - similar subclasses as with `GraphParameters`
* [`Eigenvalue`](Class/Eigenvalue) - an eigenvalue of a graph together with its multiplicity
* [`IntersectionNumber`](Class/IntersectionNumber) - the number of vertices at distances *i*, *j* from two vertices at distance *h*, if defined
* [`KreinParameter`](Class/KreinParameter) - Krein parameters of distance-regular graphs
* [`Cosine`](Class/Cosine) - the cosine sequence corresponding to an eigenvalue of a distance-regular graph
* [`QPolynomialOrdering`](Class/QPolynomialOrdering) - a *Q*-polynomial ordering of eigenvalues

## Metadata

* [`GraphAlias`](Class/GraphAlias) - alternate names for graphs
* [`Citation`](Class/Citation) - citations for objects and their properties
* [`Publcation`](Class/Publcation) - articles, books etc. appearing in citations
* [`Commit`](Class/Commit) - commits linking data to contributors