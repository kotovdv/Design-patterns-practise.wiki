![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/chain_of_responsibility.png)

# Overall information
Behavioral pattern

Allows to decouple client's code from concrete classes (**Handlers**) , which are going to handle client's request. 
**Handlers** are linked into the so-called **chain**. Based on client's input, each **Handler** decides if he should handle this request or pass it to the next **Handler**.

There is no strict definition on how **chaining** should be implemented, but noticeable ways are:

* Each **Handler** stores a pointer to the next **Handler** as one of his fields.

* One class stores a collection of **Handlers** and later on redirects client's call to them in the order of how they are stored.

Depending on concrete implementation client's call might be handled by zero, one or more **Handlers** (It is not guaranteed that every handler will participate in handling client's call).


***

_Advantages_:

* Simplifies client's code by decoupling concrete **Handlers** from it. Client does not need to mess code up with complicated conditions like 

```
if(firstHandler.canHandle()){ 
firstHandler.handle()
} 
else if (secondHandler.canHandle()){
 secondHandler.handle()
} .... and so on

```

* Allows to add additional handling functionality dynamically by adding new **Handlers** in **chain**


***

# Project example: 

TODO
 