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

private void drawS() - this function draws the scenario of the game.

private void addRobots -this function accesses to the list of the robots on the game's server, adding to a list of robots in this class. (using Json reader)

private void addFruits()-this function accesses to the list of the fruitss on the game's server, adding to a list of fruits in this class. (using Json reader)

private void drawRobots ()- this function place each robot at the GUI screen , by using the point3D of the robot. 

private void drawFruits ()- this function place each fruit at the GUI screen , by using the point3D of the fruit. 

private static int nextNode(oop_graph g,int src) - following to the next node at the graph.

private long TimeToEnd ()

private long start()

private long stop()

private boolean is running() 

private String gameResults() - return String with the list of the robots which plays the game , with their score( num of coins).

![](https://scontent.fsdv3-1.fna.fbcdn.net/v/t1.0-9/82291892_2735370819863940_3905127107545530368_n.jpg?_nc_cat=110&_nc_ohc=asXZaUGLLDkAQmB-O15-80_XZln5pn9W7NJKkHOrDKOFsR3ZdlaPc-Beg&_nc_ht=scontent.fsdv3-1.fna&oh=bc707df5d447f54d14cfb216d7b33acd&oe=5E9E6160)
