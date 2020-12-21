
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