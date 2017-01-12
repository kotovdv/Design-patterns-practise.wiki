![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/decorator.png)

# Overall information
Structural pattern

Allows to introduce new functionality to existing classes without changing them directly.
New functionality is added by so-called **Decorators**. They implement **Component** interface and they also contain link to another **Component** inside of them. When **Component** methods are called on such **Decorator**, it performs it's job and then redirects this call to the **Component** that is located inside of him. Such chain of calls should always end up in **ConcreteComponent**.


***

_Advantages_:

`+` Allows to introduce new functionality without changing initial component.

`+` Allows to use multiple **Decorators** above the initial component. Order of usage can also be changed easily by changing order of how **Decorators** and initial component were packed.

`+` Additional functionality can be easily added at runtime.


***

# Project example: 

In this project we have example with the following model:


We have an interface, called **Serializer**, that has two methods:

* read(path : Path) : String- Reads data from given path, returning String value read from it
* write(data : String) : Path - Stores string value at random file, returning path to it

And we have basic implementation of this interface, called **PlainSerializer**, which is just straightforward implementation of this logic. But what if we want to introduce some new fancy feature, but we do not want to change **PlainSerializer**? That's where **Decorator** might help.

I've made the following decorators:

* **EncodingSerializer** - encodes on write/decodes data on read to/from Base64.
* **LoggingSerializer** - informs user about actions that is happening (such as what data is being read/whas is the path
to this data and etc) via System.out.

**App** class example demonstrates the following order of usage:

` return new LoggingSerializer(new EncodingSerializer(new PlainSerializer()));`

In that way data is about to be:
 
1.  Logged
2.  Encoded
3.  Saved

With such structure it is very easy to add new functionality and to change order/set of currently executable **Decorators**.
