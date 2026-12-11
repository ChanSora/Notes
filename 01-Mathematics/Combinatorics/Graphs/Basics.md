# Basics of Graphs

## Definition: Graph

A *graph* $G=(V,E)$ consists of a nonempty set $V$ of *vertices* (or *nodes*) and a set $E$ of *edges*. Each edge has either one or two vertices associated with it, called its *endpoints*. An edge is said to be *incident to* (or *connect*) its endpoints.

## Definition: Adjacent

Two vertices $u,v$ in an undirected graph $G$ are called *adjacent* (or *neighbors*) in $G$ if there is an edge $e$ between $u$ and $v$. Such an edge $e$ is called *incident* with the vertices $u$ and $v$ and $e$ is said to connect $u$ and $v$.

## Definition: Neighborhood

The set of all neighbors of a vertex $v$ of $G=(V,E)$, denoted by $N(v)$, is called *the neighborhood of $v$*. If $A$ is a subset of $V$, we denote by $N(A)$ the set of all vertices in $G$ that are adjacent to at least one vertex in $A$.

## Definition: Degree

The *degree of a vertex in an undirected graph* is the number of edges incident with it, except that a loop at a vertex contributes two to the degree of that vertex. The degree of the vertex $v$ is denoted by $\deg(v)$.

## Theorem: Handshaking Theorem 

If $G=(V,E)$ is an undirected graph with $m$ edges, then

$$
2m=\sum_{v\in V}\deg(v)
$$

## Theorem: Odd Degree

An undirected graph has an even number of vertices of odd degree.

## Definition: Directed Graph

An *directed graph* $G=(V,E)$ consists of $V$, a nonempty set of vertices, and $E$, a set of directed edges. Each edge is an ordered pair of vertices. The directed edge $(u,v)$ is said to start at $u$ and end at $v$.

## Definition: Vertex of Edge

Let $(u,v)$ be an edge in $G$. Then $u$ is the *initial vertex* of the edge and is *adjacent to $v$* and $v$ is the *terminal vertex* of this edge and is *adjacent from $u$*. The initial and terminal vertices of a loop are the same.

## Definition: In-Out Degree

The *in-degree* of a vertex $v$, denoted by $\deg^{-}(v)$, is the number of edges which terminate at $v$. The *out-degree* of $v$, denoted by $\deg^{+}(v)$, is the number of edges with $v$ as their initial vertex. Note that a loop at a vertex contributes $1$ to both the in-degree and the out-degree of the vertex.

## Theorem: In=Out

Let $G=(V,E)$ be a graph with directed edges. Then

$$
|E|=\sum_{v\in V}\deg^{-}(v)=\sum_{v\in V}\deg^{+}(v)
$$

## Definition: Complete Graph

A *complete graph* on $n$ vertices, denoted by $K_n$, is the simple graph that contains exactly one edge between each pair of distinct vertices.

## Definition: Cycle

A *cycle* $C_n$ for $n\ge 3$ consists of $n$ vertices $v_1,v_2,\ldots,v_n$, and edges $\{v_1,v_2\},\{v_2,v_3\},\ldots,\{v_{n-1},v_n\},\{v_n,v_1\}$.

## Definition: Wheel

A *wheel* $W_n$ is obtained by adding an additional vertex to a cycle $C_n$.

## Definition: Hypercube

An *$n$-dimensional hypercube*, or *$n$-cube*, $Q_n$ is a graph with $2^n$ vertices representing all bit strings of length $n$, where there is an edge between two vertices that differ in exactly one bit position.

## Definition: Bipartite Graph

A simple graph $G$ is *bipartite* if $V$ can be partitioned into two disjoint subsets $V_1$ and $V_2$ such that every edge connects a vertex in $V_1$ and a vertex in $V_2$.

An equivalent definition of a bipartite graph is a graph where it is possible to color the vertices red or blue so that no two adjacent vertices are of the same color.

## Definition: Complete Bipartite Graph

A *complete bipartite graph* $K_{m,n}$ is a graph that has its vertex set partitioned into two subsets $V_1$ of size $m$ and $V_2$ of size $n$ such that there is an edge from every vertex in $V_1$ to every vertex in $V_2$.

