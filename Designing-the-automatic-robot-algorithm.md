# The Robot
The purpose of the robot is to play for us! we can create a bot that would play the game
and will try to get as much points as possible!
# The Algorithm
## Why Different Versions?
We firstly designed a greedy algorithm which acts as a pacman, but then we encountered a problem that he thought too much like a pacman while it isn't and tried to move through walls, without any success unfortunately.
we decided to further improve the algorithm and eventually we ended up with different versions of implementations.
## The Versions
### SonicAlgorithmV1
First Version: please see the Algorithm's page: [https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV1](https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV1)
### SonicAlgorithmV2
Second Version: please see the Algorithm's page: [https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV2](https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV2).
### SonicAlgorithmV3
Third Version: please see the Algorithm's page: [https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV3](https://github.com/neyney10/PackmanV2/wiki/SonicAlgorithmV3).
# Robot Structure
We wanted to make the robot as much composite as possible, as the end user can assemble all the pieces together to create his own type of robot!
We divided the robot into 3 parts:
- The Strategy algorithm - which are one of the above.
- The Path Finding algorithm (Such as Dijkstra) which the strategy algorithm can use.
- and the robot itself.

( this is not a UML but a general example of what we meant, in real implementation, the robot will use the algorithm through interfaces, same about the path finding algorithm.)
![](https://github.com/neyney10/PackmanV2/blob/master/Other/GitHubMedia/RobotStructure.png)

for a full UML diagram, see: 
![https://github.com/neyney10/PackmanV2/blob/master/Other/GitHubMedia/RobotUML.jpg](https://github.com/neyney10/PackmanV2/blob/master/Other/GitHubMedia/RobotUML.jpg)
Right-Click -> open image / download image for bigger view.
# Integration with Play
## The "AutomaticRobot" class Interface
Because the only way we can control the player in game using the "Play" server is by giving the player's next orientation passed into the "Play.rotate(orientation)" and initializing starting position of the player using the "Play.initLocation(Location)" we created the following interface:

- public void calculate(); - calculation of the algorithm, strategy.
- public double getPlayerOrientation(); - get the orientation for the "Play.rotate()"
- public Point3D getPlayerStartPosition(); - get the starting position of the player for the "Play.initLocation()"
- public void refreshGameStatus(Game game);

