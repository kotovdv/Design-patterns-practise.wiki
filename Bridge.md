![](https://github.com/kotovdv/Design-patterns-practise/blob/master/images/bridge.png)

# Overall information
Structural pattern

**`Used when`** there is a need to decouple **Implementation** classes from their **Abstraction**. Such decoupling is implemented via composing the **Implementation** class, inside of **Abstraction** class.  **Abstraction** then delegates some function calls to **Implementation** class, that is located inside of it.


***

_Advantages_:

`+` Decouples **Abstraction** from **Implementation**, allowing to change them independently. 

`+` When faced with multiple axis of changes, allows to reduce amount of classes required to represent each possible combination. Let's say we have an UI application, that is responsible for drawing client's report.

At UI we have the following elements: 

* Table
* Image
* TextArea

Assuming that we might have the following hierarchy of elements.

**UiElement** would be abstract base class for each and every element on UI. And it will have the following subclasses:

* TableUiElement
* ImageUiElement
* TextAreaUiElement

And if the new element will appear, we will just introduce new subclass of **UiElement** class. This will work as long as there is only one axis of change (which represents possible elements at UI form). 

Right now this application only support one platform (let's say Windows), but what if we want to introduce new platform (for example Linux)? Each subclass from **UiElement** will also have 2 more subclasses, representing each available platform, like **TableUiElement** -> **WindowsTableUiElement** and ** LinuxTableUiElement**. 

Such structure will contain just huge amount of classes, comparing to structure, presented in **Bridge** pattern.






