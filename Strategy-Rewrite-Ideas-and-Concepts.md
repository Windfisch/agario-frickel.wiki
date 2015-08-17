# General Logic:
## Logic Structure:
### 1. Goal Setting
Provides at least one valid goal/target destination.

### 2. Pathfinding
Plots an optimal path between the own cell(s) and every possible goal destination.

### 3. Goal Decision Making
Evaluates the value of every goal based on its importance and the determined path.

### 4. Movement and Path Verification
Moves the own cell(s) based on the path determined in the previous steps. While moving the currently followed path is further verified that no new threat is comromising it.  

## Implementation Details
### 1. Goal Setting
Goals could be:
* Avoiding (a cluster of) enemies
* Reaching a promising cluster of food
* Reaching a set world coordinate
* Movement along a specific vector

### 2. Pathfinding
Based on some sort of heatmap implementation. The visible area is rasterized and weighted and a graph is built with that data. Then a pathfinding algorithm (possibly some variation of A* or Dijkstra) looks for the optimal path to traverse the graph and reach the destination node.

The rasterization resolution could be either a set value or dynamic. Possible optimizations could be to only rasterize necessary areas of the visible area. The raster doesn't have to be unifrom and evenly spaced. The center points of the rasterization cells could be set based on local points of interest (i.e. food) to optimize food intake.