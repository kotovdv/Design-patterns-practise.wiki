![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/factory_method.png)

# Overall information
Creational pattern.


Being embedded in some parent class, provides an interface for his subclasses to create concrete implementation of some abstract type, which is later used in parent class. 

Usually, besides having factory method itself, parent class also possesses some logic on its own.

On image above we have parent class **Creator**. It uses abstract type - **Product** to stay independent from any concrete implementation.  **Product** instance is provided via **FactoryMethod()** call, dependent on concrete instance of **Creator** that is used in runtime.

**Creator** class also has **NewProduct()** method, that will perform some unit of work on **Product**, that is provided by **FactoryMethod()**

***
_Advantages_:

`+`  Parent class does not depend on any concrete implementation of Product, that is created via factory method. 

`+`  Encapsulates (possibly complex and expensive) Product construction logic in subclasses, thus allowing parent class code to concentrate on logic around produced Product instance.

_Disadvantages_:

Forces to inherit from parent class each time we need to introduce new type of product, thus brinding bunch of inheritance related problems, such as:
 
`-` Tight binding between parent and child classes

`-` Absence of multiple inheritance will not allow us to inherit from any other class 

 And so on..

***

# Project example: 
