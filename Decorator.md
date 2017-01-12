![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/decorator.png)

# Overall information
Structural pattern

Allows to introduce new functionality to existing classes without changing them directly.
New functionality is added by so-called **Decorators**. They implement **Component** interface and they also contain link to another **Component** inside of them. When **Component** methods are called on such **Decorator**, it performs it's job and then redirects this call to the **Component** that is located inside of him. Sooner or later such redirections will lead to the original **ConcreteComponent**.


***

_Advantages_:

`+` Allows to introduce new functionality without changing initial component.

`+` Allows to use multiple **Decorators** above the initial component. Order of usage can also be changed easily by changing order of how **Decorators** and initial component were packed.

`+` Additional functionality can be easily added at runtime.


***

# Project example: 

In this project we have example with the following model:


