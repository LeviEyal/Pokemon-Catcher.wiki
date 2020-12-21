
# **********************************_functions implements_**********************************”

## *********Agent classs function:_*********

This Class represents Agent - a pokemon catcher.
it has the following properties:
position, id, speed, current edge, current pokemon, value.



    /**
     * constructor init the agent by the graph and start node
     * @param start_node - the id of the start point
     * @param g - the graph in the game
     */
	public Agent(directed_weighted_graph g, int start_node);


	/**
	 * @return ID of this src node
	 */
	public int getSrcNode();

	/**
	 * @param src - ID of this src node
	 */
	public void setCurrNode(int src);

	/**
	 * @return ID of this agent
	 */
	public int getID();

	/**
	 * @param id to set to this agent
	 */
	public void setID(int id);

	/**
	 * @return the next node this agent is going to
	 */
	public int getNextNode();

	/**
	 * @param dest the next node this agent goes to
	 * @return if succeeded
	 */
	public boolean setNextNode(int dest);

	/**
	 * @return the speen of this agent
	 */
	public double getSpeed();

	/**
	 * @param s the speed to set to this agent
	 */
	public void setSpeed(double s);

	/**
	 * @return this agent value
	 */
	public double getValue();

	/**
	 * @param v the value to set to this agent
	 */
	public void setValue(double v);

	/**
	 * @return the current pokemon targeted by this agent
	 */
	public Pokemon get_curr_pokemon();

	/**
	 * @param curr_pokemon set target pokemon to this agent
	 */
	public void set_curr_pokemon(Pokemon curr_pokemon);

	/**
	 * @return this agent's location
	 */
	public geo_location getLocation();

	/**
	 * @param geo set this agent's location to
	 */
	public void setLocation(geo_location geo);

	/**
	 * @return on what edge this agent is
	 */
	public edge_data get_curr_edge();

	/**
	 * @param _curr_edge set this pokemon's place on that edge
	 */
	public void set_curr_edge(edge_data _curr_edge);


	/**
	 * @return a queue representation of this node_data
	 */
	public Queue<node_data> getQ();

    /**
     * @param a queue representation of this node_data
     */
	public void setQ(Queue<node_data> queue);

	/**
	 * updates this agent from a json string
	 * @param json a string holds an agent's information
	 */
	public void update(String json);

	/**
	 * @return a string representation of this agent
	 */
	//@Override
	public String toJSON();

	/**
	 * @return true if this agent is moving, false otherwise
	 */
	public boolean isMoving();

	/**
	 * @return a string representation of this agent
	 */
	public String toString();

	/**
	 * checks if a given agent is equals to this agent
	 * @param o the other agent to compare to
	 * @return if the two agents are equals
	 */
	@Override
	public boolean equals(Object o);




## *********Arena classs function:_*********



This class represents a multi Agents Arena which move on a graph
grabs Pokemons and earn points.
This is where all the game is happening:
the communication with the server,
the agent and pokemons updating,
the algorithms performs to manipulate the agents.
etc.

	/**
	 * Construct an arena from a given game_service's information
	 * @param game the game that holds information of the graph, pokemons etc.
	 */
	public Arena(game_service game);


	/**
	 * Takes information about the agents from the game service,
	 * builds each agent, and initialize their places on the edges that
	 * have the most valuable pokemons on the graph.
	 * updating the server where we choose to place them.
	 */
	public void initAgents();

	/**
	 * Gets a json string contains information about the agents and
	 * creates all the agents from it.
	 * @param json the json string
	 * @return a list of agents
	 */
	public List<Agent> getAgents(String json);

	/**
	 * Gets a json string contains information about the pokemons and
	 * creates all the pokemons from it.
	 * @param json the json string
	 * @return a list of pokemons
	 */
	private ArrayList<Pokemon> json2Pokemons(String json);

	/**
	 * Gets a json string contains information about the graph and
	 * creates all the graph's nodes and edges from it.
	 * @param json the json string
	 * @return a directed_weighted_graph object
	 */
	private directed_weighted_graph graphJsonToGraph(String json);

	/**
	 * Converts json string to reformatted json file
	 * @param path path were to export the json file
	 * @param json the json string to be converted
	 */
	private void exportJsonToFile(String path, String json);


	/**
	 * Gets pokemon p holds 3d point as location, finds on what edge this location is
	 * and updates the pokemon's edge to the found one.
	 * @param p the pokemon
	 * @param g the graph
	 */
	public static void updateEdge(Pokemon p, directed_weighted_graph g);

	/**
	 * Gets a pokemon ,location source and location destination.
     * returns true iff the pokemon location is between the given destinations.
	 * @param p the pokemon
	 * @param src the source location
	 * @param dest the destination location
     * @return true iff the pokemon location is between the given locations.
     */
	private static boolean isOnEdge(geo_location p, geo_location src, geo_location dest);

    /**
     * Gets a pokemon ,source node key and destination node key.
     * returns true iff the pokemon location is between the given nodes locations.
     * @param p the pokemon
     * @param s the key of the source node
     * @param d the key of the destination node
     * @return true iff the pokemon location is between the given nodes locations.
     */
	private static boolean isOnEdge(geo_location p, int s, int d, directed_weighted_graph g);

    /**
     * Gets a pokemon and an edge.
     * returns true iff the pokemon location is on the given edge.
     * @param p the pokemon
     * @param e the edge
     * @param type the type
     * @return true iff the pokemon location is on the given edge.
     */
	private static boolean isOnEdge(geo_location p, edge_data e, int type, directed_weighted_graph g);


	private static Range2D GraphRange(directed_weighted_graph g) ;

    /**
     * Range to Range
     * @param g - the graph
     * @param frame - the frame of the game
     * @return Range2Range
     */
	public static Range2Range w2f(directed_weighted_graph g, Range2D frame) ;

    /**
     * @return List - list of the agents in the game
     */
	public List<Agent> JsonToAgents();

    /**
     * @return g - the graph
     */
	public directed_weighted_graph getGraph() ;

    /**
     * @param g - the graph
     */
	public void setGraph(directed_weighted_graph g);

    /**
     * @return list - list of the pokemons in the game
     */
	public List<Pokemon> getPokemons();

    /**
     * @param list - list of the pokemons in the game
     */
	public void setPokemons(List<Pokemon> f);

    /**
     * @return list - list of the info in the game
     */
	public List<String> get_info();

    /**
     * @param agent - the agent in the game
     */
	public void set_info(List<String> info);

    /**
     * Updates the agents and move each one to its chosen node.
     * the choosing process is in the method nextNode() below.
     */
	public void moveAgents();

    /**
     * Gets an agent and assign it to a new destination.
	 * 	1. import an updated list of the pokemons
	 * 	2. find the total worth of each pokemon - see findWorthOfAllPokemons() method.
	 *	3. for this current agent choose the pokemon that has the maximum worth.
	 *	4. if we didnt find any appropriate pokemon to assign to this agent:
	 *	send this agent to his area on the graph.
	 *	5. find the shortest path to the chosen pokemon as a list.
	 *	6. add the node in the edge that the pokemon is on, that is not in the path.
	 *	7. return the second node in the path (the first is where the agent is currently on).
     * @param ag the agent that needs next node.
     * @param src where this agent is coming from.
     * @return the next node to move.
     */
	private int nextNode(Agent ag, int src);

	/**
	 * Finds the total worth of all the pokemon regards to a given agent.
	 * The total worth of a pokemon regard to an agent is based on:
	 * 		1. the minimum distance between the agent and the pokemon.
	 * 		2. the pokemon's value.
	 *
	 * 1. iterate the pokemons and find the maximum and the minimum value.
	 * 	  and the maximum and the minimum min_dist.
	 * 2. create range of values 0-100 based of the minimum and the maximum we found.
	 * 3. create range of min_dist 0-100 based of the minimum and the maximum we found.
	 * 4. set each pokemon's worth based on their min_dist and values.
	 * @param ag the agent
	 */
	private void findWorthOfAllPokemons(Agent ag);

	/**
	 * @param p a pokemon
	 * @param a an agent
	 * @return true if a given pokemon is "available" for a given agent.
	 * A pokemon is consider "available" to an agent if their is no other agent assign to this
	 * pokemon, or not around the pokemon.
	 */
	private boolean available(Pokemon p, Agent a);

	/**
	 * @param ag an agent
	 * @param p a pokemon
	 * @return the total distance from a given pokemon to a given agent.
	 */
	private double totalDistanceToPokemon(Agent ag, Pokemon p);

	/**
	 * @param n some node
	 * @param p a pokemon
	 * @return the total distance from a given node to a given agent.
	 */
	private double nodeToPokemonDistance(node_data n, Pokemon p);


## *********Ex2 classs function:_*********

This is the engine class of the game.

/**
     * Checks if one of the agents is closed to some pokemon,
     * if so, than we want to increase the amount of movements in order
     * to make sure that this agent wont miss the pokemon.
     * @return if one of the agents is near a pokemon
     */
    private boolean isCloseToPokemon();

## *********Pokemon classs function:_*********


This class represents a pokemon.
Every pokemon has the following properties:
edge (on which the pokemon on),
value,
type (if the type is -1 so the pokemon lies in a slope),
position (3d point),
minimum distance (every agent set this to mark the distances to all pokemons),
from (the node on this pokemon's edge that "behind" the pokemon),
to (the node on this pokemon's edge that "in front" of the pokemon),
worth (based on the minimum distance + value)


public class Pokemon {

	private edge_data _edge;
	private double _value;
	private int _type;
	private Point3D _pos;
	private double _min_dist;
	private int _from;
	private int _to;
	private double _worth;

    /**
     * constructor of this class
     * @params p - point 3D
     * @params t - the type
     * @params v - the value
     * @params e - the edge
     */
    public Pokemon(Point3D p, int t, double v, edge_data e);


	/**
	 * @return this Edge that this pokemon is on
	 */
	public edge_data get_edge();

	/**
	 * set this pokemon's edge to a given one
	 * @param _edge the Edge that this pokemon is on
	 */
	public void set_edge(edge_data _edge);

	/**
	 * @return this pokemon's location (3d point)
	 */
	public Point3D getLocation();

	/**
	 * set this pokemon's location to a given one
	 * @param pos the given 3d point to set this pokemon's location
	 */
	public void setLocation(Point3D pos);

	/**
	 * @return this pokemon's type (if the type is -1 so the pokemon lies in a slope)
	 */
	public int getType();

	/**
	 * set this pokemon's type
	 * @param type the given type
	 */
	public void setType(int type);

	/**
	 * @return this pokemon's value
	 */
	public double getValue();

	/**
	 * set this pokemon's value to a given one
	 * @param _value the given value
	 */
	public void setValue(int _value);

	/**
	 * @return the minimum distance from the agent that runs this method
	 */
	public double get_min_dist();

	/**
	 * set the minimum distance from the agent that runs this method
	 * @param mid_dist the minimum distance
	 */
	public void set_min_dist(double mid_dist);

	/**
	 * @return get this pokemon's edge source
	 */
	public int get_from();

	/**
	 * set this pokemon's edge source
	 * @param from the key of the node
	 */
	public void set_from(int from);

	/**
	 * @return get this pokemon's edge destination
	 */
	public int get_to();
	/**
	 * set this pokemon's edge source
	 * @param to the key of the node
	 */
	public void set_to(int to);

	/*
	 * @return the worth of this pokemon (based on the minimum distance + value)
	 */
	public double get_worth();

	/**
	 * set this pokemon worth
	 * @param _worth the worth
	 */
	public void set_worth(double _worth);

	/**
	 * @return a string representation of this pokemon
	 */
	@Override
	public String toString();

	/**
	 * checks if a given pokemon is equals to this pokemon
	 * @param o the other pokemon to compare to
	 * @return if the two pokemons are equals
	 */
	@Override
	public boolean equals(Object o);



## *********ComponentResizer classs function:_*********

The ComponentResizer allows you to resize a component by dragging a border
of the component.

	/**
	 *  Convenience contructor. All borders are resizable in increments of
	 *  a single pixel. Components must be registered separately.
	 */
	public ComponentResizer();

	/**
	 *  Convenience contructor. All borders are resizable in increments of
	 *  a single pixel. Components can be registered when the class is created
	 *  or they can be registered separately afterwards.
	 *
	 *  @param components components to be automatically registered
	 */
	public ComponentResizer(Component... components);

	/**
	 *  Convenience contructor. Eligible borders are resisable in increments of
	 *  a single pixel. Components can be registered when the class is created
	 *  or they can be registered separately afterwards.
	 *
	 *  @param dragInsets Insets specifying which borders are eligible to be
	 *                    resized.
	 *  @param components components to be automatically registered
	 */
	public ComponentResizer(Insets dragInsets, Component... components);

	/**
	 *  Create a ComponentResizer.
	 *
	 *  @param dragInsets Insets specifying which borders are eligible to be
	 *                    resized.
	 *  @param snapSize Specify the dimension to which the border will snap to
	 *                  when being dragged. Snapping occurs at the halfway mark.
	 *  @param components components to be automatically registered
	 */
	public ComponentResizer(Insets dragInsets, Dimension snapSize, Component... components);

	/**
	 *  Get the drag insets
	 *
	 *  @return  the drag insets
	 */
	public Insets getDragInsets();

	/**
	 *  Set the drag dragInsets. The insets specify an area where mouseDragged
	 *  events are recognized from the edge of the border inwards. A value of
	 *  0 for any size will imply that the border is not resizable. Otherwise
	 *  the appropriate drag cursor will appear when the mouse is inside the
	 *  resizable border area.
	 *
	 *  @param  dragInsets Insets to control which borders are resizeable.
	 */
	public void setDragInsets(Insets dragInsets);

	/**
	 *  Get the components maximum size.
	 *
	 *  @return the maximum size
	 */
	public Dimension getMaximumSize();

	/**
	 *  Specify the maximum size for the component. The component will still
	 *  be constrained by the size of its parent.
	 *
	 *  @param maximumSize the maximum size for a component.
	 */
	public void setMaximumSize(Dimension maximumSize);

	/**
	 *  Get the components minimum size.
	 *
	 *  @return the minimum size
	 */
	public Dimension getMinimumSize();

	/**
	 *  Specify the minimum size for the component. The minimum size is
	 *  constrained by the drag insets.
	 *
	 *  @param minimumSize the minimum size for a component.
	 */
	public void setMinimumSize(Dimension minimumSize);

	/**
	 *  Remove listeners from the specified component
	 *
	 *  component  the component the listeners are removed from
	 */
	public void deregisterComponent(Component... components);

	/**
	 *  Add the required listeners to the specified component
	 *
	 *  component  the component the listeners are added to
	 */
	public void registerComponent(Component... components);

	/**
	 *	Get the snap size.
	 *
	 *  @return the snap size.
	 */
	public Dimension getSnapSize();

	/**
	 *  Control how many pixels a border must be dragged before the size of
	 *  the component is changed. The border will snap to the size once
	 *  dragging has passed the halfway mark.
	 *
	 *  @param snapSize Dimension object allows you to separately spcify a
	 *                  horizontal and vertical snap size.
	 */
	public void setSnapSize(Dimension snapSize);

	/**
	 *  When the components minimum size is less than the drag insets then
	 *	we can't determine which border should be resized so we need to
	 *  prevent this from happening.
	 */
	private void validateMinimumAndInsets(Dimension minimum, Insets drag);

	/**
	 */
	@Override
	public void mouseMoved(MouseEvent e);

	@Override
	public void mouseEntered(MouseEvent e);

	@Override
	public void mouseExited(MouseEvent e);

	@Override
	public void mousePressed(MouseEvent e);

	/**
	 *  Restore the original state of the Component
	 */
	@Override
	public void mouseReleased(MouseEvent e);

	/**
	 *  Resize the component ensuring location and size is within the bounds
	 *  of the parent container and that the size is within the minimum and
	 *  maximum constraints.
	 *
	 *  All calculations are done using the bounds of the component when the
	 *  resizing started.
	 */
	@Override
	public void mouseDragged(MouseEvent e);

	protected void changeBounds(Component source, int direction, Rectangle bounds, Point pressed, Point current);

	/*
	 *  Determine how far the mouse has moved from where dragging started
	 */
	private int getDragDistance(int larger, int smaller, int snapSize);

	/*
	 *  Adjust the drag value to be within the minimum and maximum range.
	 */
	private int getDragBounded(int drag, int snapSize, int dimension, int minimum, int maximum);

	/*
	 *  Keep the size of the component within the bounds of its parent.
	 */
	private Dimension getBoundingSize(Component source);


## *********MyPanel classs function:_*********

This class represents the main panel containing the game

    /**
     * Fetching all the necessary information about the game from a json string from the server
     */
    private void fetchData();

    /**
     * Draws all the graph's nodes and edges.
     */
    private void drawGraph(Graphics2D g);

    /**
     *Draws all the pokemons on the screen
     */
    private void drawPokemons(Graphics2D g);

    private Image getPokemonIconByValue(double value);

    /**
     *Draws all the agents on the screen
     */
    private void drawAgents(Graphics2D g);

    private void drawNode(node_data n, Graphics2D g);

    private void drawEdge(edge_data e, Graphics2D g);

## *********MyFrame classs function:_*********

This class represents the main window of the game

        /**
      * Creates new form MainMenu
      */
     public MyFrame();

     public void InitGamePanel(Arena ar);

     private void initComponents();

     @Override
     public void paintComponents(Graphics g) ;

     private void addOtherComponents();

     public void showPanel(int p);

     public void setWindowResizable(boolean b);