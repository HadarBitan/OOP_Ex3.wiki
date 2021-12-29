## Load From Json
**`<def load_from_json(self, file_name: str) -> bool>`**

We used this function to load our graph.this function will return True if the load happened, 
and False if the load process didn't worked.

## Save From Jason
**`<def save_to_json(self, file_name: str) -> bool>`**

We used this function to save our graph.this function will return True if the save happened,
 and False if the load process didn't worked.

## Shortest Path
**`<def shortest_path(self, id1: int, id2: int) -> (float, list)>`**

This function gets two ID numbers (each ID is 'key' to node in the graph), and returns Tuple:
   +  the first argument is the total weight of the path.
   +  the second argument is the list of IDs the shortest path is going through.

in order to calculate the shortest path between two given edges on the graph, we used dijkstra's algorithm.
  for info about this specific algorithm please visit: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.

## Center Point
**`<def centerPoint(self) -> (int, float):>`**

This function finds the node that has the shortest distance to it's farthest node. 

**return:** The nodes id, min-maximum distance.


## Is Connected
**`<def isConnected(self) -> bool:>`**

This function checks if the graph is connect i.e checks if there is a path between every node to the all the other nodes
(in this specific function we used the Dijkstra algorithm on every node, the running time came out really big and it takes a long time to run it,an more ideal idea is to use the DFS/BFS algorithms to check this but we didnt make it and the Dijkstra algorithm was an algorithm that worked on a small graph)

## TSP
**`<def TSP(self, node_lst: List[int]) -> (List[int], float):>`**

This function gets a list of cities and return a new one with the smallest pathcontaining all the cities in the original list. 
















