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
* UI: deal with user input, output
* DCEL: all the things about DCEL structure
* LECP: all the things about the three algorithms

