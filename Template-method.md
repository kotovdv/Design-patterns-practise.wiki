![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/template_method.png)

# Overall information
Behavioral pattern

Defines the skeleton of some alghorithm within **AbstractClass**. As it can be seen from the UML diagram above, **AbstractClass** has one public method called **templateMethod()**, which calls **method1()** and **method2()**. These methods are going to be implemented later in subclasses, but order of their execution and the way how they are called is predetermined inside of a template method (so-called skeleton).


***

_Advantages_: