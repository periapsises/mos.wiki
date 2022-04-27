# Node Visitor

The node visitor is a set of helper functions that makes traversing an [AST](https://github.com/Periapsises/Mos6502/wiki/AbstractSyntaxTree) easier.

## Visiting nodes

```lua
local value, ... = NodeVisitor:visit( node, ... )
```

The main part of a `NodeVisitor` is it's `:visit()` function.  
It takes a node as an argument as well as any extra arguments to be passed to the visitor and returns the node's value, along with any other arguments the visitor function may have returned.

The visitor function is the function that gets called when visiting a node.  
The name of the node determines the name of the function.  
For instance a node called `String` would call `NodeVisitor:visitString()`.

```lua
function NodeVisitor:visitString( value, node, ... )
    -- Handle the visited node

    return -- Values to pass to the caller
end
```
