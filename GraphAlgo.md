# GraphAlgo
The GraphAlgo class contains all the main algorithms we use in this project. There are two main algorithms: Dijkstra's algorithm and the Breadth-first search algorithm 

## Dijkstra's algorithm
Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph, which may represent, for example, road networks. It was conceived by computer scientist Edsger W. Dijkstra in 1956
we use this algorithm in the shortest_path function
<p><a href="https://commons.wikimedia.org/wiki/File:Dijkstra_Animation.gif#/media/File:Dijkstra_Animation.gif"><img src="https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif" alt="Dijkstra Animation.gif">

## Breadth-first search algorithm
Breadth-first search (BFS) is an algorithm for traversing or searching tree or graph data structures. It starts at the tree root (or a random node in the graph) and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level.
we use this algorithm for both the connected_component and connected_components functions
<p><a href="https://commons.wikimedia.org/wiki/File:Animated_BFS.gif#/media/File:Animated_BFS.gif"><img src="https://upload.wikimedia.org/wikipedia/commons/4/46/Animated_BFS.gif" alt="Animated BFS.gif">


## Strongly Connected Components
A directed graph is called strongly connected if there is a path in each direction between each pair of vertices of the graph. That is, a path exists from the first vertex in the pair to the second, and another path exists from the second vertex to the first.

![](https://upload.wikimedia.org/wikipedia/commons/6/60/Tarjan%27s_Algorithm_Animation.gif)

### Functions
in the GraphAlgo class, there are a few *main functions:
 * shortest_path_dist(node 1, node 2) - using Dijkstra's algorithm returns the shortest distance ( weight) between the two nodes.
 * shortest_path(node 1, node2) - using the shortest_path_dist this function returns the shortest path between node 1 and node 2 and also returns a list containing the path itself.
 * bfs(node id) - this function returns a list and a dictionary of all the strongly connected components in the node_id is a part of.
 * connected_component(node_id) - uses the bfs algorithm to return a list of all the strongly connected components of node_id.
 * connected_components() - returns a list of all the Strongly connected components in the graph.
 * load_from_json(file name) - loads data from a json file to the graph thus creating a GraphAlgo.
 * save_to_json() - saves the current state of the graph to a json file.

 
