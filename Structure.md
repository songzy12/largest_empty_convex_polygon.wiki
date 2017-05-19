The project structure is organized as follows:

* Doc: all the documentations we wrote about this project.
* Reference: papers, lecture notes, ppts about this topic.
* Test: console unit test code to verify our implementation.

## Src

* main.cpp: the main file

### LECP

* lecp.h: connect the slots with ui parts (QMainWindow)
* paint.h: all the paint events (QWidget)
    * PaintPoint(Point*):
    * PaintEdge(Point*, Point*):
    * PaintMesh(Mesh*):
    * PaintChain(vector<Vertex*>):
* lecp_doc.h: store the points, star polygons, visibility graphs, convex chains
* polygon.h: for a single polygon, implement the three core methods

### DCEL

All the things about DCEL stucture, only used in part 1. (with some variables useful for other 2 parts)

**Note**: lecp.h is where paint.h and lecp_doc.h connected.
