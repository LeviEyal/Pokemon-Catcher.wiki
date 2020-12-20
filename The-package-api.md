
# **********************************_functions implements_**********************************”

## *********_NodeData classs function:_*********


The first class is called "NodeData Class".
This class represents the individual Vertex and all its connectors by implementing the interface "node_data" in the code "NodeInfo".
In this class we will perform the following steps:

    /**
     * constructor - create new node
     * */
    public NodeData();
    
    /**
     * constructor - create new node
     * @param key - the key of the node
     * */
    public NodeData(int key);
    
    /**
     * constructor - create new node
     * @param key - the key of the node
     * @param tag - the tag of the node
     * @param info - the info of the node
     * @param location - the location of the node
     * @param weight - the weight of the node
     * */
    public NodeData(int key, int tag, String info, geo_location location, double weight);
    
    /**
     * constructor - create new node
     * @param key - the key of the node
     * @param location - the location of the node
     * */
    public NodeData(int key, geo_location location);
    
    /**
     * constructor - create new node
     * @param o - the object data of the node
     * */
    public NodeData(node_data o);

    /**
     * Returns the key (id) associated with this node.
     * @return key - the Location of the node
     */
    @Override
    public int getKey();

    /**
     * Returns the location of this node, if
     * @return location - the location of the node
     */
    @Override
    public geo_location getLocation();

    /**
     * Allows changing this node's location.
     * @param p - new location (position) of this node.
     */
    @Override
    public void setLocation(geo_location p);

    /**
     * Returns the weight associated with this node.
     * @return weight - the Weight of the node
     */
    @Override
    public double getWeight();

    /**
     * Allows changing this node's weight.
     * @param w - the new weight
     */
    @Override
    public void setWeight(double w);

    /**
     * Returns the remark (meta data) associated with this node.
     * @return info - of the node.
     */
    @Override
    public String getInfo();

    /**
     * Allows changing the remark (meta data) associated with this node.
     * @param s - the info of the node
     */
    @Override
    public void setInfo(String s);

    /**
     * Temporal data (aka color: e,g, white, gray, black)
     * which can be used be algorithms
     * @return tag - the tag of the node
     */
    @Override
    public int getTag();

    /**
     * Allows setting the "tag" value for temporal marking an node - common
     * practice for marking by algorithms.
     * @param t - the new value of the tag
     */
    @Override
    public void setTag(int t);

    /**
     * return String of the data by the node
     * @return s - string of the node.
     */
    @Override
    public String toString();
    
    
## *********_DWGraph_DS classs function:_*********
    
The second class is called "_DWGraph_DS Class".
This class represents all Vertexes which are what make our graph.
This graph is called a "directed graph".
This class creates a graph from each vertex (node) by implementing the interface "directed_weighted_graph"
in the code "DWGraph_DS" to create the graph itself.
In this class we will perform the following steps:

        
        /**
         * constructor for WGraph_DS to create a new empty hashMap(Vertex) for the graph
         */
        public DWGraph_DS();
        
        /**
         * Compute a deep copy of this weighted graph.
         * we run first to add the Vertex from the graph
         * then we run by the graph and the list of the Neighbors to connect the nodes
         * @param other - the object of the graph
         */
        public DWGraph_DS(directed_weighted_graph other);
    
        /**
         * returns the node_data by the node_id,
         * @param key - the node_id.
         * @return the node_data by the node_id, null if none.
         */
        @Override
        public node_data getNode(int key);
    
    
        /**
         * return true iff (if and only if) there is an edge between node1 and node2
         * Note: this method run in O(1) time.
         * check if has two Vertex in the graph by src && dest
         * check if has two Vertex in the edge by src && dest
         * if the two nodes are exist we check if to src has neighbor to dest && to dest has neighbor src
         * @param src key
         * @param dest key
         * @return true if are they neighbors from both sides, false if they don't have
         */
        public boolean hasEdge(int src, int dest);
        /**
         * returns the data of the edge (src,dest), null if none.
         * Note: this method run in O(1) time.
         * @param src - start node.
         * @param dest - end node.
         * @return e - return the edge between src to dest.
         */
        @Override
        public edge_data getEdge(int src, int dest);
        /**
         * adds a new node to the graph with the given node_data.
         * Note: this method run in O(1) time.
         * @param n - new node.
         */
        @Override
        public void addNode(node_data n);
    
        /**
         * Connects an edge with weight w between node src to node dest.
         * * Note: this method run in O(1) time.
         * @param src - the source of the edge.
         * @param dest - the destination of the edge.
         * @param w - positive weight representing the cost (aka time, price, etc) between src-->dest.
         */
        @Override
        public void connect(int src, int dest, double w);
    
        /**
         * This method returns a pointer (shallow copy) for the
         * collection representing all the nodes in the graph.
         * Note: this method run in O(1) time.
         * @return Collection<node_data> - all the vertex in the graph.
         */
        @Override
        public Collection<node_data> getV();
    
    
        /**
         * This method returns a pointer (shallow copy) for the
         * collection representing all the edges getting out of
         * the given node (all the edges starting (source) at the given node).
         * Note: this method run in O(k) time, k being the collection size.
         * @param node_id - id of the node.
         * @return Collection<edge_data> - all the Neighbors by node id.
         */
        @Override
        public Collection<edge_data> getE(int node_id);
    
        /**
         * Deletes the node (with the given ID) from the graph -
         * and removes all edges which start or end at this node.
         * This method runs in O(k), V.degree=k, as all the edges are removed.
         * @param key - of the node.
         * @return node - the data of the removed node (null if none).
         */
        @Override
        public node_data removeNode(int key);
    
        /**
         * Deletes the edge from the graph,
         * Note: this method run in O(1) time.
         * @param src - id of src node.
         * @param dest - id of dest node.
         * @return the data of the removed edge (null if none).
         */
        @Override
        public edge_data removeEdge(int src, int dest);
    
        /**
         * Returns the number of vertices (nodes) in the graph.
         * Note: this method run in O(1) time.
         * @return nodeSize - the number of the vertex in the graph.
         */
        @Override
        public int nodeSize();
    
        /**
         * Returns the number of edges (assume directional graph).
         * Note: this method run in O(1) time.
         * @return edgeSize - the number of the edges in the graph.
         */
        @Override
        public int edgeSize();
    
        /**
         * Returns the Mode Count - for testing changes in the graph.s
         * @return mc - The amount of changes in the graph.
         */
        @Override
        public int getMC();
    
        /**
         * Returns a string representation of this graph as an adjacency list.
         * @return s - a string representation this graph
         */
        @Override
        public String toString();
    

## *********_DWGraph_Algo class function:_*********


The third class is called "DWGraph_Algo Class".
This class executes algorithmic operations on graphs that were created by "DWGraph_Algo" (ONLY directed graphs).
We implement the interface "dw_graph_algorithms" in the code "DWGraph_Algo" to perform algorithmic operations on different graphs.
In this class we will perform the following steps:

    /**
     * Init the graph on which this set of algorithms operates.
     * @param g  - another graph to initialize.
     */
    @Override
    public void init(directed_weighted_graph g);

    /**
     * Return the underlying graph of which this class works.
     * @return g - the graph in the class.
     */
    @Override
    public directed_weighted_graph getGraph();

    /**
     * Compute a deep copy of this weighted graph.
     * @return g - deep copy of the graph.
     */
    @Override
    public directed_weighted_graph copy();

    /**
     * Returns true if and only if (iff) there is a valid path from each node to each other node.
     * NOTE: assume directional graph (all n*(n-1) ordered pairs).
     * is connected : in a given graph if the size of vertexes is equal to 0/1 that means
     * there is an edge between each and every vertex to another
     * (in case size=1 the vertex is connected to itself by definition).
     * otherwise the Dijkstra's algorithm We created an inverted graph and tested it on both types of graphs from the same vertex
     * after that we run by all the vertex and if we get that the tag equals 0 return false
     * else return true
     * we use an auxiliary function
     * @return true - if there is a valid path from each node to each other node, false if isn't
     */
    @Override
    public boolean isConnected();


    /**
     * Returns true if and only if (iff) there is a valid path from each node to each other node.
     * auxiliary function used with bfs
     * @param g - the graph.
     * @param v - some node from the graph.
     * @return true - if is connected, false if isn't.
     */
    private boolean isConnected(directed_weighted_graph g, node_data v);


    /**
     * Returns true if and only if (iff) there is a valid path from each node to each other node.
     * auxiliary function used with bfs
     * @param g - the graph.
     * @param node - some node from the graph.
     */
    private void BFS(node_data node,directed_weighted_graph g);

    /**
     * Sets al nodes' tags value to a given integer number t
     * @param t  - some int to initialize all the tags in the graph.
     */
    private void setAllTags(double t);
    
    /**
     * returns the length of the shortest path between src to dest
     * if the source node is null or the destination node is null return -1
     * if src equal to dest and the vertex in the graph the length of the path is 0
     * else we check if the two nodes exist in the graph
     * in case they exist in the graph we run by Dijkstra's and update the tag in the length of the path
     * from the source node to the destination node
     * @param src - start node.
     * @param dest - end (target) node.
     * @return w - the sum of the Weight by the path from src to dest.
     */
    @Override
    public double shortestPathDist(int src, int dest);

    /**
     * returns the the shortest path between src to dest - as an ordered List of nodes:
     * src--> n1-->n2-->...dest
     * see: https://en.wikipedia.org/wiki/Shortest_path_problem
     * Note if no such path --> returns null;
     * create a new list object
     * if the shortestPathDist function return -1 we return null
     * if the shortestPathDist function return 0 we return list we one node
     * we check if the two nodes exist in the graph,
     * in case they exist we explore the graph by Dijkstra's and update the tag in the length of the path
     * from source node to the destination node
     * @param src - start node.
     * @param dest - end (target) node.
     * @return list - the list of the vertex from src to dest.
     */
    @Override
    public List<node_data> shortestPath(int src, int dest);

    /**
     * Saves this weighted (directed) graph to the given
     * file name - in JSON format
     * @param file_name - the file name (may include a relative path).
     * @return true - iff the file was successfully saved, false if isn't/
     */
    @Override
    public boolean save(String file_name);

    /**
     * This method loads a graph to this graph algorithm.
     * if the file was successfully loaded - the underlying graph
     * of this class will be changed (to the loaded one), in case the
     * graph was not loaded the original graph should remain "as is".
     * @param file - file name of JSON file
     * @return true - if the graph was successfully loaded, false if isn't/
     */
    @Override
    public boolean load(String file);


    /**
     * function that creates an inverse graph from the established graph
     * @return g - inverse graph
     */
    private directed_weighted_graph createInvertedGraph();

    /**
     * Comparator - return 1 if the tag of node1 small then the tag of node2,
     * return -1 if the tag of node1 big then the tag of node2
     * return 0 if the tag of node1 equal to tag of node2
     */
    class NodesComparator implements Comparator<node_data>;
    
    

## *********_EdgeData classs function:_*********


The fourth class is called "EdgeData Class".
We implement the interface "edge_data" in the code "EdgeData" to perform different edges in the graphs.
In this class we will perform the following steps:
    /**
     * constructor for EdgeData to create a new Edge
     * @param src - id of src node.
     * @param DST - id of dest node.
     * @param weight - double of the weight.
     */
    public EdgeData(int src, int DST, double weight);

    /**
     * return the id of the source node of this edge.
     * @return src - id of src node.
     */
    @Override
    public int getSrc();

    /**
     * return the id of the destination node of this edge
     * @return dst - id of dest node.
     */
    @Override
    public int getDest();

    /**
     * return the weight of the edge
     * @return weight - the weight of this edge (positive value).
     */
    @Override
    public double getWeight();

    /**
     * Returns the remark (meta data) associated with this edge.
     * @return info - string of the info by the edge.
     */
    @Override
    public String getInfo();

    /**
     * Allows changing the remark (meta data) associated with this edge.
     * @param s - String of the new info
     */
    @Override
    public void setInfo(String s);

    /**
     * Temporal data (aka color: e,g, white, gray, black)
     * which can be used be algorithms
     * @return tag - int of the tag by this edge.
     */
    @Override
    public int getTag();

    /**
     * This method allows setting the "tag" value for temporal marking an edge - common
     * practice for marking by algorithms.
     * @param t - the new value of the tag
     */
    @Override
    public void setTag(int t);
    
    /**
     * Returns a string representation of this edge
     * @return A string representation of this edge
     */
    @Override
    public String toString();



## *********_EdgeLocation classs function:_*********

The fifth class is called "EdgeLocation Class".
We implement the interface "edge_location" in the code "EdgeLocation" to perform different locations of edges in the graphs.
In this class we will perform the following steps:


    /**
     * Returns the edge on which the location is.
     * @return e - return the edge.
     */
    @Override
    public edge_data getEdge();

    /**
     * Returns the relative ration [0,1] of the location between src and dest.
     * @return d - return the ratio of the edge.
     */
    @Override
    public double getRatio();

## *********_GeoLocation classs function:_*********


The sixth class is called "GeoLocation Class".
We implement the interface "geo_location" in the code "GeoLocation" to perform different locations in the game.
In this class we will perform the following steps:

    /**
     * constructor - create new geo location
     * @param x,y,z - aka Point3D
     * */
    public GeoLocation(double x, double y, double z);
    
    /**
     * return the value of x represent the location
     * @return x - aka Point3D
     * */
    @Override
    public double x();
    
    /**
     * return the value of y represent the location
     * @return y - aka Point3D
     * */
    @Override
    public double y();
    
    /**
     * return the value of z represent the location
     * @return z - aka Point3D
     * */
    @Override
    public double z();
    
    /**
     * return the distance of between other geo_location
     * @param g - object data of geo location
     * @return d - double of the distance.
     * */
    @Override
    public double distance(geo_location g);
    
    /**
     * return the string of this geo_location
     * @return s - string of geo_location
     * */
    @Override
    public String toString();

    
  