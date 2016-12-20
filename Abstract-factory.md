
![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/abstract_factory.png)

**Overall information:**
***

<br>
Creational pattern.


Provides interface, that is responsible for creation of family of related objects. 
On image above, interface AbstractFactory has two methods:

+ createProductA() : AbstractProductA
+ createProductB() : AbstractProductB

As you can see, products, that are created by AbstractFactory interface, are hidden behind their interfaces as well. In such scenario, Client class, that uses AbstractFactory interface is not linked to any particular implementation of  an interface AbstractProductA or AbstractProductB. 

Concrete factories produce concrete products, i.e. ConcreteFactory1 produces ProductA1 and ProductB1 on corresponding method calls. Such concrete factories take responsibility to produce logically valid combinations of products, such as 

ProductA1 + ProductB1
<br>
ProductA2 + ProductB2
<br>
But not the 
<br> 
**ProductA1 - ProductB2**
<br>

Based on given example, it would be invalid to use such combination, and as long our client uses abstract factory, it would be impossible for him to mix those up.


***

Advantages:

+ It is easy to add new family of related products in our system. (e.g. ConcreteFactory3 with ProductA3 and ProductB3)
+ Client code does not depend upon any concrete implementation, thus allowing us to reuse this code for any existing family of products with ease
+ Client code does not care about products compatibility, concrete factories do.

Disadvantages:

+ It is hard to add/remove support for new/existing product types. For example, if we add AbstractProductC - we need to modify all existing concrete factories in our system.

***

**TODO Project example explained:**



