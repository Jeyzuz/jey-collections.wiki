# #QuadTree<T>#

## Generic implementation of a QuadTree. Quick spatial lookup.

Usage:

//create a new tree with specified position, width, and height
tree = new QuadTree<String>(0, 0, 100, 100);

//fill some data
tree.add(0, 0, "test1");
tree.add(15, 15, "test2");
tree.add(30, 30, "test3");

//quick lookup ignoring neighbors