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

