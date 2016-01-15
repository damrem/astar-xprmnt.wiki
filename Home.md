wip, not final
#Entities
##tile
Defined by its left/right/top/bottom apertures, some graphics, kinematic physical bodies.
Can have movement.
Eventually, will also be able to host doors, traps, items, teleporters...
##character
Defined by its graphics, a dynamic physical body, controls, HP, buffs (level 1 at start), stamina(?).
Can have other buffs (speed, go-through-walls, pickaxe).
#Systems
##MazeSystem
Create & store tiles in a 2D-array. Could store tiles into a component?
##TileConnectSystem
Add & remove graph arcs according to apertures between tiles.
##TileMoveSystem
Move rows & columns.
