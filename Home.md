# QuadTree<T>

Generic implementation of a QuadTree. Useful for quick spatial lookups. Stores elements in quadrants, further splitting when quadrants fill to a configurable threshold.

![QuadTree](https://raw.githubusercontent.com/Jeyzuz/jey-collections/master/wiki/images/quadtree-1.png)
![QuadTree](https://raw.githubusercontent.com/Jeyzuz/jey-collections/master/wiki/images/quadtree-2.png)

Includes a ShapeRenderer demo which highlights how the lookups work. Currently there are 3 retrieval modes:

1) Get without neighbors
get(float x, float y, boolean checkNeighbors)
Quickest lookup. Goes to the quadrant containing coordinates, then gets the closest element. Quadrant checked and element found in green in screenshot.

2) Get region
get(Rectangle bounds)
Checks all regions that overlap with bounds, then gets the closest element.

3) Get with neighbors
get(float x, float y, boolean checkNeighbors)
Slower but more accurate point lookup. Gets the quadrant containing coordinates, then does a region search on a padded bounds based on the found quadrant. Padded region, regions searched, and element found in green in screenshot. Note that the element found with/without neighbors can be different when close to a boundary.