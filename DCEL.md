## Mesh

`Reference/DCEL.pdf`: Subsection 5.2

### Variables

* list<Vertex*>
* list<HalfEdge*>
* list<Face*>

### Methods

* AddVertex():
* ConnectVertices():

## Vertex

* halfedge(v)
* point(v)

## HalfEdge

* target(h)
* face(h)
* twin(h)
* next(h)
* prev(h)

## Face

* halfedge(f)