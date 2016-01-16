wip, not final

# Ents

## tile
Defined by its left/right/top/bottom apertures, some graphics, kinematic physical bodies.
Can have movement.
Eventually, will also be able to host doors, traps, items, teleporters...

## character
Defined by its graphics, a dynamic physical body, controls, HP, buffs (level 1 at start), stamina(?).
Can have other buffs (speed, go-through-walls, pickaxe).

## fireballs
Graphics, dynamic physical body.
Can have buffs such as speed, lifespan, bounciness, splitting, turning...

# Comps

* Phy
* Gfx
* Aperture
* Move
* Health
* Stamina
* Door
* Teleporter
* SpeedItem
* GhostItem
* PickaxeItem
* StaminaItem
* HPItem

# Systems

## PhySystem
Encapsulate the physics engine.

## RenderSystem

## MazeSystem
Create & store tiles in a 2D-array. Could store tiles into a component?

## TileConnectSystem
Add & remove graph arcs according to apertures between tiles.

## TileMoveSystem
Move rows & columns.
