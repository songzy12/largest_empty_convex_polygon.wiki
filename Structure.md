The project structure is organized as follows:

* Doc: all the documentations we wrote about this project.
* Reference: papers, lecture notes, ppts about this topic.
* Test: console unit test code to verify our implementation.

## src

* main.cpp: the main file

* lecp.h: connect the slots with ui parts (QMainWindow)
* paint.h: all the paint events (QWidget)
    * PaintPoint(Point*):
    * PaintEdge(Point*, Point*):
    * PaintMesh(Mesh*):
    * PaintChain(vector<Vertex*>):
* lecp_doc.h: store the polygon, visibility graphs, convex chains
* polygon.h: the user side polygon

**Note**: lecp.h is where paint.h and lecp_doc.h connected.
  
* UI: deal with user input, output
* DCEL: all the things about DCEL structure
* LECP: all the things about the three algorithms

