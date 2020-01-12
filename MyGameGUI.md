# Objects
game_service game
OOP_DGrapg g
ArrayList<Robot> robots
ArrayList<myFruits> fruits
int mc

# Constructors
public MyGameGUI() - dipultive construtctor
public MyGameGUI(game_serice game , OOP_DGraph g)

# functions
private void limit() - helper function to building a GUI , check the limit of the final points (the minimum and maximum points)

public void drawS() - this function draws the scenario of the game.

public void addRobots -this function accesses to the list of the robots on the game's server, adding to a list of robots in this class. (using Json reader)

public void addFruits()-this function accesses to the list of the fruitss on the game's server, adding to a list of fruits in this class. (using Json reader)

public void drawRobots ()- this function place each robot at the GUI screen , by using the point3D of the robot. 

public void drawFruits ()- this function place each fruit at the GUI screen , by using the point3D of the fruit. 

private static int nextNode(oop_graph g,int src) - following to the next node at the graph.

private long TimeToEnd ()

private long start()

private long stop()

private boolean is running() 

private String gameResults() - return String with the list of the robots which plays the game , with their score( num of coins).

![](file:///C:/Users/user/Desktop/ggg.PNG)

