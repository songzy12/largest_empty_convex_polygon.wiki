* lecp: list<Vertex*>
* SortOnPolarAngle: list<Vertex*> -> list<list<Vertex*>>
    * in: The Vertex* list the user has input
    * out: For each Vertex* p, the sorted list of Vertex* to the right of p
* GenerateVisibleGraph: list<Vertex*> -> list<Vertex*>
    * in: A sorted list of Vertex, where index 0 is kernel p, the others are sorted by angle
    * out: The same list of Vertex, with each Vertex the incoming_edges and outgoing_edges set
* GenerateConvexChain: list<Vertex*> -> list<Vertex*>
    * in: A list of Vertex, with the incoming_edges and outgoing_edges set
    * out: the longest convex chain among this list of vertices.