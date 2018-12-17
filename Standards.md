# Godot
This is the standards for the usage of the Godot engine, this might change with time.

## inspector
try to use the inspector the minimum possible. Since it's easier to make change in the code.

# GDscript
This is the standards for the GDscript code, this might change with time.

## signal
Every signal name must finish with _signal. Ex:

```signal example_signal```

## callback function
Every function that's call from a extern node or every callback function must have two _ on each side of the name. Ex:

``` func __example__(): ```

## Node Connection
the connection between node is always from a parent to the child. the child never connect or call a function to a parent node. There's can be exception.