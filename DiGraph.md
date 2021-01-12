
class DiGraph:
This class implement the GraphInterface, 
The class represents a graph consisting of vertices and edges
The graph is realized using 3 dictionaries
The first represents the graph and its vertices
The second contains the dictionary inside which are all the edges represented by the vertex of the source
And the third also contains a dictionary containing within it all the edges represented by the vertex of the dest
The graph also count the number of the edges and the number of the mc.

def v_size(self) -> int:
	Returns the number of vertices in this graph
	the len of the graph dictionary
def e_size(self) -> int:
	Returns the number of edges in this graph
def get_all_v(self) -> dict:
	return a dictionary of all the nodes in the Graph (the graph dictionary)
def all_in_edges_of_node(self, id1: int) -> dict:
	return a dictionary of all the nodes connected to (into) node_id (node id is the dest
	(return the the "dest_dict" that contains dictionaries- 
	and Returns the dictionary that belongs to the node id that centers all the edges and vertices that connect to it
def all_out_edges_of_node(self, id1: int) -> dict:
	return a dictionary of all the nodes that node id connect to them (node id is the src)
	(return the the "src_dict" that contains dictionaries- 
	and Returns the dictionary that belongs to the node id that centers all the edges and vertices that he connect to them
def get_mc(self) -> int:
	Returns the current version of this graph,
        	on every change in the graph state - the MC should be increased
def add_edge(self, id1: int, id2: int, weight: float) -> bool:
	Adds an edge to the graph.
        	 id1: The start node of the edge
        	 id2: The end node of the edge
       	 weight: The weight of the edge
      	 True if the edge was added successfully, False o.w.
	This action creates a edge between two vertices and determines a positive weight  - 
	the action is performed by adding the dest vertex and the edge to the src's ('src_dict")dictionary (Of the source)
	And the vertex of the source and edge are added to the dest's ("dest_dict") 'dictionary (of the dest)
def add_node(self, node_id: int, pos: tuple = None) -> bool:
	Adds a node to the graph.
       	node_id: The node ID
       	pos: The position of the node
   	True if the node was added successfully, False o.w.
	This action creates a node in the graph, by adding a new NodeData to the graph dictionary
	and after we create the node we create is src and dest dictionaries inside src and dict dictionaries Respectively
def remove_node(self, node_id: int) -> bool:
 	Removes a node from the graph.
       	node_id: The node ID
      	True if the node was removed successfully, False o.w.
	remove the node from the graph and remove all the edges that connect to him
	that means we check all the nodes he connect to them and all the nodes that connect to him
	and update theres src and dest dictionaries Respectively
def remove_edge(self, node_id1: int, node_id2: int) -> bool:
	Removes an edge from the graph.
        	node_id1: The start node of the edge
       	node_id2: The end node of the edge
      	True if the edge was removed successfully, False o.w.
	remove a edge from the graph and update node1 and node2 src and dest dictionaries
def get_node(self, node_id) -> NodeData:
	return the NodeData According to his node id
	this function will help us in plot function in GraphAlgo