# DiGraph
This function represents a weighted directional graph.
Weighted directional graphs are made up of nodes and edges. Each DiGraph has a few main variables that store the needed information in order for the functions to work. The variables are:
 * node_size - keeps track of the number of nodes in the graph.
 * edge_size - keeps track of the number of edges in the graph.
 * mc_counter - keeps track of the number of actions that affect the graph
 * nodes - a dictionary that stores the node key and NodeData 
 * edges - a nested dictionary that stores the source node in the first level and that destination node paired with the weight on the second level
 * opposite_edges - a nested dictionary that stores all the edges in reverse order from destination to source

 In this class, we have many functions
such as and not limited to:
 
 * add_node(node id, position ) - adds a node to the DiGraph and stores the position in the NodeData
 * remove_node(node id) - removes a node and all the connections from and to that node from the DiGraph
 * add_edge(node source, node destination, weight) - stores the information in edges and in opposite_edges 
 * remove_edge(node source,node destination) - removes a node from edges and opposite_edges
 * get_all_v() - returns a dictionary of all the nodes in the DiGraph
 * all_out_edges_of_node( node id ) - returns  a dictionary containing all the nodes to which "node id" is connected and the respected weights of those connections 
 * all_in_edges - returns  a dictionary containing all the nodes to which "node id" connects to and the respected weights of those connections  
 * e_size() - returns the edge_size count
 * v_size() - returns the node_size count
