class GraphAlgo:
This class implement the GraphAlgoInterface,
this class use the DiGraph class and help us active some Algorithms for use on the graph

def get_graph(self) -> GraphInterface:
	return the directed graph on which the algorithm works on
def load_from_json(self, file_name: str) -> bool:
	Loads a graph from a json file.
      	file_name: The path to the json file
       	True if the loading was successful, False o.w.
	load and open json file According to the specific format we received in the data folder
	so we can work and use the loaded graph
def save_to_json(self, file_name: str) -> bool:
	Saves the graph in JSON format to a file
      	file_name: The path to the out file
     	True if the save was successful, False o.w.
	save to json file According to the specific format we received in the data folder
def shortest_path(self, id1: int, id2: int) -> (float, list)
	Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm
         	id1: The start node id
            	id2: The end node id
         	Return The distance of the path, a list of the nodes ids that the path goes through
	In this function we find the shortest trajectory between two vertices in a graph.
	We will do this by setting the weight of all vertices to be max value, then we will update the weight of the src to be 0,
 	we will create a priority queue first we will put the src queue and then we will put the neighbors of the same vertex into the priority queue
 	and change the weight of the side we reached Only if our weight + the side we built is smaller than the weight of the same side we are going to. 
	Finally the weight of the dest is the shortest way between the src and the dest.
	After this we will return a list of the shortest way, we will do this by going over the neighbors of the dest by comparisons, we will check who gave me my weight,
 	meaning my route came from there, and we will add to the list we created
def connected_component(self, id1: int) -> list:
	Finds the Strongly Connected Component(SCC) that node id1 is a part of.
        	 id1: The node id
        	Return The list of nodes in the SCC
	We find the binding element of a particular vertex.
	A binding component is all the vertices I can reach and they too can reach me.
	We will set the whole tag of the vertices to be -1 then
	We will go through all the neighbors of the given vertex, and from there we will go to its neighbors and then to the neighbors of the neighbors, etc.
 	Every time we reach a certain vertex we will change its tag to 0, so we know not to go back to it again.
	After this we will perform this operation for all the vertices that enter me and we will put all the vertices in the list.
	We will cut between the two lists (vertices that are in the two lists) and put them in a new list and return this list.
def connected_components(self) -> List[list]:
	Finds all the Strongly Connected Component(SCC) in the graph.
        	Return The list all SCC
	We will perform connected_component on the whole graph.
	We will send to a function a cone ... a certain vertex from the graph and we will find its binding element and we will add to the list, 
	we will check which vertices in this binding element and we will remove them from the list of all the vertices.
	And we will proceed to the next vertex, which is not the element of the previous binding. 
	We will do this again and again until we go over the whole graph. 
	We return a list of lists so that the large list holds all the binding elements.
def plot_graph(self) -> None:
	Plots the graph.
        	If the nodes have a position, the nodes will be placed there.
        	Otherwise, they will be placed in a random but elegant manner
	this function uses matplotlib functions