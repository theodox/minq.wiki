The `minq.nodes` module provides a collection of classes that correspond to common maya node types. 

These classes can be used for two different roles: to initiate a stream, or to filter one.  For example:

```
Meshes()
```
creates a [Stream]() of maya mesh nodes.  If you print out `Meshes()` you'll get a list of all the meshes in the scene -- the same list you'd get back from typing `cmds.ls(type='mesh').  

If you pass a list of objects to one of the node classes, you will get a stream limited to of objects _only of that type`.  So, for exmaple:

```
Meshes(['pCube1', 'perspShape'])
````
will produce a stream but the stream will be *empty*:  `pCube1` is a _transforn_, not a mesh, and `perspShape` is a camera and not a mesh.  THis is similar to the behavior of `cmds.ls(*objects, type='mesh').  

