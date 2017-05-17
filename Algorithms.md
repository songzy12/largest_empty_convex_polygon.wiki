There are three main algorithms we used in our project. 
* Angular Sort by Arrangement
* Visible Graph Generation in Star Polygon
* Longest Convex Chain in Visible Graph

We will introduce them one by one.

## Polar Sort

* Reference/12-duality.pdf P31
* Reference/ln11.pdf Subsection 11.2

The Idea is that for a specific point P, the sorted list of all the points to the right of it based on polar angle is equavilent to for the line P in the dual graph, the sorted list of all lines to the bottom of it based on intersection points. That is, if the x coordinate of intersection point is smaller, then the polar angle is smaller. So the problem is converted to how to compute the intersections points of a specific line P against other n lines in time O(n).

We use a large bounding box to contain all the lines. Assume we have constructed the Doubly-Connected-Edge-List for the n existing lines recusively. The initial case is one big rectangle with 4 points and 8 halfedges. We assume the bounding box is large enough so that all the intersection points of the lines and the bounding box all lie on the left or right boundary (rather than top or bottom). Then for a new line P:
    * Find the halfedge that P intersects on the left boundary, suppose the intersection point is `u`.
    * Split that edge based on `u`.
    * Enumerate all the halfedges that in the same face with this edge, find the other intersection `v`.
    * Connect `u` and `v`.
    * Set `u` to be `v`, and continue util we are at the right boundary.
