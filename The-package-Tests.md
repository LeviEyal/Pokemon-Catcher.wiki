
# **********************************_functions implements_**********************************”

#Tests for part 1  of the project

## *********DWGraph_AlgoTest classs function:_*********

This class tests the class of DWGraph_AlgoTest

    /**
     * This functions create new graph with number of vertex by the parameter size
     * */
    static void createG(int size, directed_weighted_graph g);

    /**
     * This functions set Up new graphs with number of vertex by the parameter size
     * */
    @BeforeAll
    static void setUp();

    /**
     * We are tests all the graph in this class.
     * This functions tests the isConnected function for the class DWGraph_DS
     * */
    @Test
    void isConnected();

    /**
     * We are tests all the graph in this class.
     * This functions tests the shortestPathDistGraph1 function for the class DWGraph_DS
     * */
    @Test
    void shortestPathDistGraph1();

    /**
     * We are tests all the graph in this class.
     * This functions tests the shortestPathDistGraph2 function for the class DWGraph_DS
     * */
    @Test
    void shortestPathDistGraph2();

    /**
     * We are tests all the graph in this class.
     * This functions tests the shortestPathGraph1 function for the class DWGraph_DS
     * */
    @Test
    void shortestPathGraph1();


    /**
     * We are tests all the graph in this class.
     * This functions tests the shortestPathGraph2 function for the class DWGraph_DS
     * */
    @Test
    void shortestPathGraph2();

    /**
     * We are tests all the graph in this class.
     * This functions tests the save_Load function for the class DWGraph_DS
     * */
    @Test
    void save_Load();


## *********DWGraph_DSTest classs function:_*********

This class tests the class of DWGraph_DS


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the constructor function for the class DWGraph_DS
     * */
    @Test
    void constructor();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getNode function for the class DWGraph_DS
     * */
    @Test
    void getNode();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getEdge function for the class DWGraph_DS
     * */
    @Test
    void getEdge();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the addNode function for the class DWGraph_DS
     * */
    @Test
    void addNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the connect function for the class DWGraph_DS
     * */
    @Test
    void connect();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getV function for the class DWGraph_DS
     * */
    @Test
    void getV();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getE function for the class DWGraph_DS
     * */
    @Test
    void getE() {
        for (String str : _array);

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the removeNode function for the class DWGraph_DS
     * */
    @Test
    void removeNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the removeEdge function for the class DWGraph_DS
     * */
    @Test
    void removeEdge();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the nodeSize function for the class DWGraph_DS
     * */
    @Test
    void nodeSize();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the edgeSize function for the class DWGraph_DS
     * */
    @Test
    void edgeSize();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getMC function for the class DWGraph_DS
     * */
    @Test
    void getMC() {
        for (String str : _array);

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the testToString function for the class DWGraph_DS
     * */
    @Test
    void testToString() ;


## *********EdgeDataTest classs function:_*********

This class tests the class of EdgeData

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the constructor function for the class EdgeData
     * */
    @Test
    void constructor();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the src vertex in the edge
     * */
    @Test
    void getSrc();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the dest vertex in the edge
     * */
    @Test
    void getDest();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the Weight of the edge
     * */
    @Test
    void getWeight();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the info of the edge
     * */
    @Test
    void getInfo();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the setInfo of the edge
     * */
    @Test
    void setInfo();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the getTag of the edge
     * */
    @Test
    void getTag();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the setTag of the edge
     * */
    @Test
    void setTag();

    /**
     * We are running 1000 times, and creating a new edge each run
     * This functions tests the toString of the edge between two vertex
     * */
    @Test
    void testToString();



## *********FunctionForTests classs function:_*********

    /**
     * constructor function
     * */
    public FunctionForTests();

    /**
     * This function return the array of the paths
     * */
    public String[] getArrayOfScenariosPath();

    /**
     * This function receives a string that represents the content of the file that we want to export,
     * and it receives the name of the file.
     * The function creates a new file with the string
     * */
    public boolean createNewTextFileFromString(String str, String nameFile);

    /**
     * This function receives a path of Json file and creates a string of the Json
     * */
    public static String readJsonFromFileAndGetAsString(String path);

    /**
     * This function return path of a level
     * */
    public String getPathAllScenario(int scenario);

    /**
     * This function return the array of the paths of the levels
     * */
    public String[] getArrayOfAllScenariosPath() ;

    /**
     * This function receives a string of Json and creates a graph from it
     * */
    public directed_weighted_graph graphJsonToGraph(String json);

    /**
     * This function receives a graph and it returns all the information regarding the paths on the graph in HashMap
     * */
    public HashMap<Integer,HashMap<Integer,graph_data>> getGraphData(directed_weighted_graph g);

    /**
     * This function receives a graphData and print all the data
     * */
    public void PrintToString(HashMap<Integer,HashMap<Integer,graph_data>> graphData);

    /**
     * This function receives a graphData and returns string str the represent all the data by the graph
     * */
    public String getToString(HashMap<Integer,HashMap<Integer,graph_data>> graphData);

## *********GeoLocationTest classs function:_*********

This class tests the class of GeoLocation

    /**
     * We are running 100 times, and creating a new Point3D each run
     * This functions tests the constructor function for the class GeoLocation
     * */
    @Test
    void constructor();


    /**
     * We are running 100 times, and creating a new Point3D each run
     * This functions tests the distance between 2 points on a 3D platform
     * */
    @Test
    void distance();


## *********graph_data classs function:_*********

This class presents the distance between every two vertex

    /**
     * This constructor receives a graph and two vertexes.
     * It provides the distance between src to test and the sum of the weights of the edges
     * */
    public graph_data(directed_weighted_graph g, int src, int dest);


    /**
     * return the path from src to dest
     * */
    public double get_path();


    /**
     * return the path from src to dest
     **/
    public List<node_data> get_list();

    /**
     * return the String of the data
     **/
    @Override
    public String toString();

## *********NodeDataTest classs function:_*********

This class tests the class of NodeData


    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the constructor function for the class NodeData
     * */
    @Test
    void constructor();


    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the getKey function for the class NodeData
     * */
    @Test
    void getKey();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the getLocation function for the class NodeData
     * */
    @Test
    void getLocation();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the setLocation function for the class NodeData
     * */
    @Test
    void setLocation();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the getWeight function for the class NodeData
     * */
    @Test
    void getWeight();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the setWeight function for the class NodeData
     * */
    @Test
    void setWeight();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the getInfo function for the class NodeData
     * */
    @Test
    void getInfo();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the setInfo function for the class NodeData
     * */
    @Test
    void setInfo();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the getTag function for the class NodeData
     * */
    @Test
    void getTag() ;

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the setTag function for the class NodeData
     * */
    @Test
    void setTag();

    /**
     * We are running 100 times, and creating a new Node(vertex) each run
     * This functions tests the testToString function for the class NodeData
     * */
    @Test
    void testToString();



#Tests for part 2 of the project

## *********Config classs function:_*********

Configuration file for all paths in the tests

## *********AgentTest classs function:_*********

This class tests the class of Agent

 /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the constructor function for the class Agent
     * */
    @Test
    void constructor();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getSrcNode function for the class Agent
     * */
    @Test
    void getSrcNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setCurrNode function for the class Agent
     * */
    @Test
    void setCurrNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getID function for the class Agent
     * */
    @Test
    void getID();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setID function for the class Agent
     * */
    @Test
    void setID();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contain the information regarding the rules of the game
     * This functions tests the getNextNode function for the class Agent
     * */
    @Test
    void getNextNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contain the information regarding the rules of the game
     * This functions tests the setNextNode function for the class Agent
     * */
    @Test
    void setNextNode();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getSpeed function for the class Agent
     * */
    @Test
    void getSpeed();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setSpeed function for the class Agent
     * */
    @Test
    void setSpeed();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getValue function for the class Agent
     * */
    @Test
    void getValue();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the set money function for the class Agent
     * */
    @Test
    void setMoney();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the get_curr_fruit function for the class Agent
     * */
    @Test
    void get_curr_fruit();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the set_curr_fruit function for the class Agent
     * */
    @Test
    void set_curr_fruit();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getLocation function for the class Agent
     * */
    @Test
    void getLocation();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setLocation function for the class Agent
     * */
    @Test
    void setLocation();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contain the information regarding the rules of the game
     * This functions tests the get_curr_edge function for the class Agent
     * */
    @Test
    void get_curr_edge() ;

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getQ function for the class Agent
     * */
    @Test
    void getQ();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setQ function for the class Agent
     * */
    @Test
    void setQ();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the update function for the class Agent
     * */
    @Test
    void update();


    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the isMoving function for the class Agent
     * */
    @Test
    void isMoving();


    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the toString1 function for the class Agent
     * */
    @Test
    void toString1();


## *********ArenaTest classs function:_*********

This class tests the class of Arena

/**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the constructor function for the class Arena
     * */
    @Test
    void constructor();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getAgents function for the class Arena
     * */
    @Test
    void getAgents();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import Json files and create objects from them, that contain the information regarding the rules of the game
     * This functions tests the jsonToAgents function for the class Arena
     * */
    @Test
    void jsonToAgents();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the getPokemons function for the class Arena
     * */
    @Test
    void getPokemons();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setPokemons function for the class Arena
     * */
    @Test
    void setPokemons();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the Geograph function for the class Arena
     * */
    @Test
    void getGraph();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the setGraph function for the class Arena
     * */
    @Test
    void setGraph();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the get_info function for the class Arena
     * */
    @Test
    void get_info();

    /**
     * We are running by array, this array contains paths for all levels.
     * we import JSON files and create objects from them, that contains the information regarding the rules of the game
     * This functions tests the set_info function for the class Arena
     * */
    @Test
    void set_info();



## *********FunctionForTests classs function:_*********

    /**
     * constructor function
     * */
    public FunctionForTests();

    public static HashMap<Integer, HashMap<Integer, graph_data>> get_graphData();

    /**
     * This function return the array of the paths
     * */
    public String[] getArrayOfScenariosPath();


    /**
     * This function receives a string of Json and creates a list of pokemon
     * */
    public ArrayList<Pokemon> json2Pokemons(String json);

    /**
     * This function receives a path of Json file and creates a string of the Json
     * */
    public static String readJsonFromFileAndGetAsString(String path);

    /**
     * This function return the array of the paths of the levels
     * */
    public String getPathAllScenario(int scenario);

    /**
     * This function receives a string of Json and creates a list of pokemon
     * */
    public String[] getArrayOfAllScenariosPath();

    /**
     * This function receives a string of Json and creates a list of Agent
     * */
    public List<Agent> getAgents(String json, directed_weighted_graph g);

    /**
     * This function receives a string of Json and creates a graph from it
     * */
    public directed_weighted_graph graphJsonToGraph(String json);

## *********PokemonTest classs function:_*********

This class tests the class of pokemon

/**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the constructor function for the class pokemon
     * */
    @Test
    void constructor();
    

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the get_edge function for the class pokemon
     * */
    @Test
    void get_edge();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the set_edge function for the class pokemon
     * */
    @Test
    void set_edge();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getLocation function for the class pokemon
     * */
    @Test
    void getLocation();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getType function for the class pokemon
     * */
    @Test
    void getType();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getValue function for the class pokemon
     * */
    @Test
    void getValue();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getMin_dist function for the class pokemon
     * */
    @Test
    void getMin_dist();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the setMin_dist function for the class pokemon
     * */
    @Test
    void setMin_dist();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getFrom function for the class pokemon
     * */
    @Test
    void getFrom();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the setFrom function for the class pokemon
     * */
    @Test
    void setFrom();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getTo function for the class pokemon
     * */
    @Test
    void getTo();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the setTo function for the class pokemon
     * */
    @Test
    void setTo();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the getWorth function for the class pokemon
     * */
    @Test
    void getWorth();

    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the setWorth function for the class pokemon
     * */
    @Test
    void setWorth();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the testToString function for the class pokemon
     * */
    @Test
    void testToString();


    /**
     * We are running by array, this array contains paths for all levels.
     * This functions tests the testEquals function for the class pokemon
     * */
    @Test
    void testEquals();

## *********NodeDataTest classs function:_*********






