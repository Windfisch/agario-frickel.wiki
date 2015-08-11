# Current Strategy:
This is just for documentation purposes. It's not a very smart strategy, nor is it simple or maintainable. More like "historically grown".

* When a large cell is too close, run away
  * calculate all the directions that are a bad idea to choose (e.g. because there's an enemy, a virus, or a wall)
  * merge the intervals, clean up, invert them so we have all the directions that are a good idea
  * choose the mid of the larges interval we can flee to
* Otherwise, if there's food: chase food
  * TODO: avoid viruses
* Otherwise: jerk around randomly (TODO: that's a really stupid idea m))


# Strategy ideas:

## "Feasibility" map
Each cell, food, virus, wall influences the feasibility of its environment.
e.g.:
* Large cells make their environment infeasible, especially in their current moving direction
* Cells large enough to split-kill us do this much worse and in a much larger radius
* small cells make their environment a bit more feasible (because we can eat them)
* food makes its environment feasible (but the effect decreases when lots of other cells are near this food. Too much rivalism)
* Viruses are neutral or heavily infeasible, depending on our current size
* Zones near walls are infeasible if large cells are there, feasible if smaller cells are there(?) and neutral otherwise

## Memory
* the Bot can remember where large cells have been (and will probably still be, even if out-of-sight), where lots of food has been etc. these (off-map) spots are awarded with a decreasing-over-time feasibility bonus/malus

## Objectives
* Objectives like "let's meet in the bottom right corner" make the target more and more feasible over the time (however capped so that "run away from larger cell" will always dominate, if necessary. Large enough to stop farming food, though.)

## Movement
* The bot tries to plan a short-to-medium path of maximum feasibility

## Actions like splitting or ejecting mass (TODO)
* Dunno yet. Possibly a tiny bit of "trying to foresee the future"
* Simulate a couple of future seconds, assuming that:
  * Large cells try to chase us at their maximum speed, try to split themselves if necessary
  * Small cells try to flee us at their maximum speed (being eaten by someone else if necessary)
* Simulate this under three premises:
  1. we just fly around
  2. we split
  3. we eject some mass
* rate the outcome according to some fitness function, choose the best future.

## Feeding viruses / shooting / avoiding getting shot (TODO)
* probably by finding out whether someone can feed a virus without getting killed by himself, and then mark relevant areas as highly infeasible
* shooting: possibly by "looking into future", see above (??)


# Statistics

## Data to collect
Bot should generate stats about:
* Aggressivity of player w.r.t to average/min/max/total cell size of that player
  * how often / for how long do they chase us?
* Split frequency of player w.r.t to avg/min/max/total cell size
* Defensivity of player w.r.t.vto average/min/max/total cell size of that player
  * do they flee?

## Expected results:
* mid-sized cells are most aggressive, huge cells are lazy and probably never split
* all cells are defensive