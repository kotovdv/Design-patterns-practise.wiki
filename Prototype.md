![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/prototype.png)

# Overall information
Creational pattern.

Provides an interface for creating copies of existing objects. Instances of classes, that implement this interface, should return copy of themself upon that call. Object, that is returned by this call, is usually hidden behind some abstract interface.

***


**IN PROGRESS**
_Advantages_:

`+` Allows to copy existing object without knowing their concrete class (might be hidden behind interface or abstract class) or how they were created.

`+` Sometimes it is easier to copy existing object than creating a new instance. Object creation could be very expensive operation if things like database querying or maybe file system access are involved in it. In these cases one predefined object could serve as a template (**prototype**) for creating new ones.

`+` In case if object of some class can only have some limited amount of states - it might be easier to instantiate  objects, that represent these states and store them somewhere returning appropriate one upon client's call. 

_Disadvantages_:

`-` It might be a tough task to implement deep prototyping mechanism for objects with complex structure (e.g. that store collections, other complex objects and so on)

***

# Project example: 






