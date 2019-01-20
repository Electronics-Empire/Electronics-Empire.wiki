# LG401 module
## Specification

clock time: 10 sec

health: 100

damage: 50

## instruction set

### walk

allow the LG401 module to walk a certain amount of tile.

`walk [integer]`

ex:

`walk 2`

the LG401 module walk 2 tiles.

### attack

allow the LG401 module to attack on the tile in front of him.

`att`

### rot

allow the LG401 module to rotate.

`rot [direction]`

[direction] can be: north, east, south or west

ex:

`rot south`

rotate the LG401 module to the south.

### mine

allow the LG401 module to mine in front of him.

`mine`

### build

allow the LG401 module to build a unit.

`bld "[file]" "[unit type]"`

[file] is any file name in the game_script directory
[unit type] is any unit type

ex:

`bld "example" "BR100"`

the LG401 module build a BR100 unit with the example code in it.