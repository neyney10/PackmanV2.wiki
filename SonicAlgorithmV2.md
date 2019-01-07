# Robot's algorithms
## The Second one out of many
This is the second algorithm we implemented, as an improvement to Version 1, we added the option to add a Path Finding algorithm such as Dijkstra, so he can move around walls.

## The Algorithm
### The Idea
We wanted to take advantage of the Time left bonus score, therefore we will aide the pacmans in the goal to clear the map of fruits as fast as possible.
### How we do that
- Starting position: the algorithm calculates the paths of all pacmans and determined which is the last fruit that's get eaten, the robot will instantiate at that last fruit position.
- Play Style: the robot will eat the closest fruits he finds nearby, calculating the shortest path using Dijkstra algorithm as the player can now move around walls.
 > Play play = new Play("scenario.csv");
 > Game game = new Game(play.getBoard());
 > RobotPathFindingAlgorithm pathFindingAlgorithm = new DijkstraAlgorithm(game);
 > RobotAlgorithm algorithm = new SonicAlgorithmV2(pathFindingAlgorithm);
