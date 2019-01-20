# BR100 module
## specification
clock: 3

health: 100

damage: 50

available register: x, y, a

## instruction set

### addition

allow the BR100 module to add two register or value and store it in a register.

`add [register/value] [register/value] [register]`

ex:

`add 1 x a`

the BR100 module add x to 1 and store de result in the a register.

### subtraction

allow the BR100 module to sub two register or value and store it in a register.

`sub [register/value] [register/value] [register]`

ex:

`sub x 1 x`

the BR100 module subtract 1 to x and store the result in x.

### multiplication

allow the BR100 module to multiply two register or value and store it in a register.

`mul [register/value] [register/value] [register]`

ex:

`mul x 2 x`

the BR100 module multiply x by 2 and store the result in x.

### divide

allow the BR100 module to divide two register or value and store it in a register.

`div [register/value] [register/value] [register]`

ex:

`div x 2 x`

the BR100 module divide x by 2 and store the result in x.

### walk

allow the BR100 module to walk a certain amount of tile.

`walk [integer]`

ex:

`walk 2`

the BR100 module walk 2 tiles.

### attack

allow the BR100 module to attack on the tile in front of him.

`att`

### rot

allow the BR100 module to rotate.

`rot [direction]`

[direction] can be: north, east, south or west

ex:

`rot south`

rotate the BR100 module to the south.

### mine

allow the BR100 module to mine in front of him.

`mine`

### cmp

allow the BR100 module to make comparison.

`cmp [register/value] [register/value]`

the compare function set the equal status register bit to 1 if the two value are equal, if not it set the equal status register bit to 0.

ex:

`cmp x -2`

if x equal -2 then the equal status register bit is set to 1.

### jump

allow the BR100 module to jump to a line.

`jmp [line]`

ex:

`jmp 10`

the BR100 interpreter jump to the line 10.

### jump if equal

allow the BR100 module to jump to a line only if the status register equal bit is set to 1.

`je [line]`

ex:

`je 3`

if the status register equal bit is set to 1, the interpreter jump at the line 3.

### look

allow the BR100 module to look around him.

`look`

if a ressource or an enemy entity is found, the x register is set to the x position of the ennemy, the y register is set to the y position, the a register is set to 1 if a ressource is found and 2 if a ennemy entity is found.
