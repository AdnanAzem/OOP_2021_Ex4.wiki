<h3>GeoLocaionAlgo:</h3>
GeoLocaionAlgo implemants GeoLocaion interface represent an 3D point

<hr>
<h3>EdgeDataAlgo:</h3>
EdgeDataAlgo implemants EdgeData interface<br>
  methods:
  <ul>
    <li>constructor</li>
    <li>getters </li>
    <li>setters </li>
    <li>soure node</li>
    <li>dest node</li>
    <li>edge weight</li>
    <li>info</li>
    <li>tag</li>
  </ul>

<hr>
<h3>NodeDataAlgo:</h3>
NodeDataAlgo implemants NodeData interface represents the set of operations applicable on a node (vertex) in an directional and weighted graph.<br>
methods:
  <ul>
    <li>constructor</li>
    <li>getters </li>
    <li>setters </li>
    <li>key</li>
    <li>Geolocation </li>
    <li>weight </li>
    <li>tag</li>
    <li>info</li>
    <li>compareto - compere nodes weight used in Dijkstra method (algorithms)</li>
  </ul>

<hr>
<h3>DirectedWeightedGraphAlgo:</h3>
DirectedWeightedGraphAlgo implemants DirectedWeightedGraph interface  <br>
methods: 
  <ul>
	<li>constructor</li>
	<li>getNode: returns the node data by the node id</li>
	<li>getEdge: returns the data of the edge (src,dest)</li>
	<li>addNode: adds a new node to the graph with the given node data</li>
	<li>connect: connects an edge with weight w between node src to node dest</li>
	<li>getV: returns a pointer (shallow copy) for the collection representing
	all the nodes in the graph.</li>
	<li>getE: returns a pointer (shallow copy) for the collection representing
	all the edges getting out of the given node</li>
	<li>removeNode: deletes the node from the graph and removes
	all edges which starts or ends at this node. </li>
	<li>removeEdge: deletes the edge from the graph</li>
	<li>nodeSize: returns the number of vertices (nodes) in the graph</li>
	<li>edgeSize: returns the number of edges</li>
	<li>getMC: returns the Mode Count - for testing changes in the graph.</li>
  </ul>

<hr>
<h3>DirectedWeightedGraphAlgorithms:</h3>
DirectedWeightedGraphAlgorithms This interface represents a Directed (positive) Weighted Graph Theory Algorithms.
methods: 
  <ul>
	<li>init: init the graph on which this set of algorithms operates on.</li>
	<li>getGraph: return the underlying graph of which this class works. </li>
	<li>copy: compute a deep copy of this weighted graph.</li>
	<li>isConnected: returns true if and only if there is a valid path from
	each node to each other node by using bfs algorithm.</li>
	<li>shortestPath: returns the the shortest path between src to dest
	as an ordered List of nodes by using dijkstra algorithm</li>
	<li>shortestPathDist: returns the length of the shortest path between src to dest</li>
	<li>save: save the graph to the given file name in JSON format</li>
	<li>load: load a graph to this graph algorithm by JSON format</li>
  </ul>

<hr>
<h3>GFrame:</h3>
a GFrame class that draws the game element, they could be presented to the user . as shown in the image the graph is represented by the blue nodes and their edges on which the agents (red orbs) are moving on and the Pokémon (yellow and green orbs). there is a count down (minutes : seconds) to the end of the game, the current game level and scores of each individual agent and combined score. the frame is feed information by the Ex2 class and adjust the image accordingly. the frame window is also resizable. the frame utilizes a conversion algorithm to have the graph to always fit inside the frame .

<hr>
<h3>CL_Agent:</h3>
This class define an agent for the game.<br>
fields:
  <ul>
    <li>_id : Represent agent id</li>
    <li>_pos : Represent agent possition</li>
    <li>_speed : Represent agent speed</li>
    <li>_curr_edge : Represent the current edge</li>
    <li>_curr_node : Represent the current node</li>
    <li>_gg : Represent a graph</li>
    <li>_value : Represent agent value</li>
    <li>_curr_fruit : Represent a pokemon</li>
  </ul>
methods:
  <ul>
    <li>constructor</li>
    <li>getters </li>
    <li>setters </li>
    <li>update</li>
    <li>isMoving</li>
    <li>toString</li>
  </ul>

<hr>
<h3>CL_Pokemon:</h3>
This class define a Pokémon in the game.<br>
fields:
  <ul>
    <li>_edge : Represent an edge</li>
    <li>_value : Represent a pokemon value</li>
    <li>_type : Represent a pokemon type</li>
    <li>_pos : Represent a pokemon possition</li>
    <li>min_dist : Represent the minimum ditini</li>
    <li>min_ro</li>
    <li>isClear</li>
  </ul>

methods:
  <ul>
    <li>constructor</li>
    <li>getters </li>
    <li>setters </li>
    <li>toString</li>
  </ul>

<hr>
<h3>Client:</h3>
The client class is responsible for the connection between the player and the server and give to the user all the information about the stage of the game (type of graph, the information about the agents and Pokémon's, the time of the stage etc..).

This class has provided to us by our professor.

<hr>
<h3>Student Code</h3>
although its mainly a utility class to launch the game, in the initialization of the game, the class searches where to place the agents far apart and right next to a Pokémon to reduce movement distance.<br>
methods:
<ul>
<li>moveAgants : function to move the agents in the graph</li>
<li>path : function to find the shortest path from the agent to pokemons</li>
<li>init : function to start the game</li>
<li>loadGraph : function to load the graph</li>
</ul>






