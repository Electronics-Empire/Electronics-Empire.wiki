# Godot
This is the standards for the usage of the Godot engine, this might change with time.

# GDscript
This is the standards for the GDscript code, this might change with time.

## Signals
Every signal name must finish with _signal. Ex:

```signal example_signal```

## Private function
Every private function must have two "_" on each side of the name. 
Ex:
``` func __example__(): ```

## Node Connection
```
//In parent script
child.connect(self)
child.bar(foo)
```
The connection between node is always from a parent to the child. The child should never connect or call a function of a parent node. The child should instead use signals for interacting with his parent. \

## Classe attribute
each classe attribute must be precede by `self.`. ex: `self.example = 3`