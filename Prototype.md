![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/prototype.png)

# Overall information
Creational pattern.

Provides an interface for creating copies of existing objects. Instances of classes, that implement this interface, should return copy of themself upon that call. Object, that is returned by this call, is usually hidden behind some abstract interface.

***


**IN PROGRESS**
_Advantages_:

`+` Sometimes it is easier to copy existing object, than creating new instance via normal way. For example 

Sometimes object creation could be very expensive operation (consider situation if you need to perform some database calls, 
or maybe file system access)