# HyperTube Network

## Technical Terms
To explain how to use this and how the code works, I will be introducing some technical terms here.
The instructions are at the end of this page, come back here if you do not know what some terms mean.

### Nodes/Vertex
A node/vertex can be thought of as a junction, a junction where there are any amount of entrances and exits.
An example of a node in real life would be a 4-way traffic intersection or a T-intersection.

### Edges
Edges are essentially the pathways that lead out or in from a node. Using the same analogy used in nodes, a real-life example would be the roads that connect each intersection together.

### Degree of a Node (Vertex)
The degree of a vertex is the number of edges that connect to the vertex.

### Node Graph ([Graph Theory](https://en.wikipedia.org/wiki/Graph_theory))
A node graph is simply a graph that consists of nodes and edges. A node graph can be used to map out a network. An example of this would be google maps, where each intersection is a node, and each road is an edge.

![Node Graph Example - Taken from Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5b/6n-graf.svg/1280px-6n-graf.svg.png)

## Brief
The HyperTube network is a network that works based on a node graph. Where the nodes are collections of hypertube entrances, and the edges are the hypertube themselves. This system was born out of a need to create a hypertube system that can support super-speed travelling using hypertube accelerators.

The goal of this project was to create a simple network system and standard that allows one to create a network with ease, and furthermore, add, remove or modify the network without the need to change any chunks of code (You do need to change a couple of lines, but it is bare minimal)

## Instructions
### Notes Before Beginning
* This network is very flexible, however, to make your life easier, destinations should be nodes with a degree of 1.

* This network could support directed networks, but this is not recommended as it would not be very efficient

* If you want to be able to use hypertube accelerators, then you must always keep to a maximum of 3 edges per vertex, and each edge's entrance/exit must be 120° from one another

* While this code does work mostly, and I have tried my best to think of most edge cases for future-proofing, you may still encounter some situations that will cause issues. If you contact me on discord, I will try to fix it. (Feel free to contact me for help as well)

* Currently, this system consists of 1 main computer and many auxiliary computers. Auxiliary computers represent nodes and edges, and the main computer is where the actual node graph is created and stored. The main computer talks to the auxiliary computers through network messages.

* Currently, every auxiliary computer must be connected to the main computer through a network router (and cables of course). However, in the future, there may be wireless network messages, which is all that is needed for this to work. Until then, you need to connect everything together.

* Main computer requires CPU, EEPROM, FLOPPY DISK, INTERNET CARD, and NETWORK CARD
* Auxiliary computers requires CPU, EEPROM, FLOPPY DISK, INTERNET CARD, NETWORK CARD and if using screens, a GPU.

### Step 1
The first step is to get a general idea of what you want the network to look like. You can do this by drawing your own node graph.
You also want to locate somewhere for the main computer to sit. This computer will do most of the computation and coordinate the different nodes.

The point of getting a general idea here is so that you can know roughly how many nodes and how they will connect up. This will help you construct the network in the game. Otherwise, you may end up redoing parts previously done.

Here is my network
![My network](https://i.imgur.com/DAWxmxw.png)

### Step 2
Once you have this, we can place down our main computer at our desired location and copy and paste in the code from [MainComputer_InGame](https://github.com/WillRL/Satisfactory_HypertubeNetwork/blob/master/MainComputer_InGame.lua). Take node of the first two non-comment lines here. 

_AUX_SCREEN = false_

_SIZE = 20_

The first line is used to determine if we expect our destinations to use a large screen for destination selection.
Set this to true if we expect a large screen at our destinations.
If we have not unlocked this yet, then we leave it as false. Instead of large screens, signs, panels and buttons (In specific locations) will be used.

The second line is the initial amount of nodes to create within the Adjacency Matrix. This is not too important as each time you add in a node, the main computer makes sure that there are enough nodes in the adjacency matrix by adding more as it goes. However, this is not tested thoroughly yet, so just in case, set the SIZE to approximately the amount of nodes you will have.

Every time you turn off and on this computer, it will pull the latest version from Github. If this is not desired, then remove lines 22 through to 40. (Similarily, same goes for auxiliary computers) 

We also need to hook up a panel (Name the panel "Panel" with the network monitor) with 2 buttons to this main computer. One at the bottom left, and one on the top right corner.
The bottom left button will trigger a reset. It will tell all auxiliary computers to re-initialise and send their data to the main computer.
The top right button will cause all auxiliary computers to restart. Meaning, they will shut down, then turn on. This is more of a hard restart and is used as a software update. (Pulls the latest code into auxiliary computers)

![Button layout for main computer](https://i.imgur.com/z17XKc3.jpg)


### Step 3
We can now set up our first node!
To create a simple node, all we need to do is to create a junction, some examples are shown below.

![Degree 4 node (4 way junction)](https://i.imgur.com/w2H6kX2.jpg)



![Degree 10 node (10 way junction)](https://i.imgur.com/URQYEZo.jpg)

One auxiliary computer is required for each node.
The auxiliary computer must be connected to the main computer through a network router and cables.
Each node must have a power switch for each edge (Each edge starts and ends at a hypertube entrance. In other words, each hypertube entrance must have a power switch connected to it)
Each power switch needs to be connected to the auxiliary computer.


Here is the 4-junction node again but with all the cables in view.

![4 Way junction with cables](https://i.imgur.com/2VVwuQB.jpg)

Now, we need to copy and paste the code from [AuxiliaryComputer_InGame](https://github.com/WillRL/Satisfactory_HypertubeNetwork/blob/master/AuxiliaryComputer_InGame.lua) into the computer.

Take note of the lines

_local VERTEX = nil_

_local CONNECTIONS = {}_

_local NAME = nil_

**VERTEX** is the number of this vertex.
Since this is our first node, VERTEX should be equal to 1.

**CONNECTIONS** represent the connections to other vertices. From step 1, if you know what node numbers this first node will connect to, then add them into the list. For the sake of this tutorial, I need to connect node 4, 3 and 2 to node 1, so for me, connections would be {2, 3, 4} for node 1.

**NAME** represents the nickname for this node. Leave this as nil unless this node is going to be a destination!

My configuration for node 1 would be:

_local VERTEX = 1_

_local CONNECTIONS = {2, 3, 4}_

_local NAME = nil_

Once this is done, turn on the aux computer, then head over to the main computer, and in the console, there should be some information received from our new node!

Here is what you should see

![Recieved Data](https://i.imgur.com/b1VmuWL.jpg)

### Step 4
We will now create a second node.
Follow step 3 again.

Once we have created our second node, we now also want to connect our second node to our first node like below:

![Second node connected to first node](https://i.imgur.com/06ICURx.jpg)

We can see here that an edge has been formed, and at the start and end of the edge, there is a hypertube entrance with a power switch.
Head over to the power switch at the end of the edge at node 1, pull out the network monitor and set the nickname of this power switch to 2.
What this does, is that it lets the auxiliary computer at node 1 know that the power switch with the nickname of 2 corresponds to the edge that connects node 1 to node 2.

This should be repeated for node 2 as well. As in, head over to the power switch at node 2, and rename that power switch to 1.

In summary;
The power switch's name must be named such that 
* Its name appears in the CONNECTION, as such, its name MUST be NUMBERS ONLY
* Its name is equal to the vertex it connects to. E.G If this power switch is connected to the entrance that goes to vertex 7, then the name of the power switch must be 7.

The auxiliary computers code here should look like this at node 2

_local VERTEX = 2_

_local CONNECTIONS = {1}_

_local NAME = nil_

![Annotated image of previous image](https://i.imgur.com/AzwTz3a.jpg)

### Step 5
Repeat step 4 for node 3 and node 4.

For clarity, at node 3, the code should be

_local VERTEX = 3_

_local CONNECTIONS = {1}_

_local NAME = nil_

and node 4

_local VERTEX = 4_

_local CONNECTIONS = {1}_

_local NAME = nil_

Since nodes 2, 3 and 4 all are degree's of 1, meaning we only have one edge (The edge that connects to node 1), nodes 2, 3 and 4 can be destination nodes. (Destinations nodes can be of any degree, it's just that it looks better when it's a degree of one.)

### Step 6
Now that this is all done, our network should look something like this.

![Finished network](https://i.imgur.com/ru5f78v.jpg)
![Annotated image of above](https://i.imgur.com/Eg3Ed2x.jpg)

Note that, the green numbers are the nickname/group of the switches that it is nearest to. 

We can now assign destinations, ideally, this would be done at the same time as we create our nodes, but for this tutorial, we do this last.

From our node graph image, we can see that nodes 2, 3 and 4 are all degrees of 1. This means that nodes 2, 3 and 4 can be destinations, which are connected together by node 1.

So head over to nodes 2, 3 and 4, we can now edit the NAME variable.
I will call node 2 "Home", node 3 "Iron Factory", and node 4 "Power Facility".
Once I have named the nodes, I will now need to put down either a large screen or a panel and a sign depending on the AUX_SCREEN variable set at step 2.

If AUX_SCREEN is true, then a large screen is needed, if AUX_SCREEN is false, then panels and signs are needed.
The large screen is best suited for a 3 wide 1 high screen, (Or 2 wide 1 high), hook this up to the corresponding auxiliary computer.

The panels must have 3 buttons, placed in specific locations (Photo below). The panel must also be named "Panel", and the sign must be named "Sign" with the network monitor.

![Panel and Sign](https://i.imgur.com/HoKrPrn.jpg)
![Large Screen](https://i.imgur.com/ttZsiwW.jpg)

### Step 7
Once this is all done, make sure all computers are on, head to the main computer, turn the main computer off and on and then press the top right button on the panel. This should cause all computers to turn off then on.

If you are using a large screen, then on the right side, we have a list of all destinations. Simply hover over and click the desired destination, then click the "COMPUTER ROUTE" button on the right. The UP arrow button and the DOWN arrow button are used to navigate the list of destinations in case it exceeds the height of the screen.

If you are using a panel, then you need to click the left and right buttons to cycle left and right through your destinations (Destination displayed on sign), once the desired location is selected, click the button in the middle of the panel to compute the route.

### Step 8
Viola, our network is done.
We can easily add more nodes by creating a new junction and edges and renaming the corresponding VERTEX, CONNECTIONS and NAME information.
This system will only work if everything is set up correctly, so please make sure you followed this tutorial carefully.


## Chaining Nodes - WIP
As a side note, it is also possible to chain nodes together using groups!
So a power switch named "2 3" will mean that this power switch connects to an edge that takes you to vertex 2 or 3.
